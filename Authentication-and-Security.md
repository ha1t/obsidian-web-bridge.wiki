# 認証とセキュリティ

このページは、obsidian-web-bridgeにおけるAPI認証メカニズム、APIキー管理、パストラバーサル対策、ファイル検証ロジック、セキュリティベストプラクティスについて説明します。[システム概要](System-Overview)で述べられているように、obsidian-web-bridgeはObsidian Vaultのメモ管理を行うHTTPサーバーとCLIクライアントで構成されており、クライアントからサーバーへの全リクエストは認証を通じて保護されています。本ページは、これらのセキュリティメカニズムの実装詳細とベストプラクティスを詳述します。

## API認証メカニズム

obsidian-web-bridgeはBearer トークン方式のAPI認証を採用しており、すべてのHTTPリクエストに対してAuthorizationヘッダーによる認証を行います。

### Bearer トークンベースの認証フロー

```mermaid
sequenceDiagram
    participant Client as CLIクライアント
    participant Server as HTTPサーバー
    participant Middleware as 認証ミドルウェア
    participant Handler as リクエストハンドラ

    Client->>Server: GET /api/v1/notes<br/>Authorization: Bearer {api_key}
    Server->>Middleware: リクエスト受信
    Middleware->>Middleware: Authorizationヘッダー検証<br/>Bearer プレフィックス確認<br/>APIキー比較
    alt 認証成功
        Middleware->>Handler: リクエスト処理続行
        Handler->>Handler: ビジネスロジック処理
        Handler->>Client: JSONレスポンス
    else 認証失敗
        Middleware->>Client: 401 Unauthorized
    end
```

Sources: [server/middleware.go:8-24](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/middleware.go)

### 認証ミドルウェアの実装

認証ミドルウェアは、すべてのAPIエンドポイントへのリクエスト前に実行される保護機構です。ミドルウェアは以下の検証ステップを実行します：

1. **Authorizationヘッダーの存在確認**：ヘッダーが空の場合は401ステータスで拒否
2. **Bearer プレフィックスの削除**：`Authorization: Bearer {token}` 形式から`Bearer `プレフィックスを削除
3. **APIキーの比較**：削除されたトークンがサーバーに設定されたAPIキーと一致するか確認
4. **エラーレスポンス**：失敗時は`{"error":"invalid api key"}`とともに401ステータスを返却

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

Sources: [server/middleware.go:8-24](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/middleware.go)

## APIキー管理

APIキーはシステムの認証情報の中核です。obsidian-web-bridgeではAPIキーの管理を複数の層で実現します。

### 設定ファイルでのAPIキー定義

APIキーは設定ファイル（YAML形式）で定義されます。サーバー起動時に設定ファイルから読み込まれ、メモリ内のServer構造体に保存されます。

```go
type Config struct {
	VaultPath string `yaml:"vault_path"`
	Port      int    `yaml:"port"`
	APIKey    string `yaml:"api_key"`
	Bind      string `yaml:"bind"`
	Server    string `yaml:"server"`
}
```

Sources: [config/config.go:10-16](https://github.com/ha1t/obsidian-web-bridge/blob/main/config/config.go)

APIキー設定ファイルから読み込まれる際に必須値として検証されます。APIKeyフィールドが空の場合、設定ロードは失敗し、エラーが返却されます。

```go
if cfg.APIKey == "" {
	return nil, fmt.Errorf("api_key is required")
}
```

Sources: [config/config.go:36-38](https://github.com/ha1t/obsidian-web-bridge/blob/main/config/config.go)

### APIキーの複数の指定方法

CLIクライアント側では、APIキーを複数の方法で指定することができます。これにより、開発環境、本番環境、CI/CD環境など、様々な環境での柔軟な運用が可能です。

```mermaid
graph TD
    A["APIキー取得処理"] --> B{"コマンドラインフラグ<br/>--api-key"}
    B -->|指定あり| C["フラグ値を使用"]
    B -->|指定なし| D{"環境変数<br/>OWB_API_KEY"}
    D -->|設定あり| E["環境変数値を使用"]
    D -->|設定なし| F{"設定ファイル<br/>config.yaml"}
    F -->|読み込み成功| G["設定ファイル値を使用"]
    F -->|読み込み失敗| H["空文字列"]

    C --> I["APIクライアント初期化"]
    E --> I
    G --> I
    H --> I
```

Sources: [cmd/root.go:78-89](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/root.go)

1. **コマンドラインフラグ**：`--api-key` フラグで直接指定（最優先）
2. **環境変数**：`OWB_API_KEY` 環境変数で指定（次の優先度）
3. **設定ファイル**：`config.yaml` の `api_key` フィールド（最後の優先度）

この多層的なアプローチにより、セキュリティと利便性のバランスが取られています。

### サーバー側のAPIキー保管

サーバー起動時、APIキーは設定ファイルから読み込まれ、Server構造体のメンバ変数として保管されます。

```go
type Server struct {
	vault  *vault.Vault
	apiKey string
}

func NewServer(v *vault.Vault, apiKey string) *Server {
	return &Server{vault: v, apiKey: apiKey}
}
```

Sources: [server/server.go:10-17](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/server.go)

APIキーはメモリ上に保管されるため、サーバープロセスの停止後は失われます。サーバー実行中、APIキーはハンドラーやミドルウェアからアクセス可能です。

## パストラバーサル対策

パストラバーサル攻撃は、ファイルパス内の`../`などの相対パス操作を悪用して、指定されたディレクトリ外のファイルへのアクセスを試みる攻撃です。obsidian-web-bridgeは、Vault抽象化層において複層的なパス検証を実施し、この脅威に対抗します。

### パス検証ロジック

すべてのファイルアクセス操作（作成、読み取り、更新、削除）では、事前にパス検証関数`ValidatePath`が呼び出されます。この関数は、複数の検証ルールをチェックします。

```mermaid
graph TD
    A["ファイルアクセスリクエスト"] --> B["ValidatePath実行"]
    B --> C{"パス空チェック"}
    C -->|空| D["エラー: path is empty"]
    C -->|非空| E{"絶対パスチェック"}
    E -->|絶対パス| F["エラー: absolute path not allowed"]
    E -->|相対パス| G{"パストラバーサルチェック"}
    G -->|'..を含む| H["エラー: path traversal not allowed"]
    G -->|含まない| I{"拡張子チェック"}
    I -->|.md以外| J["エラー: only .md files allowed"]
    I -->|.md| K["検証成功"]
    K --> L["ファイル操作実行"]
```

Sources: [vault/vault.go:32-46](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go)

### 検証ルールの詳細

**1. 空パスの拒否**
```go
if notePath == "" {
	return fmt.Errorf("path is empty")
}
```

**2. 絶対パスの拒否**
```go
if filepath.IsAbs(notePath) {
	return fmt.Errorf("absolute path not allowed: %s", notePath)
}
```
このチェックにより、クライアントが`/etc/passwd`などのシステム全体へのアクセスを試みることを防ぎます。

**3. パストラバーサル文字列の拒否**
```go
if strings.Contains(notePath, "..") {
	return fmt.Errorf("path traversal not allowed: %s", notePath)
}
```
このチェックにより、`folder/../../../etc/passwd`というような相対パス操作を用いた脱出を防ぎます。

**4. ファイル拡張子の制限**
```go
if filepath.Ext(notePath) != ".md" {
	return fmt.Errorf("only .md files allowed: %s", notePath)
}
```
Markdownファイルのみへのアクセスを許可し、実行ファイルや設定ファイルへのアクセスを防ぎます。

Sources: [vault/vault.go:32-46](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go)

### パス結合の安全性

ファイルパスの結合には`filepath.Join`を使用します。この関数は、提供されたパスコンポーネントを正規化して結合するため、パストラバーサル攻撃に対して堅牢です。

```go
func (v *Vault) fullPath(notePath string) string {
	return filepath.Join(v.rootPath, notePath)
}
```

Sources: [vault/vault.go:48-50](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go)

`ValidatePath`による検証済みのパスのみが`fullPath`に渡されるため、結合後のパスはVault rootPath配下に限定されます。

## ファイル検証ロジック

ファイル検証は、単なるパス検証に留まりません。実際のファイル操作時に、物理ファイルシステムレベルでの追加検証も実施されます。

### Create操作での検証

Create操作では、ファイルが既に存在しないことを確認します。

```go
func (v *Vault) Create(notePath string, frontmatter map[string]interface{}, body string) error {
	if err := v.ValidatePath(notePath); err != nil {
		return err
	}

	fp := v.fullPath(notePath)
	if _, err := os.Stat(fp); err == nil {
		return fmt.Errorf("%w: %s", errAlreadyExists, notePath)
	}

	dir := filepath.Dir(fp)
	if err := os.MkdirAll(dir, 0755); err != nil {
		return fmt.Errorf("failed to create directory: %w", err)
	}

	content := MarshalNote(frontmatter, body)
	return os.WriteFile(fp, []byte(content), 0644)
}
```

Sources: [vault/vault.go:52-69](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go)

1. パス検証
2. ファイル存在確認（`os.Stat`）
3. 親ディレクトリ作成（`os.MkdirAll`）
4. コンテンツのマーシャリング
5. ファイル書き込み

### Read操作での検証

Read操作では、ファイルが存在することを確認します。

```go
func (v *Vault) Read(notePath string) (map[string]interface{}, string, error) {
	if err := v.ValidatePath(notePath); err != nil {
		return nil, "", err
	}

	fp := v.fullPath(notePath)
	data, err := os.ReadFile(fp)
	if err != nil {
		if os.IsNotExist(err) {
			return nil, "", fmt.Errorf("%w: %s", errNotFound, notePath)
		}
		return nil, "", err
	}

	return UnmarshalNote(string(data))
}
```

Sources: [vault/vault.go:71-86](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go)

`os.IsNotExist`を使用して、ファイル不在エラーを明確に区別し、クライアントに適切なエラーメッセージを返却します。

### Update・Delete操作での検証

Update・Delete操作でも同様に、操作対象のファイルが存在することを事前に確認します。

```go
func (v *Vault) Update(notePath string, frontmatter map[string]interface{}, body string) error {
	if err := v.ValidatePath(notePath); err != nil {
		return err
	}

	fp := v.fullPath(notePath)
	if _, err := os.Stat(fp); os.IsNotExist(err) {
		return fmt.Errorf("%w: %s", errNotFound, notePath)
	}

	content := MarshalNote(frontmatter, body)
	return os.WriteFile(fp, []byte(content), 0644)
}
```

Sources: [vault/vault.go:88-100](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go)

## HTTPリクエスト/レスポンスの安全性

### Content-Typeの明示的設定

すべてのレスポンスでは、Content-Typeを明示的に`application/json`に設定します。

```go
func (s *Server) handleNotes(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")
	// ...
}
```

Sources: [server/handler.go:26-28](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go)

これにより、XSS（クロスサイトスクリプティング）攻撃を防ぎ、ブラウザが応答をJSONとして解釈するよう強制します。

### エラーレスポンスの構造化

APIのエラーレスポンスはJSON形式で統一されており、ステータスコードとエラーメッセージが明確に分離されます。

```go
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

Sources: [server/handler.go:16-24](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go)

### HTTPメソッドによるセマンティック区別

APIエンドポイント（`/api/v1/notes`）は単一のハンドラーで複数のHTTPメソッドをサポートし、メソッドに応じた処理を実行します。

```go
switch r.Method {
case http.MethodPost:
	s.handleCreate(w, r)
case http.MethodGet:
	s.handleRead(w, r)
case http.MethodPut:
	s.handleUpdate(w, r)
case http.MethodDelete:
	s.handleDelete(w, r)
default:
	w.WriteHeader(http.StatusMethodNotAllowed)
	json.NewEncoder(w).Encode(NoteResponse{Error: "method not allowed"})
}
```

Sources: [server/handler.go:29-42](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go)

## HTTPクライアント側の認証実装

CLIクライアントは、リクエスト送信時にAPIキーをBearer トークンとしてAuthorizationヘッダーに設定します。

```go
func (c *Client) doJSON(method, path string, reqBody interface{}) (*noteResponse, error) {
	// ... リクエスト準備 ...
	req, err := http.NewRequest(method, c.baseURL+path, &bodyBuf)
	if err != nil {
		return nil, fmt.Errorf("failed to create request: %w", err)
	}
	req.Header.Set("Authorization", "Bearer "+c.apiKey)
	req.Header.Set("Content-Type", "application/json")

	resp, err := c.http.Do(req)
	if err != nil {
		return nil, fmt.Errorf("request failed: %w", err)
	}
	defer resp.Body.Close()
	// ... レスポンス処理 ...
}
```

Sources: [client/client.go:41-72](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go)

## セキュリティベストプラクティス

### 本番環境でのデプロイメント

1. **APIキーの安全な管理**
   - APIキーを設定ファイルに記載する場合は、ファイルのアクセス権限を厳格に制限してください（例：600）
   - 環境変数を使用する場合は、CI/CDシステムのシークレット機能を活用してください
   - コマンドラインフラグでAPIキーを指定する場合は、プロセスリスト（`ps`コマンド）で露出しないよう注意してください

2. **HTTPSの使用**
   - 本番環境では必ずHTTPSを使用してください
   - APIキーは平文で送信されるため、TLS/SSLによる暗号化が必須です
   - 自己署名証明書ではなく、信頼されたCAから発行された証明書を使用してください

3. **ネットワークセグメンテーション**
   - HTTPサーバーのバインドアドレスは、デフォルトの`0.0.0.0`から、許可されたネットワークセグメントに限定してください
   - ファイアウォールルールで、APIサーバーへのアクセスを信頼されたホストのみに制限してください

4. **ログ記録とモニタリング**
   - 認証失敗は詳細にログに記録してください
   - 定期的なログレビューにより、不正なアクセス試行を検出してください
   - 異常なパターン（高频度の認証失敗など）を検出するための監視設定をしてください

### 開発環境での実践

1. **テスト用APIキーの使用**
   - 本番用APIキーを開発環境に流出させないでください
   - テスト用に異なるAPIキーを使用してください

2. **バージョン管理への機密情報の混入防止**
   - 設定ファイルにAPIキーを記載する場合は、`.gitignore`に追加してください
   - コミットメッセージやコード内にAPIキーを記載しないでください

3. **クライアント側の検証**
   - クライアントは401レスポンスを適切に処理し、ユーザーに適切なエラーメッセージを表示してください
   - APIキーの有効期限やローテーション戦略を検討してください

## 脅威モデルと対策

| 脅威 | 対策 | 実装場所 |
|------|------|---------|
| 認証なしのAPIアクセス | Bearer トークン認証 | server/middleware.go |
| Vaultディレクトリ外のファイルアクセス | パストラバーサル検証 | vault/vault.go:ValidatePath |
| 意図しないファイル種の操作 | .md拡張子チェック | vault/vault.go:ValidatePath |
| 平文でのAPIキー送信 | HTTPS推奨 | 運用ガイドライン |
| 認証情報のプロセスリスト露出 | 環境変数/ファイル推奨 | cmd/root.go |
| ファイル存在状態の推測 | 明確なエラー区別 | vault/vault.go、server/handler.go |

## 関連ページ

- [システム概要](System-Overview) — obsidian-web-bridgeの全体像、プロジェクト構成、技術スタック、主な特徴
- [REST API仕様](REST-API-Specification) — HTTP APIエンドポイント一覧、リクエスト/レスポンス形式、具体的なcurlコマンド例
- [Vault抽象化層](Vault-Abstraction-Layer) — Vaultパッケージの設計、パス検証ロジック、CRUD操作の詳細
- [エラーハンドリング](Error-Handling) — エラー型、HTTPステータスコード、エラー処理フロー
- [HTTP サーバー実装](HTTP-Server-Implementation) — サーバーパッケージの設計、ハンドラー、ミドルウェアの仕組み
- [HTTPクライアント実装](HTTP-Client-Implementation) — クライアントパッケージの設計、リクエスト/レスポンス処理