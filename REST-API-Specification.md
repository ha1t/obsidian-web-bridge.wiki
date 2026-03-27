# REST API仕様

本ページはobsidian-web-bridgeが提供するHTTP APIの完全な仕様を説明します。APIはObsidianVaultのMarkdownファイルに対するCRUD操作（作成、読取、更新、削除）を実現し、複数端末からのノート操作を可能にします。[システム概要](System-Overview)で説明される通り、APIサーバーはClIクライアントと同じプロジェクト内に実装されており、統一されたインターフェースを提供します。

## 認証とセキュリティ

### Bearer トークン認証

すべてのAPIエンドポイントはBearerトークンベースの認証を要求します。リクエストには`Authorization`ヘッダーに`Bearer <API_KEY>`形式でAPIキーを含める必要があります。

```go
// middleware.go:8-24 から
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

認証に失敗した場合は`401 Unauthorized`が返されます。`Authorization`ヘッダーが存在しない、または`Bearer`プレフィックスが不正な場合、あるいはAPIキーが一致しない場合、すべて同じ401エラーが返されます。

Sources: [server/middleware.go:8-24](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/middleware.go#L8-L24)

## API エンドポイント

### ベースURL

```
http://<host>:<port>/api/v1
```

デフォルトのバインドアドレスは`0.0.0.0`、デフォルトポートは`18484`です。

| メソッド | パス | 説明 | 戻り値 |
|---------|------|------|--------|
| POST | /notes | ノート作成 | 201 Created または 409 Conflict |
| GET | /notes | ノート読取 | 200 OK または 404 Not Found |
| PUT | /notes | ノート更新 | 200 OK または 404 Not Found |
| DELETE | /notes | ノート削除 | 200 OK または 404 Not Found |

### リクエスト/レスポンス形式

#### NoteRequest (POST, PUT, DELETE用)

```go
// handler.go:10-14 から
type NoteRequest struct {
	Path        string                 `json:"path"`
	Frontmatter map[string]interface{} `json:"frontmatter,omitempty"`
	Body        string                 `json:"body,omitempty"`
}
```

- **path** (必須): ノートファイルのパス。相対パス形式で指定します（例：`DailyReports/2026-03-26.md`）
- **frontmatter** (オプション): YAMLフロントマターのメタデータをJSON形式で指定します。任意のキー・バリューペアが可能です
- **body** (オプション): Markdownテキスト本文です。改行を含むテキストに対応しています

#### NoteResponse

```go
// handler.go:16-24 から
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

- **path**: リクエストで指定されたノートパス
- **frontmatter**: YAMLフロントマターのメタデータ（読取・更新時に含まれます）
- **body**: Markdownテキスト本文（読取時に含まれます）
- **created**: 作成成功時に`true`
- **updated**: 更新成功時に`true`
- **deleted**: 削除成功時に`true`
- **error**: エラー発生時にエラーメッセージが含まれます

Sources: [server/handler.go:10-24](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L10-L24)

## エンドポイント詳細

### POST /api/v1/notes - ノート作成

新規ノートファイルを作成します。既存ファイルが存在する場合は409エラーが返されます。

**リクエスト例:**

```json
{
  "path": "DailyReports/2026-03-26.md",
  "frontmatter": {
    "title": "2026年3月26日の日報",
    "tags": ["daily-report", "team-sync"],
    "author": "Alice"
  },
  "body": "## 作業内容\n\n- APIドキュメント作成\n- テスト実装\n\n## メモ\n\n進捗順調です。"
}
```

**成功時レスポンス (201 Created):**

```json
{
  "path": "DailyReports/2026-03-26.md",
  "created": true
}
```

**衝突時レスポンス (409 Conflict):**

```json
{
  "path": "DailyReports/2026-03-26.md",
  "error": "file already exists"
}
```

パス検証エラー時は`400 Bad Request`が返されます：

```json
{
  "error": "only .md files allowed: Notes/test.txt"
}
```

Sources: [server/handler.go:44-66](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L44-L66)

### GET /api/v1/notes - ノート読取

既存ノートファイルを読取します。`path`クエリパラメータで対象ファイルを指定します。

**リクエスト例:**

```
GET /api/v1/notes?path=DailyReports%2F2026-03-26.md
Authorization: Bearer your-secret-key
```

**成功時レスポンス (200 OK):**

```json
{
  "path": "DailyReports/2026-03-26.md",
  "frontmatter": {
    "title": "2026年3月26日の日報",
    "tags": ["daily-report", "team-sync"],
    "author": "Alice"
  },
  "body": "## 作業内容\n\n- APIドキュメント作成\n- テスト実装\n\n## メモ\n\n進捗順調です。"
}
```

**ファイルなし時レスポンス (404 Not Found):**

```json
{
  "path": "DailyReports/2026-03-26.md",
  "error": "file not found"
}
```

**パラメータなし時レスポンス (400 Bad Request):**

```json
{
  "error": "path query parameter required"
}
```

Sources: [server/handler.go:68-89](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L68-L89)

### PUT /api/v1/notes - ノート更新

既存ノートファイルを更新します。ファイルが存在しない場合は404エラーが返されます。frontmatterとbodyはいずれか一方のみ指定することも、両方指定することも可能です。

**リクエスト例:**

```json
{
  "path": "DailyReports/2026-03-26.md",
  "frontmatter": {
    "title": "2026年3月26日の日報（更新）",
    "status": "completed"
  },
  "body": "## 作業内容\n\n- APIドキュメント作成\n- テスト実装\n- コードレビュー\n\n## メモ\n\n進捗順調です。本日の業務完了。"
}
```

**成功時レスポンス (200 OK):**

```json
{
  "path": "DailyReports/2026-03-26.md",
  "updated": true
}
```

**ファイルなし時レスポンス (404 Not Found):**

```json
{
  "path": "DailyReports/2026-03-26.md",
  "error": "file not found"
}
```

Sources: [server/handler.go:91-112](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L91-L112)

### DELETE /api/v1/notes - ノート削除

既存ノートファイルを削除します。ファイルが存在しない場合は404エラーが返されます。

**リクエスト例:**

```json
{
  "path": "DailyReports/2026-03-26.md"
}
```

**成功時レスポンス (200 OK):**

```json
{
  "path": "DailyReports/2026-03-26.md",
  "deleted": true
}
```

**ファイルなし時レスポンス (404 Not Found):**

```json
{
  "path": "DailyReports/2026-03-26.md",
  "error": "file not found"
}
```

Sources: [server/handler.go:114-135](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L114-L135)

## HTTPステータスコード

| コード | 意味 | 説明 |
|--------|------|------|
| 200 | OK | リクエスト成功（GET、PUT、DELETE）|
| 201 | Created | リソース作成成功（POST）|
| 400 | Bad Request | リクエスト形式エラー、パス検証失敗 |
| 401 | Unauthorized | 認証ヘッダーなし、APIキー不正 |
| 404 | Not Found | ファイルが存在しない |
| 409 | Conflict | ファイルが既に存在する（POST時）|
| 405 | Method Not Allowed | サポートされていないHTTPメソッド |

## パス検証ルール

APIサーバーは[Vault抽象化層](Vault-Abstraction-Layer)で定義されたパス検証を実施します。以下のルールに違反するパスはすべて`400 Bad Request`エラーが返されます。

```go
// vault.go:32-46 から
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

- **パスは空でない**: 空の文字列は拒否されます
- **相対パスのみ**: 絶対パス（`/`で始まるパス）は拒否されます
- **パストラバーサル防止**: `..`を含むパスは拒否されます
- **.mdファイルのみ**: `.md`以外の拡張子は拒否されます

Sources: [vault/vault.go:32-46](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go#L32-L46)

## APIリクエストフロー

```mermaid
sequenceDiagram
    participant Client as クライアント
    participant Auth as 認証ミドルウェア
    participant Handler as ハンドラー
    participant Vault as Vaultレイヤー
    participant FS as ファイルシステム

    Client->>Auth: HTTPリクエスト<br/>(Authorization ヘッダー付き)
    Auth->>Auth: Bearerトークン検証
    alt 認証失敗
        Auth-->>Client: 401 Unauthorized
    else 認証成功
        Auth->>Handler: 次のハンドラーへ
        Handler->>Handler: JSONデコード
        Handler->>Vault: CRUD操作要求
        Vault->>Vault: パス検証
        alt パス検証失敗
            Vault-->>Handler: エラー
            Handler-->>Client: 400 Bad Request
        else パス検証成功
            Vault->>FS: ファイルIO操作
            alt ファイルIO成功
                FS-->>Vault: 結果
                Vault-->>Handler: 結果
                Handler-->>Client: ステータスコード + JSON
            else ファイルIO失敗
                FS-->>Vault: エラー
                Vault-->>Handler: エラー
                Handler-->>Client: 400/404/409 + JSON
            end
        end
    end
```

Sources: [server/middleware.go:8-24](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/middleware.go#L8-L24), [server/handler.go:26-42](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L26-L42)

## curlコマンド例

### 1. ノート作成

```bash
curl -X POST http://localhost:18484/api/v1/notes \
  -H "Authorization: Bearer your-secret-key" \
  -H "Content-Type: application/json" \
  -d '{
    "path": "DailyReports/2026-03-26.md",
    "frontmatter": {
      "title": "2026年3月26日の日報",
      "tags": ["daily-report"],
      "author": "Alice"
    },
    "body": "## 作業内容\n\n- API実装\n- テスト追加"
  }'
```

成功時の応答:

```json
{
  "path": "DailyReports/2026-03-26.md",
  "created": true
}
```

### 2. ノート読取

```bash
curl -X GET "http://localhost:18484/api/v1/notes?path=DailyReports/2026-03-26.md" \
  -H "Authorization: Bearer your-secret-key"
```

応答例:

```json
{
  "path": "DailyReports/2026-03-26.md",
  "frontmatter": {
    "title": "2026年3月26日の日報",
    "tags": ["daily-report"],
    "author": "Alice"
  },
  "body": "## 作業内容\n\n- API実装\n- テスト追加"
}
```

### 3. ノート更新

```bash
curl -X PUT http://localhost:18484/api/v1/notes \
  -H "Authorization: Bearer your-secret-key" \
  -H "Content-Type: application/json" \
  -d '{
    "path": "DailyReports/2026-03-26.md",
    "body": "## 作業内容\n\n- API実装\n- テスト追加\n- ドキュメント作成"
  }'
```

成功時の応答:

```json
{
  "path": "DailyReports/2026-03-26.md",
  "updated": true
}
```

### 4. ノート削除

```bash
curl -X DELETE http://localhost:18484/api/v1/notes \
  -H "Authorization: Bearer your-secret-key" \
  -H "Content-Type: application/json" \
  -d '{"path":"DailyReports/2026-03-26.md"}'
```

成功時の応答:

```json
{
  "path": "DailyReports/2026-03-26.md",
  "deleted": true
}
```

### 5. 認証エラー例

```bash
# ヘッダーなし
curl -X GET http://localhost:18484/api/v1/notes?path=test.md

# 応答: 401 Unauthorized
```

```bash
# 不正なAPIキー
curl -X GET http://localhost:18484/api/v1/notes?path=test.md \
  -H "Authorization: Bearer wrong-key"

# 応答: 401 Unauthorized
```

### 6. パス検証エラー例

```bash
# .md以外の拡張子
curl -X POST http://localhost:18484/api/v1/notes \
  -H "Authorization: Bearer your-secret-key" \
  -H "Content-Type: application/json" \
  -d '{"path":"Notes/test.txt"}'

# 応答: 400 Bad Request
# {"error":"only .md files allowed: Notes/test.txt"}
```

```bash
# パストラバーサル試行
curl -X POST http://localhost:18484/api/v1/notes \
  -H "Authorization: Bearer your-secret-key" \
  -H "Content-Type: application/json" \
  -d '{"path":"../../../etc/passwd"}'

# 応答: 400 Bad Request
# {"error":"path traversal not allowed: ../../../etc/passwd"}
```

## エラーハンドリングパターン

### 衝突時の対処フロー

[エラーハンドリング](Error-Handling)で詳しく説明される通り、ファイル作成時に既存ファイルがある場合は409エラーが返されます。呼び出し側では以下のフローで対処できます：

```mermaid
flowchart TD
    A[ノート作成を試行] --> B{Create → 200/201?}
    B -->|Yes| C[終了]
    B -->|No: 409 Conflict| D[既存ノートをRead]
    D --> E[クライアント側でマージ]
    E --> F[Updateで更新]
    F --> C
```

### 実装例

```bash
#!/bin/bash
API_KEY="your-secret-key"
SERVER="http://localhost:18484"
PATH="DailyReports/2026-03-26.md"

# ステップ1: 作成を試みる
RESPONSE=$(curl -s -w "%{http_code}" -X POST "${SERVER}/api/v1/notes" \
  -H "Authorization: Bearer ${API_KEY}" \
  -H "Content-Type: application/json" \
  -d "{\"path\":\"${PATH}\",\"body\":\"新しい内容\"}")

HTTP_CODE="${RESPONSE: -3}"

if [ "$HTTP_CODE" = "201" ]; then
    echo "ノートを作成しました"
elif [ "$HTTP_CODE" = "409" ]; then
    echo "ファイルが既に存在します。既存内容を取得します"
    # ステップ2: 既存内容を読取
    curl -s -X GET "${SERVER}/api/v1/notes?path=${PATH}" \
      -H "Authorization: Bearer ${API_KEY}" | jq .

    # ステップ3: ここでクライアント側でマージ
    # ステップ4: 更新する
    curl -X PUT "${SERVER}/api/v1/notes" \
      -H "Authorization: Bearer ${API_KEY}" \
      -H "Content-Type: application/json" \
      -d "{\"path\":\"${PATH}\",\"body\":\"マージ後の内容\"}"
else
    echo "エラー: HTTP ${HTTP_CODE}"
fi
```

Sources: [server/handler.go:44-66](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L44-L66), [integration_test.go:30-133](https://github.com/ha1t/obsidian-web-bridge/blob/main/integration_test.go#L30-L133)

## クライアント実装リファレンス

公式のGoクライアントライブラリ（`client`パッケージ）はAPIサーバーとの通信を簡潔に記述できます。詳細は[HTTPクライアント実装](HTTP-Client-Implementation)を参照してください。

```go
// client/client.go:33-39 から
func New(baseURL, apiKey string) *Client {
	return &Client{
		baseURL: baseURL,
		apiKey:  apiKey,
		http:    &http.Client{},
	}
}
```

Goクライアント使用例:

```go
package main

import (
	"log"
	"github.com/ha1t/obsidian-web-bridge/client"
)

func main() {
	c := client.New("http://localhost:18484", "your-secret-key")

	// 作成
	err := c.Create("Notes/test.md",
		map[string]interface{}{"title": "テスト"},
		"本文です")
	if err != nil {
		log.Fatal(err)
	}

	// 読取
	fm, body, err := c.Read("Notes/test.md")
	if err != nil {
		log.Fatal(err)
	}
	log.Printf("Frontmatter: %v, Body: %s", fm, body)

	// 更新
	err = c.Update("Notes/test.md",
		map[string]interface{}{"title": "更新"},
		"更新後の本文")
	if err != nil {
		log.Fatal(err)
	}

	// 削除
	err = c.Delete("Notes/test.md")
	if err != nil {
		log.Fatal(err)
	}
}
```

Sources: [client/client.go:33-105](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L33-L105)

## 設定とサーバー起動

APIサーバーはコマンドラインから起動します。詳細な設定オプションは[設定とデプロイメント](Configuration-and-Deployment)を参照してください。

```bash
# フラグで直接指定する場合
./obsidian-web-bridge server \
  --vault /path/to/ObsidianVault \
  --server-api-key "your-secret-key" \
  --port 18484 \
  --bind 0.0.0.0
```

または設定ファイルを使用:

```bash
./obsidian-web-bridge server --config config.yaml
```

設定ファイル（config.yaml）:

```yaml
vault_path: /path/to/ObsidianVault
api_key: your-secret-key
port: 18484
bind: 0.0.0.0
```

Sources: [cmd/server.go:21-87](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/server.go#L21-L87), [config/config.go:10-41](https://github.com/ha1t/obsidian-web-bridge/blob/main/config/config.go#L10-L41)

## HTTPサーバーの内部実装

APIサーバーの実装詳細については[HTTPサーバー実装](HTTP-Server-Implementation)を参照してください。サーバーはシンプルな`http.ServeMux`ベースの実装で、認証ミドルウェアを通すすべてのリクエストを処理します。

```go
// server.go:19-23 から
func (s *Server) Handler() http.Handler {
	mux := http.NewServeMux()
	mux.HandleFunc("/api/v1/notes", s.handleNotes)
	return s.authMiddleware(mux)
}
```

Sources: [server/server.go:19-23](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/server.go#L19-L23)

## Related Pages

- [システム概要](System-Overview) — プロジェクト構成、技術スタック、APIサーバーとCLIクライアントの関係
- [アーキテクチャ設計](Architecture-Design) — システム全体構成、各パッケージの責務、データフロー
- [認証とセキュリティ](Authentication-and-Security) — 認証メカニズム、パストラバーサル対策、セキュリティベストプラクティス
- [エラーハンドリング](Error-Handling) — エラー型、ステータスコード、エラー対処フロー
- [HTTPサーバー実装](HTTP-Server-Implementation) — サーバーの実装詳細、ミドルウェアの仕組み
- [HTTPクライアント実装](HTTP-Client-Implementation) — クライアントライブラリの使用方法
- [Vault抽象化層](Vault-Abstraction-Layer) — パス検証ロジック、CRUD操作の詳細
- [Frontmatter処理](Frontmatter-Processing) — YAMLメタデータの解析と生成
- [CLIコマンドリファレンス](CLI-Command-Reference) — CLIからのAPI利用方法
