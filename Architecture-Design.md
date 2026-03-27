# アーキテクチャ設計

obsidian-web-bridgeはObsidian vaultのMarkdownファイルをHTTP API経由で操作するGoアプリケーションです。本ページでは、システム全体の構成、各パッケージの責務、データの流れ、およびコンポーネント間の相互作用について詳述します。このプロジェクトは単一バイナリにAPIサーバーとCLIクライアントを統合した設計となっており、複数端末からのノート操作を可能にしています。

## システム全体のアーキテクチャ

### 高レベルアーキテクチャ図

```mermaid
graph TD
    CLI["CLIクライアント<br/>cmd/"]
    SERVER["APIサーバー<br/>server/"]
    CONFIG["設定管理<br/>config/"]
    VAULT["Vault抽象化層<br/>vault/"]
    FS["ファイルシステム<br/>Markdownファイル"]
    HTTP["HTTP通信"]

    CLI -->|HTTP| HTTP
    HTTP -->|Bearer Token| SERVER
    SERVER -->|読み書き| VAULT
    VAULT -->|CRUD操作| FS
    CONFIG -->|設定値| SERVER
    CONFIG -->|設定値| CLI

    style CLI fill:#e1f5ff
    style SERVER fill:#f3e5f5
    style CONFIG fill:#fff3e0
    style VAULT fill:#e8f5e9
    style FS fill:#fce4ec
```

## パッケージの責務

### cmd パッケージ: エントリーポイントとCLI実装

cmdパッケージはアプリケーションのエントリーポイントであり、CLIコマンド（create、read、update、delete、server）の実装を担当します。Cobraフレームワークを用いてコマンドライン引数の解析とルーティングを管理しています。

**主要な責務:**
- サーバーモードの起動（cmd/server.go）
- CRUD操作用CLIコマンドの定義
- 設定値と環境変数の解決
- ユーザー入力の取得（標準入力、ファイル、フラグ）

**主要構造体とインターフェース:**
```go
// cmd/root.go から
var (
    serverAddr    string
    apiKey        string
    clientCfgPath string
)
```

[Sources: cmd/root.go:12-15](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/root.go#L12-L15)

### config パッケージ: 設定管理

configパッケージはYAML形式の設定ファイルの読み込みと検証を提供します。サーバーとCLIクライアントの両方で共有される設定値を管理しています。

**設定項目:**
```go
type Config struct {
    VaultPath string `yaml:"vault_path"`
    Port      int    `yaml:"port"`
    APIKey    string `yaml:"api_key"`
    Bind      string `yaml:"bind"`
    Server    string `yaml:"server"`
}
```

[Sources: config/config.go:10-16](https://github.com/ha1t/obsidian-web-bridge/blob/main/config/config.go#L10-L16)

- `vault_path`: Obsidian vaultディレクトリの絶対パス（必須）
- `port`: ポート番号（デフォルト: 18484）
- `api_key`: Bearer認証用APIキー（必須）
- `bind`: バインドアドレス（デフォルト: 0.0.0.0）
- `server`: CLIクライアント用のサーバーアドレス（config.yamlのみ）

### vault パッケージ: ファイルシステム抽象化層

vaultパッケージはObsidian vaultを操作するための中核的な抽象化層です。Markdownファイルの作成、読取、更新、削除（CRUD操作）を提供し、パストラバーサル対策やYAML frontmatterの処理を担当しています。

**Vault構造体:**
```go
type Vault struct {
    rootPath string
}
```

[Sources: vault/vault.go:24-26](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go#L24-L26)

**パスバリデーション:**
```go
func (v *Vault) ValidatePath(notePath string) error {
    if notePath == "" {
        return fmt.Errorf("path is empty")
    }
    if filepath.IsAbs(notePath) {
        return fmt.Errorf("absolute path not allowed: %s", notePath)
    }
    if strings.Contains(notePath, "..") {
        return fmt.Errorf("path traversal not allowed: %s", notePath)
    }
    if filepath.Ext(notePath) != ".md" {
        return fmt.Errorf("only .md files allowed: %s", notePath)
    }
    return nil
}
```

[Sources: vault/vault.go:32-46](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go#L32-L46)

**CRUD操作:**
- `Create(notePath, frontmatter, body)`: 新規ノート作成（既存時は errAlreadyExists）
- `Read(notePath)`: ノートの読取（frontmatterとbodyを返す）
- `Update(notePath, frontmatter, body)`: 既存ノート更新（存在しない場合は errNotFound）
- `Delete(notePath)`: ノート削除

**Frontmatter処理:**
vaultパッケージはYAML形式のfrontmatterをMarkdownファイルに統合・分離する機能を提供します。

```go
// Markdownファイルとfrontmatterの相互変換
func MarshalNote(frontmatter map[string]interface{}, body string) string
func UnmarshalNote(content string) (map[string]interface{}, string, error)
```

[Sources: vault/frontmatter.go:10-26, 27-51](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/frontmatter.go)

### server パッケージ: HTTPサーバー実装

serverパッケージはHTTPサーバーの実装であり、REST APIエンドポイントの提供とリクエスト処理を担当します。Bearer トークンベースの認証を実装しており、Vaultパッケージを通じてファイル操作を行います。

**Server構造体:**
```go
type Server struct {
    vault  *vault.Vault
    apiKey string
}
```

[Sources: server/server.go:10-13](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/server.go#L10-L13)

**ハンドラー実装:**
- `handleNotes(w, r)`: HTTPメソッドに基づくディスパッチング
- `handleCreate(w, r)`: POST /api/v1/notes
- `handleRead(w, r)`: GET /api/v1/notes?path=...
- `handleUpdate(w, r)`: PUT /api/v1/notes
- `handleDelete(w, r)`: DELETE /api/v1/notes

[Sources: server/handler.go:26-42](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L26-L42)

**認証ミドルウェア:**
```go
func (s *Server) authMiddleware(next http.Handler) http.Handler {
    return http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
        auth := r.Header.Get("Authorization")
        if auth == "" {
            http.Error(w, `{"error":"authorization header required"}`, http.StatusUnauthorized)
            return
        }
        token := strings.TrimPrefix(auth, "Bearer ")
        if token == auth || token != s.apiKey {
            http.Error(w, `{"error":"invalid api key"}`, http.StatusUnauthorized)
            return
        }
        next.ServeHTTP(w, r)
    })
}
```

[Sources: server/middleware.go:8-24](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/middleware.go#L8-L24)

### client パッケージ: HTTPクライアント実装

clientパッケージはAPIサーバーと通信するHTTPクライアントです。CLIコマンドを実行する際の通信をカプセル化し、JSONシリアライゼーションとエラーハンドリングを提供します。

**Client構造体:**
```go
type Client struct {
    baseURL string
    apiKey  string
    http    *http.Client
}
```

[Sources: client/client.go:11-15](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L11-L15)

**APIメソッド:**
- `Create(notePath, frontmatter, body)`: ノート作成
- `Read(notePath)`: ノート読取
- `Update(notePath, frontmatter, body)`: ノート更新
- `Delete(notePath)`: ノート削除

## データフロー

### サーバーモードでのノート作成フロー

```mermaid
sequenceDiagram
    participant CLI as CLIクライアント
    participant NET as HTTP通信
    participant SRV as server.Server
    participant VLT as vault.Vault
    participant FS as ファイルシステム

    CLI->>NET: POST /api/v1/notes<br/>Authorization: Bearer key<br/>{"path": "...", "frontmatter": {...}, "body": "..."}
    NET->>SRV: リクエスト受信
    SRV->>SRV: authMiddleware<br/>認証チェック
    SRV->>SRV: handleCreate<br/>JSONデコード
    SRV->>VLT: Create(path, fm, body)
    VLT->>VLT: ValidatePath<br/>チェック
    VLT->>FS: os.MkdirAll<br/>ディレクトリ作成
    VLT->>VLT: MarshalNote<br/>frontmatterとbodyを統合
    VLT->>FS: os.WriteFile<br/>ファイル書込
    VLT-->>SRV: 成功
    SRV-->>NET: 201 Created<br/>{"path": "...", "created": true}
    NET-->>CLI: リスポンス
```

### CLIクライアントからのノート読取フロー

```mermaid
sequenceDiagram
    participant USR as ユーザー
    participant CLI as CLIコマンド
    participant CFG as config.Load
    participant CL as client.Client
    participant NET as HTTP通信
    participant SRV as server.Server
    participant VLT as vault.Vault
    participant FS as ファイルシステム

    USR->>CLI: obsidian-web-bridge read --path "..."
    CLI->>CFG: 設定値取得<br/>OWB_SERVER, OWB_API_KEY
    CFG-->>CLI: Config構造体
    CLI->>CL: New(baseURL, apiKey)
    CL-->>CLI: Client インスタンス
    CLI->>CL: Read(notePath)
    CL->>NET: GET /api/v1/notes?path=...<br/>Authorization: Bearer key
    NET->>SRV: リクエスト受信
    SRV->>SRV: authMiddleware認証
    SRV->>SRV: handleRead<br/>パスパラメータ抽出
    SRV->>VLT: Read(notePath)
    VLT->>VLT: ValidatePath
    VLT->>FS: os.ReadFile
    VLT->>VLT: UnmarshalNote<br/>frontmatterとbodyを分離
    VLT-->>SRV: (fm, body, err)
    SRV-->>NET: 200 OK<br/>{"path": "...", "frontmatter": {...}, "body": "..."}
    NET-->>CL: リスポンス
    CL-->>CLI: (fm, body, err)
    CLI->>USR: 結果表示
```

## エラーハンドリング

vaultパッケージは専用のエラー値を定義し、呼び出し元がエラーの種類を判定できるようにしています。

```go
var (
    errAlreadyExists = errors.New("file already exists")
    errNotFound      = errors.New("file not found")
)

func IsErrAlreadyExists(err error) bool {
    return errors.Is(err, errAlreadyExists)
}

func IsErrNotFound(err error) bool {
    return errors.Is(err, errNotFound)
}
```

[Sources: vault/vault.go:11-22](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go#L11-L22)

**HTTPステータスコードマッピング:**

| エラー | HTTPステータス | 説明 |
|--------|----------------|------|
| errAlreadyExists | 409 Conflict | ファイルが既に存在 |
| errNotFound | 404 Not Found | ファイルが見つからない |
| パスバリデーション失敗 | 400 Bad Request | 無効なパス |
| 認証失敗 | 401 Unauthorized | APIキーが無効 |
| メソッド未対応 | 405 Method Not Allowed | HTTPメソッドが未対応 |

## セキュリティ機構

### 1. パストラバーサル対策

Vaultパッケージは以下の検証ルールを強制しています。

- **相対パス強制**: 絶対パスは許可されません
- **親ディレクトリアクセス禁止**: `..` を含むパスは拒否
- **ファイル拡張子制限**: `.md` ファイルのみを操作
- **空パス拒否**: パスが空の場合は拒否

### 2. Bearer トークン認証

全HTTPエンドポイントに認証ミドルウェアが適用されています。リクエストの `Authorization` ヘッダーから `Bearer <token>` を抽出し、設定されたAPIキーと照合します。

[Sources: server/middleware.go:8-24](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/middleware.go#L8-L24)

### 3. ファイル権限

Vaultパッケージが作成するファイルは以下の権限で設定されます。
- ディレクトリ: `0755` （rwxr-xr-x）
- ファイル: `0644` （rw-r--r--）

[Sources: vault/vault.go:63, 68](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go#L63)

## コンポーネント間の相互作用

### サーバーライフサイクル

```mermaid
graph TD
    MAIN["main()実行"]
    CMD["cmd.Execute()"]
    SERVER_CMD["serverCmd実行"]
    CONFIG["config.Load()"]
    VAULT["vault.New()"]
    SRV["server.NewServer()"]
    LISTEN["ListenAndServe()"]
    HTTP_HANDLER["HTTP Handler"]
    AUTH["authMiddleware"]
    ROUTE["handleNotes"]

    MAIN -->|エントリーポイント| CMD
    CMD -->|Cobraルーティング| SERVER_CMD
    SERVER_CMD -->|設定読込| CONFIG
    SERVER_CMD -->|Vault初期化| VAULT
    SERVER_CMD -->|Server初期化| SRV
    SRV -->|ハンドラー生成| HTTP_HANDLER
    HTTP_HANDLER -->|リクエスト| AUTH
    AUTH -->|認証後| ROUTE
    ROUTE -->|CRUD操作| VAULT
```

[Sources: main.go:1-7, cmd/server.go:24-77](https://github.com/ha1t/obsidian-web-bridge/blob/main/main.go)

### CLIクライアント実行フロー

```mermaid
graph TD
    MAIN["main()実行"]
    CMD["cmd.Execute()"]
    CLI_CMD["CLIコマンド<br/>create/read/update/delete"]
    CFG["設定取得<br/>getServerAddr(), getAPIKey()"]
    CLIENT["client.New()"]
    HTTP["HTTP通信"]
    PRINT["結果表示"]

    MAIN -->|エントリーポイント| CMD
    CMD -->|Cobraルーティング| CLI_CMD
    CLI_CMD -->|優先度順に| CFG
    CFG -->|フラグ| CFG
    CFG -->|環境変数| CFG
    CFG -->|config.yaml| CFG
    CLI_CMD -->|初期化| CLIENT
    CLIENT -->|リクエスト| HTTP
    HTTP -->|レスポンス| PRINT
```

[Sources: cmd/root.go:62-89](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/root.go#L62-L89)

## リクエスト・レスポンス構造

### NoteRequest / NoteResponse

serverパッケージとclientパッケージの両方で、同じJSON構造を使用します。

```go
type NoteRequest struct {
    Path        string                 `json:"path"`
    Frontmatter map[string]interface{} `json:"frontmatter,omitempty"`
    Body        string                 `json:"body,omitempty"`
}

type NoteResponse struct {
    Path        string                 `json:"path"`
    Frontmatter map[string]interface{} `json:"frontmatter,omitempty"`
    Body        string                 `json:"body,omitempty"`
    Created     bool                   `json:"created,omitempty"`
    Updated     bool                   `json:"updated,omitempty"`
    Deleted     bool                   `json:"deleted,omitempty"`
    Error       string                 `json:"error,omitempty"`
}
```

[Sources: server/handler.go:10-24, client/client.go:17-31](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L10-L24)

## 環境構成

### サーバーの環境変数と設定優先度（サーバー）

1. **コマンドラインフラグ** （最優先）
2. **設定ファイル** （--configで指定）
3. **デフォルト値** （最後の手段）

[Sources: cmd/server.go:43-54](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/server.go#L43-L54)

### CLIクライアントの環境変数と設定優先度

1. **コマンドラインフラグ** （最優先）
2. **環境変数** （OWB_SERVER, OWB_API_KEY）
3. **config.yaml** （バイナリと同じディレクトリ、またはバイナリディレクトリ）
4. **デフォルト値** （最後の手段）

[Sources: cmd/root.go:62-89](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/root.go#L62-L89)

## Frontmatter統合方式

Markdownファイルはfrontmatterとbodyを以下の形式で統合しています。

```markdown
---
title: "ノートタイトル"
tags:
  - tag1
  - tag2
---

ノートの本文がここに続きます。
```

**Frontmatter形式:**
- YAML形式（`---` で区切り）
- 最初の `---\n` でfrontmatterの開始を示す
- 2番目の `\n---\n` でfrontmatterの終了を示す
- frontmatterが存在しない場合はそのまま本文として処理

[Sources: vault/frontmatter.go:10-51](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/frontmatter.go#L10-L51)

## 関連ページ

- [システム概要](System-Overview) — obsidian-web-bridgeの全体像、プロジェクト構成、技術スタック
- [REST API仕様](REST-API-Specification) — HTTPエンドポイント一覧、リクエスト/レスポンス形式、認証方法
- [CLIコマンドリファレンス](CLI-Command-Reference) — 全CLIコマンドの使用方法、オプション、実行例
- [Vault抽象化層](Vault-Abstraction-Layer) — Vaultパッケージの設計、ファイルシステムとの連携
- [Frontmatter処理](Frontmatter-Processing) — YAMLフロントマターの解析と生成
- [設定とデプロイメント](Configuration-and-Deployment) — 設定ファイル形式、ビルド方法、サーバー起動方法
- [認証とセキュリティ](Authentication-and-Security) — Bearer トークン認証、セキュリティ対策
- [エラーハンドリング](Error-Handling) — エラー型、HTTPステータスコード、エラー対処フロー
- [HTTPクライアント実装](HTTP-Client-Implementation) — clientパッケージの設計、通信方法
- [HTTPサーバー実装](HTTP-Server-Implementation) — serverパッケージの設計、ハンドラーの実装

