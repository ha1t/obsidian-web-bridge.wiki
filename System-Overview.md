# システム概要

obsidian-web-bridge は、Obsidian vault のMarkdown ファイルを HTTP API 経由で CRUD 操作できる Go アプリケーションです。単一バイナリに REST API サーバーと CLI クライアントを同居させており、複数の端末からノート（Markdown ファイル）の作成、取得、更新、削除を統一的に行えます。本ページでは、プロジェクト構成、技術スタック、主な機能、およびシステムアーキテクチャを説明します。

## プロジェクト概要

### 目的とスコープ

obsidian-web-bridge は以下の課題を解決するために設計されました。

- ローカル Obsidian vault へのプログラマティックなアクセスを提供
- ローカルマシンと他のクライアント端末からのノート操作を可能にする
- RESTful API インターフェースを通じて、異なる環境や言語からの統一的なアクセスを実現
- ファイルシステムレベルのセキュリティ脅威（パストラバーサル、不正ファイル操作）から保護

本リポジトリは `github.com/ha1t/obsidian-web-bridge` で、単一の Go モジュールとして構成されています。

### 技術スタック

| コンポーネント | 技術 | バージョン |
|---|---|---|
| 実装言語 | Go | 1.22.2 |
| Web フレームワーク | 標準 `net/http` | - |
| CLI フレームワーク | Cobra | v1.10.2 |
| 設定フォーマット | YAML | yaml.v3 |
| モジュール管理 | Go Modules | go 1.22.2 |

Sources: [go.mod:1-10](https://github.com/ha1t/obsidian-web-bridge/blob/main/go.mod)

## システムアーキテクチャ

obsidian-web-bridge は 5 つの主要パッケージで構成されています。

```mermaid
graph TD
    User["ユーザー<br/>CLI/API"]
    CLI["CLIコマンド<br/>create/read/update/delete/server"]
    Client["Clientパッケージ<br/>HTTPクライアント"]
    Server["Serverパッケージ<br/>HTTPサーバー"]
    Vault["Vaultパッケージ<br/>ファイルシステム抽象化"]
    FileSystem["ファイルシステム<br/>Markdown ファイル"]
    Config["Configパッケージ<br/>設定管理"]

    User -->|CLIコマンド実行| CLI
    User -->|HTTP API| Server
    CLI -->|HTTP通信| Client
    Client -->|"Bearer Token認証<br/>JSON"| Server
    Server -->|ファイル操作| Vault
    Vault -->|ファイルI/O| FileSystem
    Config -->|設定読み込み| Server
    Config -->|設定読み込み| CLI
```

Sources: [server/server.go:10-17](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/server.go), [client/client.go:11-14](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go), [vault/vault.go:24-30](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go)

## パッケージ構成と責務

### 1. Server パッケージ

HTTP REST API サーバーの実装を担当します。

**主な構成要素：**

- `Server` 構造体：Vault インスタンスと API キーを保持し、HTTP ハンドラーを提供
- `Handler()` メソッド：`/api/v1/notes` エンドポイントをマウント
- `ListenAndServe()` メソッド：指定されたアドレスとポートでリッスン開始
- `authMiddleware()` ：Bearer トークンベースの認証を実装

```go
type Server struct {
	vault  *vault.Vault
	apiKey string
}

func NewServer(v *vault.Vault, apiKey string) *Server {
	return &Server{vault: v, apiKey: apiKey}
}
```

**HTTP ハンドラー：**

単一エンドポイント `/api/v1/notes` でリクエストメソッドに基づいた処理を分岐します。

| HTTP メソッド | 処理 | レスポンスコード |
|---|---|---|
| POST | ノート作成（競合時は失敗） | 201 Created / 409 Conflict / 400 Bad Request |
| GET | ノート取得（path クエリパラメーター） | 200 OK / 404 Not Found / 400 Bad Request |
| PUT | ノート更新（存在しなければ失敗） | 200 OK / 404 Not Found / 400 Bad Request |
| DELETE | ノート削除 | 200 OK / 404 Not Found / 400 Bad Request |

Sources: [server/server.go:19-29](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/server.go), [server/handler.go:26-42](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go), [server/middleware.go:8-24](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/middleware.go)

### 2. Client パッケージ

API サーバーと通信する HTTP クライアントの実装です。

**主な構成要素：**

- `Client` 構造体：baseURL、apiKey、http.Client を保持
- `New()` ：指定された baseURL と apiKey で新規 Client を生成
- `doJSON()` ：共通の HTTP リクエスト処理（Authorization ヘッダー、JSON エンコーディング）
- CRUD メソッド：`Create()`、`Read()`、`Update()`、`Delete()`

```go
type Client struct {
	baseURL string
	apiKey  string
	http    *http.Client
}
```

**特徴：**

- すべてのリクエストに `Authorization: Bearer <apiKey>` ヘッダーを自動付与
- HTTP ステータスコード 400 以上はエラーとして扱う
- レスポンスは JSON でデコード

Sources: [client/client.go:11-15, 33-39](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go)

### 3. Vault パッケージ

ファイルシステムへのアクセスを抽象化し、セキュリティ検証を一元管理します。

**主な構成要素：**

- `Vault` 構造体：vault のルートパス（rootPath）を保持
- `ValidatePath()` ：パスの妥当性チェック（詳細は後述）
- `Create()`、`Read()`、`Update()`、`Delete()` ：CRUD 操作

**パス検証ロジック：**

セキュリティを確保するため、以下の条件をすべて満たす必要があります。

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

検証項目：

- パスが空でないこと
- 絶対パスを含まないこと（相対パスのみ）
- `..` による上位ディレクトリアクセスを禁止
- `.md` 拡張子のみを許可

Sources: [vault/vault.go:32-46](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go)

### 4. Frontmatter 処理（vault パッケージ内）

Markdown ファイルの YAML frontmatter を解析・生成します。

**概要：**

Obsidian が使用する frontmatter 形式（`---` デリミタで囲まれた YAML）をサポートしています。

```
---
title: ノートタイトル
tags:
  - tag1
  - tag2
---

# 本文
本文の内容...
```

**実装：**

- `MarshalNote(frontmatter map, body string) string` ：frontmatter と body から Markdown 文字列を生成
- `UnmarshalNote(content string) (map, string, error)` ：Markdown 文字列を分離

```go
func MarshalNote(frontmatter map[string]interface{}, body string) string {
	var sb strings.Builder
	if len(frontmatter) > 0 {
		sb.WriteString("---\n")
		yamlBytes, err := yaml.Marshal(frontmatter)
		if err == nil {
			sb.Write(yamlBytes)
		}
		sb.WriteString("---\n\n")
	}
	sb.WriteString(body)
	return sb.String()
}
```

Sources: [vault/frontmatter.go:9-51](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/frontmatter.go)

### 5. Config パッケージ

YAML 形式の設定ファイルの読み込みと検証を行います。

**Config 構造体：**

```go
type Config struct {
	VaultPath string `yaml:"vault_path"`  // vault ルートパス（必須）
	Port      int    `yaml:"port"`        // ポート（デフォルト: 18484）
	APIKey    string `yaml:"api_key"`     // API キー（必須）
	Bind      string `yaml:"bind"`        // バインドアドレス（デフォルト: 0.0.0.0）
	Server    string `yaml:"server"`      // API サーバーアドレス（CLI クライアント用）
}
```

**検証：**

`Load()` 関数は以下を検証します。

- ファイルが読み込み可能であること
- YAML として有効であること
- `vault_path` が設定されていること
- `api_key` が設定されていること

Sources: [config/config.go:10-41](https://github.com/ha1t/obsidian-web-bridge/blob/main/config/config.go)

### 6. CMD パッケージ

Cobra を使用した CLI コマンドフレームワークを提供します。

**利用可能なコマンド：**

| コマンド | 機能 |
|---|---|
| `create` | 新しいノートを作成 |
| `read` | 既存ノートの内容を取得 |
| `update` | ノートの内容を更新 |
| `delete` | ノートを削除 |
| `server` | API サーバーを起動 |

**環境変数対応：**

CLI クライアントは以下の環境変数で API サーバーの接続先を指定できます。

| 環境変数 | 説明 | CLI フラグ |
|---|---|---|
| `OWB_SERVER` | API サーバーのアドレス | `--server` |
| `OWB_API_KEY` | API キー | `--api-key` |

Sources: [cmd/root.go:18-34](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/root.go), [README.md:35-40](https://github.com/ha1t/obsidian-web-bridge/blob/main/README.md)

## API リクエスト/レスポンス形式

### 共通ヘッダー

```
Authorization: Bearer <API_KEY>
Content-Type: application/json
```

### リクエスト形式

```json
{
  "path": "DailyReports/2026-03-27.md",
  "frontmatter": {
    "title": "日報",
    "date": "2026-03-27",
    "tags": ["daily"]
  },
  "body": "## 作業内容\n..."
}
```

### レスポンス形式

```json
{
  "path": "DailyReports/2026-03-27.md",
  "frontmatter": { ... },
  "body": "...",
  "created": true,
  "updated": false,
  "deleted": false,
  "error": null
}
```

Sources: [server/handler.go:10-24](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go)

## データフロー

### サーバー側：API リクエスト処理

```mermaid
sequenceDiagram
    participant Client as HTTPクライアント
    participant Server as Serverパッケージ
    participant Middleware as authMiddleware
    participant Handler as ハンドラー
    participant Vault as Vaultパッケージ
    participant FS as ファイルシステム

    Client->>Server: HTTP リクエスト
    Server->>Middleware: リクエスト受信
    Middleware->>Middleware: 認証ヘッダー検証
    alt 認証失敗
        Middleware-->>Client: 401 Unauthorized
    else 認証成功
        Middleware->>Handler: 次のハンドラーへ
        Handler->>Vault: vault メソッド呼び出し
        Vault->>Vault: ValidatePath()
        alt パス検証失敗
            Vault-->>Handler: エラー返却
        else パス検証成功
            Vault->>FS: ファイルI/O
            FS-->>Vault: ファイル/エラー
            Vault-->>Handler: frontmatter + body
        end
        Handler-->>Client: JSON レスポンス
    end
```

Sources: [server/middleware.go](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/middleware.go), [server/handler.go:44-135](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go)

### クライアント側：CLI から API 経由での操作

```mermaid
sequenceDiagram
    participant User as ユーザー
    participant CLI as CLIコマンド
    participant Client as Clientパッケージ
    participant Server as APIサーバー
    participant Vault as Vaultパッケージ

    User->>CLI: コマンド実行
    CLI->>Client: Create/Read/Update/Delete
    Client->>Client: HTTP リクエスト作成
    Client->>Server: リクエスト送信
    Server->>Vault: 操作実行
    Vault-->>Server: 結果返却
    Server-->>Client: JSON レスポンス
    Client-->>CLI: 結果返却
    CLI-->>User: 結果表示
```

Sources: [client/client.go:41-105](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go)

## エラーハンドリング

### カスタムエラー型

Vault パッケージで 2 つのカスタムエラー型を定義：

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

### HTTP ステータスコードマッピング

| 操作 | 成功 | 競合 | 不在 | 不正リクエスト |
|---|---|---|---|---|
| Create | 201 Created | 409 Conflict | - | 400 Bad Request |
| Read | 200 OK | - | 404 Not Found | 400 Bad Request |
| Update | 200 OK | - | 404 Not Found | 400 Bad Request |
| Delete | 200 OK | - | 404 Not Found | 400 Bad Request |

### 衝突時の対処フロー

ファイル作成時に既存ファイルがある場合、以下のパターンで対処できます。

```mermaid
graph TD
    Start["Create実行"] --> Conflict{"409 Conflict<br/>返却"}
    Conflict -->|Yes| Read["Read で既存<br/>内容取得"]
    Read --> Merge["クライアント側で<br/>マージ"]
    Merge --> Update["Update で<br/>更新"]
    Update --> End["完了"]
    Conflict -->|No| Success["作成成功"]
    Success --> End
```

Sources: [vault/vault.go:11-22](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go), [server/handler.go:44-66](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go), [README.md:101-109](https://github.com/ha1t/obsidian-web-bridge/blob/main/README.md)

## 主な特徴とセキュリティ

### セキュリティ機構

1. **Bearer Token 認証**
   - API キーを `Authorization: Bearer <KEY>` ヘッダーで検証
   - トークンが一致しない場合は 401 Unauthorized を返す

2. **パストラバーサル対策**
   - `..` の使用を禁止
   - 絶対パスの使用を禁止
   - `.md` 拡張子のみを許可

3. **ファイルシステム隔離**
   - すべてのファイルアクセスを vault ルートパス配下に限定
   - `filepath.Join()` を使用した安全なパス結合

Sources: [server/middleware.go:8-24](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/middleware.go), [vault/vault.go:32-46, 48-50](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go)

### CRUD 操作の保証

| 操作 | 事前条件 | 事後条件 |
|---|---|---|
| Create | ファイル未存在 | ファイル作成、frontmatter + body を格納 |
| Read | ファイル存在 | frontmatter + body を返却 |
| Update | ファイル存在 | ファイル内容を上書き |
| Delete | ファイル存在 | ファイル削除 |

Sources: [vault/vault.go:52-113](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go)

## デプロイとコンフィグレーション

### ビルド

```bash
go build -o obsidian-web-bridge .
```

### サーバー起動

**設定ファイルを使用：**

```bash
cp config.yaml.example config.yaml
# vault_path と api_key を設定
./obsidian-web-bridge server --config config.yaml
```

**コマンドラインフラグで指定：**

```bash
./obsidian-web-bridge server --vault /path/to/vault --server-api-key "secret-key"
```

### 設定パラメーター

| パラメーター | デフォルト | 説明 |
|---|---|---|
| `vault_path` | （必須） | Obsidian vault のルートパス |
| `api_key` | （必須） | API 認証キー |
| `port` | 18484 | リッスンするポート番号 |
| `bind` | 0.0.0.0 | バインドするアドレス |
| `server` | （オプション） | CLI クライアントの接続先 API サーバーアドレス |

Sources: [README.md:12-31](https://github.com/ha1t/obsidian-web-bridge/blob/main/README.md), [config/config.go:10-41](https://github.com/ha1t/obsidian-web-bridge/blob/main/config/config.go)

## ユースケース

### ユースケース 1：複数端末からの日報作成

複数の開発者が異なる端末から Obsidian の日報を作成・更新。

1. ノート PC で日報の初版を作成（POST /api/v1/notes）
2. スマートフォンから同じ日報を取得（GET /api/v1/notes?path=...）
3. スマートフォンで内容を追加し更新（PUT /api/v1/notes）
4. ノート PC で最新版を取得

### ユースケース 2：自動化スクリプトからのノート生成

バッチスクリプトから定期的にレポート形式のノートを自動生成。

```bash
curl -X POST http://api-server:18484/api/v1/notes \
  -H "Authorization: Bearer secret-key" \
  -H "Content-Type: application/json" \
  -d '{
    "path": "Reports/2026-03-27.md",
    "frontmatter": {"date": "2026-03-27"},
    "body": "# 日次レポート\n..."
  }'
```

### ユースケース 3：CLI からのローカル操作

サーバー起動後、同一マシン上の CLI クライアントでノート操作。

```bash
export OWB_SERVER=http://localhost:18484
export OWB_API_KEY=secret-key
obsidian-web-bridge create --path "Notes/test.md" --title "Test"
```

## Related Pages

- [アーキテクチャ設計](Architecture-Design) — 各パッケージの責務と設計パターン
- [REST API仕様](REST-API-Specification) — HTTP API の詳細仕様と使用例
- [CLIコマンドリファレンス](CLI-Command-Reference) — CLI コマンド一覧とオプション
- [Vault抽象化層](Vault-Abstraction-Layer) — Vault パッケージの実装詳細
- [Frontmatter処理](Frontmatter-Processing) — YAML frontmatter の処理方法
- [設定とデプロイメント](Configuration-and-Deployment) — サーバー起動と設定管理
- [認証とセキュリティ](Authentication-and-Security) — セキュリティ機構の詳細
- [エラーハンドリング](Error-Handling) — エラー処理とステータスコード
- [HTTPクライアント実装](HTTP-Client-Implementation) — Client パッケージの設計
- [HTTPサーバー実装](HTTP-Server-Implementation) — Server パッケージの設計
