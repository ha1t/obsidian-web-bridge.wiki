# HTTPクライアント実装

このページではobsidian-web-bridgeの`client`パッケージについて説明します。CLIアプリケーションがリモートのAPIサーバーと通信するためのHTTPクライアント実装、APIサーバーとの通信プロトコル、リクエスト/レスポンス処理、エラーハンドリング戦略について詳細に解説します。システム全体については[システム概要](System-Overview)、API仕様については[REST API仕様](REST-API-Specification)を参照してください。

## 概要

clientパッケージはobsidian-web-bridgeのCLIツールがAPIサーバーと通信するためのHTTPクライアントライブラリを提供します。Goの標準`net/http`パッケージを基盤とし、Bearer トークンベースの認証、JSON形式のリクエスト/レスポンス処理、統一的なエラーハンドリングを実装しています。

```mermaid
graph TD
    CLI["CLIコマンド<br/>create/read/update/delete"]
    Client["Client<br/>baseURL, apiKey, http.Client"]
    doJSON["doJSON<br/>リクエスト/レスポンス処理"]
    APIServer["APIサーバー<br/>/api/v1/notes"]
    Vault["Vaultパッケージ<br/>ファイルシステム操作"]

    CLI -->|client.New| Client
    CLI -->|Create/Read/Update/Delete| Client
    Client -->|HTTP通信| doJSON
    doJSON -->|Bearer認証| APIServer
    APIServer -->|Vault操作| Vault
```

## Client構造体の設計

### 構造体定義

clientパッケージの中心はClient構造体で、APIサーバーとの通信に必要な情報を保持します。

**Sources:** [client/client.go:11-15](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L11-L15)

```go
type Client struct {
	baseURL string
	apiKey  string
	http    *http.Client
}
```

各フィールドの役割：

| フィールド | 型 | 説明 |
|-----------|-----|------|
| `baseURL` | `string` | APIサーバーのベースURL（例：`http://localhost:18484`） |
| `apiKey` | `string` | Bearer トークン認証用のAPIキー |
| `http` | `*http.Client` | Goの標準HTTPクライアント。実際のHTTP通信を実行 |

### 初期化

Clientの初期化は`New`関数を通じて行われます。

**Sources:** [client/client.go:33-39](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L33-L39)

```go
func New(baseURL, apiKey string) *Client {
	return &Client{
		baseURL: baseURL,
		apiKey:  apiKey,
		http:    &http.Client{},
	}
}
```

通常、CLIコマンドから以下のように初期化されます：

**Sources:** [cmd/create.go:31-32](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/create.go#L31-L32)

```go
c := client.New(getServerAddr(), getAPIKey())
```

## リクエスト/レスポンス型

### noteRequest構造体

サーバーに送信されるリクエストのデータ構造：

**Sources:** [client/client.go:17-21](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L17-L21)

```go
type noteRequest struct {
	Path        string                 `json:"path"`
	Frontmatter map[string]interface{} `json:"frontmatter,omitempty"`
	Body        string                 `json:"body,omitempty"`
}
```

| フィールド | 型 | 必須 | 説明 |
|-----------|-----|------|------|
| `Path` | `string` | ◯ | ノートファイルのパス（例：`Notes/example.md`） |
| `Frontmatter` | `map[string]interface{}` | × | YAMLフロントマターのキー・バリュー（省略可） |
| `Body` | `string` | × | マークダウン本文（省略可） |

### noteResponse構造体

サーバーから受信するレスポンスのデータ構造：

**Sources:** [client/client.go:23-31](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L23-L31)

```go
type noteResponse struct {
	Path        string                 `json:"path"`
	Frontmatter map[string]interface{} `json:"frontmatter,omitempty"`
	Body        string                 `json:"body,omitempty"`
	Created     bool                   `json:"created,omitempty"`
	Updated     bool                   `json:"updated,omitempty"`
	Deleted     bool                   `json:"deleted,omitempty"`
	Error       string                 `json:"error,omitempty"`
}
```

| フィールド | 型 | 説明 |
|-----------|-----|------|
| `Path` | `string` | リクエストされたノートパス |
| `Frontmatter` | `map[string]interface{}` | 読み取り時に返されるフロントマター |
| `Body` | `string` | 読み取り時に返されるマークダウン本文 |
| `Created` | `bool` | 作成操作が成功したかを示すフラグ |
| `Updated` | `bool` | 更新操作が成功したかを示すフラグ |
| `Deleted` | `bool` | 削除操作が成功したかを示すフラグ |
| `Error` | `string` | エラーが発生した場合のエラーメッセージ |

## 通信プロトコル

### doJSONメソッド

すべてのHTTP通信はdoJSONメソッドを通じて行われます。このメソッドはリクエストの構築、送信、レスポンス処理の全体を担当します。

**Sources:** [client/client.go:41-72](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L41-L72)

```go
func (c *Client) doJSON(method, path string, reqBody interface{}) (*noteResponse, error) {
	var bodyBuf bytes.Buffer
	if reqBody != nil {
		if err := json.NewEncoder(&bodyBuf).Encode(reqBody); err != nil {
			return nil, fmt.Errorf("failed to encode request: %w", err)
		}
	}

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

	var noteResp noteResponse
	if err := json.NewDecoder(resp.Body).Decode(&noteResp); err != nil {
		return nil, fmt.Errorf("failed to decode response: %w", err)
	}

	if resp.StatusCode >= 400 {
		return &noteResp, fmt.Errorf("API error (%d): %s", resp.StatusCode, noteResp.Error)
	}

	return &noteResp, nil
}
```

#### 処理フロー

```mermaid
sequenceDiagram
    participant CLI
    participant Client
    participant doJSON
    participant HTTP["http.Client"]
    participant Server["APIサーバー"]

    CLI->>Client: Create/Read/Update/Delete
    Client->>doJSON: 呼び出し
    doJSON->>doJSON: リクエストボディをJSON化
    doJSON->>doJSON: http.NewRequest生成
    doJSON->>doJSON: Authorization ヘッダ設定
    doJSON->>doJSON: Content-Type ヘッダ設定
    doJSON->>HTTP: Do(req)
    HTTP->>Server: HTTP通信
    Server-->>HTTP: レスポンス返信
    HTTP-->>doJSON: resp
    doJSON->>doJSON: ステータスコード判定
    doJSON->>doJSON: レスポンスボディをJSON化
    doJSON-->>Client: noteResponse, error
    Client-->>CLI: 結果
```

### 認証ヘッダ

すべてのリクエストにBearer トークンベースの認証ヘッダを含めます：

```
Authorization: Bearer {apiKey}
```

**Sources:** [client/client.go:53-54](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L53-L54)

サーバー側でこのヘッダを検証します：

**Sources:** [server/middleware.go:8-24](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/middleware.go#L8-L24)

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

## CRUD操作

### Create（ノート作成）

新規ノートをサーバーに作成します。

**Sources:** [client/client.go:74-81](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L74-L81)

```go
func (c *Client) Create(notePath string, frontmatter map[string]interface{}, body string) error {
	_, err := c.doJSON("POST", "/api/v1/notes", noteRequest{
		Path:        notePath,
		Frontmatter: frontmatter,
		Body:        body,
	})
	return err
}
```

- **HTTPメソッド:** POST
- **エンドポイント:** `/api/v1/notes`
- **期待するステータスコード:** 201 Created
- **エラー時:** 409 Conflict（ファイル既に存在）、400 Bad Request（パス検証エラー）

### Read（ノート読み取り）

サーバーからノートを読み取ります。

**Sources:** [client/client.go:83-89](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L83-L89)

```go
func (c *Client) Read(notePath string) (map[string]interface{}, string, error) {
	resp, err := c.doJSON("GET", "/api/v1/notes?path="+url.QueryEscape(notePath), nil)
	if err != nil {
		return nil, "", err
	}
	return resp.Frontmatter, resp.Body, nil
}
```

- **HTTPメソッド:** GET
- **エンドポイント:** `/api/v1/notes?path={notePath}`
- **クエリパラメータ:** `path` (URL エンコード)
- **戻り値:** `(frontmatter, body, error)`
- **エラー時:** 404 Not Found（ファイル不在）、400 Bad Request（パス検証エラー）

### Update（ノート更新）

既存ノートをサーバーで更新します。

**Sources:** [client/client.go:91-98](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L91-L98)

```go
func (c *Client) Update(notePath string, frontmatter map[string]interface{}, body string) error {
	_, err := c.doJSON("PUT", "/api/v1/notes", noteRequest{
		Path:        notePath,
		Frontmatter: frontmatter,
		Body:        body,
	})
	return err
}
```

- **HTTPメソッド:** PUT
- **エンドポイント:** `/api/v1/notes`
- **期待するステータスコード:** 200 OK
- **エラー時:** 404 Not Found（ファイル不在）、400 Bad Request（パス検証エラー）

### Delete（ノート削除）

サーバーからノートを削除します。

**Sources:** [client/client.go:100-105](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L100-L105)

```go
func (c *Client) Delete(notePath string) error {
	_, err := c.doJSON("DELETE", "/api/v1/notes", noteRequest{
		Path: notePath,
	})
	return err
}
```

- **HTTPメソッド:** DELETE
- **エンドポイント:** `/api/v1/notes`
- **期待するステータスコード:** 200 OK
- **エラー時:** 404 Not Found（ファイル不在）、400 Bad Request（パス検証エラー）

## エラーハンドリング

### エラー処理戦略

クライアントはサーバーからのレスポンスステータスコードとエラーメッセージに基づいてエラーを処理します。

```mermaid
graph TD
    Request["HTTPリクエスト送信"]
    Response{"ステータスコード確認"}
    Success["StatusCode < 400"]
    Error["StatusCode >= 400"]
    ParseError["レスポンス解析エラー"]
    NetworkError["ネットワークエラー"]

    Request -->|成功| Response
    Request -->|失敗| NetworkError
    Response -->|成功| Success
    Response -->|失敗| Error
    Success -->|JSON解析| ParseError
    Error -->|JSON解析| ParseError
    ParseError -->|OK| Return["noteResponse, nil"]
    ParseError -->|NG| ErrorReturn["nil, error"]
    Error --> ErrorReturn2["noteResponse, APIError"]
    Success --> Return
```

### ステータスコード処理

| ステータスコード | 意味 | 説明 |
|----------------|------|------|
| 201 Created | Create成功 | クライアント側ではエラーとして扱わない |
| 200 OK | Read/Update/Delete成功 | 通常の成功 |
| 400 Bad Request | リクエスト形式エラー | パス検証失敗、不正なJSON等 |
| 404 Not Found | ファイル不在 | 読み取り・更新・削除時のファイル未検出 |
| 409 Conflict | 衝突エラー | Create時にファイルが既に存在 |
| 401 Unauthorized | 認証エラー | APIキー不正、ヘッダ欠落 |

**Sources:** [client/client.go:67-69](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L67-L69)

```go
if resp.StatusCode >= 400 {
	return &noteResp, fmt.Errorf("API error (%d): %s", resp.StatusCode, noteResp.Error)
}
```

400以上のステータスコードを受け取った場合、noteResponseとエラーの両方を返します。呼び出し側はこのエラーを検査して、適切な処理を行います。

### エラーパターン例

#### ファイル既在エラー（Create時）

```
API error (409): file already exists
```

サーバーハンドラが`vault.IsErrAlreadyExists(err)`で検出します。

**Sources:** [server/handler.go:54-57](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L54-L57)

```go
if vault.IsErrAlreadyExists(err) {
	w.WriteHeader(http.StatusConflict)
	json.NewEncoder(w).Encode(NoteResponse{Error: "file already exists", Path: req.Path})
	return
}
```

#### ファイル不在エラー（Read/Update/Delete時）

```
API error (404): file not found
```

サーバーハンドラが`vault.IsErrNotFound(err)`で検出します。

**Sources:** [server/handler.go:78-81](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L78-L81)

```go
if vault.IsErrNotFound(err) {
	w.WriteHeader(http.StatusNotFound)
	json.NewEncoder(w).Encode(NoteResponse{Error: "file not found", Path: notePath})
	return
}
```

### エンコード/デコードエラー

リクエストのJSON化やレスポンスのJSON解析に失敗した場合、doJSON内で直ちにエラーを返します。

**Sources:** [client/client.go:44-46](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L44-L46)

```go
if err := json.NewEncoder(&bodyBuf).Encode(reqBody); err != nil {
	return nil, fmt.Errorf("failed to encode request: %w", err)
}
```

**Sources:** [client/client.go:63-65](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L63-L65)

```go
if err := json.NewDecoder(resp.Body).Decode(&noteResp); err != nil {
	return nil, fmt.Errorf("failed to decode response: %w", err)
}
```

### ネットワークエラー

ネットワーク障害やサーバー接続不可の場合、http.Client.Do()がエラーを返します。

**Sources:** [client/client.go:56-58](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L56-L58)

```go
resp, err := c.http.Do(req)
if err != nil {
	return nil, fmt.Errorf("request failed: %w", err)
}
```

## CLIでの使用例

### create コマンド

CLIの`create`コマンドはクライアントを使用してノートを作成します。

**Sources:** [cmd/create.go:31-34](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/create.go#L31-L34)

```go
c := client.New(getServerAddr(), getAPIKey())
if err := c.Create(createPath, fm, body); err != nil {
	return err
}
```

CLIは設定またはコマンドラインオプション、環境変数からサーバーアドレスとAPIキーを取得します。その後、Clientを初期化してCRUD操作を実行します。

## テスト

clientパッケージのテストはhttptest.NewServerを使用したモックサーバーで実施されます。

### テスト例：Create

**Sources:** [client/client_test.go:20-38](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client_test.go#L20-L38)

```go
func TestClientCreate(t *testing.T) {
	ts := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		if r.Method != "POST" {
			t.Errorf("method = %s, want POST", r.Method)
		}
		if r.Header.Get("Authorization") != "Bearer test-key" {
			t.Errorf("auth header missing or wrong")
		}
		w.WriteHeader(http.StatusCreated)
		json.NewEncoder(w).Encode(mockNoteResponse{Path: "Notes/test.md", Created: true})
	}))
	defer ts.Close()

	c := New(ts.URL, "test-key")
	err := c.Create("Notes/test.md", map[string]interface{}{"title": "test"}, "body")
	if err != nil {
		t.Fatalf("Create失敗: %v", err)
	}
}
```

### テスト例：409 Conflict

**Sources:** [client/client_test.go:40-52](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client_test.go#L40-L52)

```go
func TestClientCreateConflict(t *testing.T) {
	ts := httptest.NewServer(http.HandlerFunc(func(w http.ResponseWriter, r *http.Request) {
		w.WriteHeader(http.StatusConflict)
		json.NewEncoder(w).Encode(mockNoteResponse{Error: "file already exists", Path: "Notes/test.md"})
	}))
	defer ts.Close()

	c := New(ts.URL, "test-key")
	err := c.Create("Notes/test.md", nil, "body")
	if err == nil {
		t.Fatal("409でエラーが返るべき")
	}
}
```

## セキュリティ考慮事項

### Bearer トークン認証

クライアントはすべてのリクエストでBearer トークンを送信します。トークンはHTTPヘッダで送信されるため、必ずHTTPSを使用してください。本番環境ではHTTPを避けてください。

詳細は[認証とセキュリティ](Authentication-and-Security)を参照してください。

### パス検証

クライアント自身はパスを検証しませんが、サーバー側で以下の検証が実施されます：

- パスが空でないこと
- 絶対パスでないこと
- `..`を含まないこと（パストラバーサル対策）
- `.md`で終わること（Markdownファイルのみ）

これらの検証はVaultパッケージで実施されます。詳細は[Vault抽象化層](Vault-Abstraction-Layer)を参照してください。

### リクエスト検証

サーバーは全リクエストのJSONボディを検証し、不正な形式の場合は400 Bad Requestを返します。

## 設定とAPIキー管理

APIキーとサーバーアドレスは以下から取得されます：

| ソース | 優先順位 | 説明 |
|--------|---------|------|
| 環境変数 | 最高 | `OBSIDIAN_SERVER`、`OBSIDIAN_API_KEY` |
| コマンドラインフラグ | 中 | `--server`、`--api-key` |
| 設定ファイル | 最低 | YAML設定ファイルの`server`、`api_key` |

詳細は[設定とデプロイメント](Configuration-and-Deployment)を参照してください。

## サマリー

client パッケージは以下の機能を提供します：

- **HTTPクライアント管理**: baseURL、APIキー、http.Clientの統一管理
- **統一的な通信インターフェース**: doJSONメソッドによる全HTTP通信の一元化
- **CRUD操作**: Create、Read、Update、Deleteの四つの基本操作
- **認証**: Bearer トークンベースの自動認証ヘッダ付加
- **エラーハンドリング**: ステータスコードに基づく詳細なエラー処理
- **テスト対応**: httptest.NewServerでのモック可能な設計

## Related Pages

- [システム概要](System-Overview) — obsidian-web-bridgeの全体像とプロジェクト構成
- [REST API仕様](REST-API-Specification) — HTTP APIエンドポイント詳細
- [CLIコマンドリファレンス](CLI-Command-Reference) — CLIコマンドの使用方法
- [HTTPサーバー実装](HTTP-Server-Implementation) — APIサーバー実装の詳細
- [認証とセキュリティ](Authentication-and-Security) — 認証とセキュリティ
- [エラーハンドリング](Error-Handling) — エラー処理の詳細
- [Vault抽象化層](Vault-Abstraction-Layer) — ファイルシステム操作の抽象化
