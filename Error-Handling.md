# エラーハンドリング

本ページは、obsidian-web-bridge におけるエラー処理の仕組みを説明します。エラー型の定義、HTTP ステータスコード、エラーメッセージ、および各操作（CRUD 操作）のエラーハンドリングフローについて詳細に記述します。

## エラー型定義

obsidian-web-bridge では、Vault 層（ファイルシステム操作層）で定義された 2 つの主要なエラー型を使用します。これらのエラーは Go の `errors.New()` で定義されており、`errors.Is()` で検出できます。

### errAlreadyExists

ファイルがすでに存在する場合に返されます。Create 操作でファイルが既に存在するときに発生します。

**定義**: `vault/vault.go:12`
```go
errAlreadyExists = errors.New("file already exists")
```

**検出関数**:
```go
func IsErrAlreadyExists(err error) bool {
	return errors.Is(err, errAlreadyExists)
}
```

この関数は `server/handler.go` の Create ハンドラで使用され、409 Conflict ステータスコードにマップされます。

Sources: [vault/vault.go:12-18](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go#L12-L18)

### errNotFound

ファイルが見つからない場合に返されます。Read、Update、Delete 操作でファイルが存在しないときに発生します。

**定義**: `vault/vault.go:13`
```go
errNotFound = errors.New("file not found")
```

**検出関数**:
```go
func IsErrNotFound(err error) bool {
	return errors.Is(err, errNotFound)
}
```

この関数は複数のハンドラで使用され、404 Not Found ステータスコードにマップされます。

Sources: [vault/vault.go:13-22](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go#L13-L22)

## HTTP ステータスコード

HTTP API では、以下のステータスコードを使用します。

| ステータスコード | 説明 | 発生シーン | 応答例 |
|---|---|---|---|
| 201 Created | リソース作成成功 | Create 操作成功 | `{"path":"notes/test.md","created":true}` |
| 200 OK | リクエスト成功 | Read 操作成功、Update 成功、Delete 成功 | `{"path":"notes/test.md","body":"...","frontmatter":{...}}` |
| 400 Bad Request | リクエスト形式が不正 | 無効なパス（空文字列、絶対パス、パストラバーサル）、JSON デコードエラー、.md 以外の拡張子 | `{"error":"path traversal not allowed: ../etc/passwd"}` |
| 401 Unauthorized | API キーが無効または不足 | Authorization ヘッダなし、Bearer トークンなし、API キー不一致 | `{"error":"authorization header required"}` |
| 405 Method Not Allowed | HTTP メソッドが非対応 | 定義されていない HTTP メソッド | `{"error":"method not allowed"}` |
| 409 Conflict | ファイルがすでに存在 | Create 操作でファイルが既に存在 | `{"error":"file already exists","path":"notes/test.md"}` |
| 404 Not Found | ファイルが見つからない | Read、Update、Delete でファイルが存在しない | `{"error":"file not found","path":"notes/test.md"}` |

Sources: [server/handler.go:44-135](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L44-L135), [server/middleware.go:8-24](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/middleware.go#L8-L24)

## エラーメッセージ

### パストバリデーションエラー

Vault 層の `ValidatePath()` メソッドは、以下のエラーメッセージを返します。

**メッセージ一覧**:

| エラー | メッセージ | 原因 |
|---|---|---|
| 空パス | `path is empty` | パス文字列が空 |
| 絶対パス | `absolute path not allowed: /etc/passwd` | パスが `/` で始まっている |
| パストラバーサル | `path traversal not allowed: ../etc/passwd` | パスに `..` を含む |
| 拡張子エラー | `only .md files allowed: notes/test.txt` | `.md` 以外の拡張子 |

**実装**: `vault/vault.go:32-46`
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

Sources: [vault/vault.go:32-46](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go#L32-L46)

### API レスポンスのエラーメッセージ

HTTP API ハンドラが返すエラーメッセージは、JSON フォーマットで `error` フィールドに格納されます。

**Create 操作でのエラーメッセージ**:
- パストバリデーション失敗: `"path traversal not allowed: ../etc/passwd"`
- ファイル重複: `"file already exists"`
- その他: バリデーション失敗メッセージ

**Read 操作でのエラーメッセージ**:
- path パラメータなし: `"path query parameter required"`
- ファイルなし: `"file not found"`
- パストバリデーション失敗: `"path is empty"` など

Sources: [server/handler.go:44-89](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L44-L89)

## エラーハンドリングフロー

### Create 操作（POST /api/v1/notes）

Create 操作のエラーハンドリングは以下のフローに従います。

```mermaid
flowchart TD
    A["POST /api/v1/notes<br/>リクエスト受信"] --> B{"JSON<br/>デコード<br/>成功?"}
    B -->|No| C["400 Bad Request<br/>invalid request body"]
    B -->|Yes| D["Path バリデーション"]
    D -->|失敗| E["400 Bad Request<br/>エラーメッセージ"]
    D -->|成功| F{"ファイル<br/>存在確認"}
    F -->|存在| G["409 Conflict<br/>file already exists"]
    F -->|不存在| H["ディレクトリ作成<br/>ファイル作成"]
    H -->|成功| I["201 Created<br/>created:true"]
    H -->|失敗| J["400 Bad Request<br/>エラー詳細"]
    C --> K["レスポンス返却"]
    E --> K
    G --> K
    I --> K
    J --> K
```

**実装**: `server/handler.go:44-66`
```go
func (s *Server) handleCreate(w http.ResponseWriter, r *http.Request) {
	var req NoteRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		w.WriteHeader(http.StatusBadRequest)
		json.NewEncoder(w).Encode(NoteResponse{Error: "invalid request body"})
		return
	}

	err := s.vault.Create(req.Path, req.Frontmatter, req.Body)
	if err != nil {
		if vault.IsErrAlreadyExists(err) {
			w.WriteHeader(http.StatusConflict)
			json.NewEncoder(w).Encode(NoteResponse{Error: "file already exists", Path: req.Path})
			return
		}
		w.WriteHeader(http.StatusBadRequest)
		json.NewEncoder(w).Encode(NoteResponse{Error: err.Error()})
		return
	}

	w.WriteHeader(http.StatusCreated)
	json.NewEncoder(w).Encode(NoteResponse{Path: req.Path, Created: true})
}
```

Sources: [server/handler.go:44-66](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L44-L66)

### Read 操作（GET /api/v1/notes）

Read 操作のエラーハンドリングは以下のフローに従います。

```mermaid
flowchart TD
    A["GET /api/v1/notes<br/>リクエスト受信"] --> B{"path<br/>パラメータ<br/>存在?"}
    B -->|No| C["400 Bad Request<br/>path query parameter required"]
    B -->|Yes| D["Path バリデーション"]
    D -->|失敗| E["400 Bad Request<br/>エラーメッセージ"]
    D -->|成功| F{"ファイル<br/>読込"]
    F -->|存在しない| G["404 Not Found<br/>file not found"]
    F -->|その他エラー| H["400 Bad Request<br/>エラー詳細"]
    F -->|成功| I["200 OK<br/>frontmatter+body"]
    C --> J["レスポンス返却"]
    E --> J
    G --> J
    H --> J
    I --> J
```

**実装**: `server/handler.go:68-89`
```go
func (s *Server) handleRead(w http.ResponseWriter, r *http.Request) {
	notePath := r.URL.Query().Get("path")
	if notePath == "" {
		w.WriteHeader(http.StatusBadRequest)
		json.NewEncoder(w).Encode(NoteResponse{Error: "path query parameter required"})
		return
	}

	fm, body, err := s.vault.Read(notePath)
	if err != nil {
		if vault.IsErrNotFound(err) {
			w.WriteHeader(http.StatusNotFound)
			json.NewEncoder(w).Encode(NoteResponse{Error: "file not found", Path: notePath})
			return
		}
		w.WriteHeader(http.StatusBadRequest)
		json.NewEncoder(w).Encode(NoteResponse{Error: err.Error()})
		return
	}

	json.NewEncoder(w).Encode(NoteResponse{Path: notePath, Frontmatter: fm, Body: body})
}
```

Sources: [server/handler.go:68-89](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L68-L89)

### Update 操作（PUT /api/v1/notes）

Update 操作のエラーハンドリングは以下のフローに従います。

```mermaid
flowchart TD
    A["PUT /api/v1/notes<br/>リクエスト受信"] --> B{"JSON<br/>デコード<br/>成功?"}
    B -->|No| C["400 Bad Request<br/>invalid request body"]
    B -->|Yes| D["Path バリデーション"]
    D -->|失敗| E["400 Bad Request<br/>エラーメッセージ"]
    D -->|成功| F{"ファイル<br/>存在確認"}
    F -->|存在しない| G["404 Not Found<br/>file not found"]
    F -->|存在| H["ファイル更新"]
    H -->|成功| I["200 OK<br/>updated:true"]
    H -->|失敗| J["400 Bad Request<br/>エラー詳細"]
    C --> K["レスポンス返却"]
    E --> K
    G --> K
    I --> K
    J --> K
```

Sources: [server/handler.go:91-112](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L91-L112)

### Delete 操作（DELETE /api/v1/notes）

Delete 操作のエラーハンドリングは以下のフローに従います。

```mermaid
flowchart TD
    A["DELETE /api/v1/notes<br/>リクエスト受信"] --> B{"JSON<br/>デコード<br/>成功?"}
    B -->|No| C["400 Bad Request<br/>invalid request body"]
    B -->|Yes| D["Path バリデーション"]
    D -->|失敗| E["400 Bad Request<br/>エラーメッセージ"]
    D -->|成功| F{"ファイル<br/>存在確認"}
    F -->|存在しない| G["404 Not Found<br/>file not found"]
    F -->|存在| H["ファイル削除"]
    H -->|成功| I["200 OK<br/>deleted:true"]
    H -->|失敗| J["400 Bad Request<br/>エラー詳細"]
    C --> K["レスポンス返却"]
    E --> K
    G --> K
    I --> K
    J --> K
```

Sources: [server/handler.go:114-135](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L114-L135)

## パストバリデーションエラーの詳細

### 検証項目

Vault パッケージの `ValidatePath()` メソッドは、4 つのセキュリティ検証を実施します。

#### 1. 空文字列チェック

空のパス文字列を拒否します。これはすべての操作で必須チェックです。

```
入力: ""
結果: エラー "path is empty"
```

#### 2. 絶対パスチェック

`filepath.IsAbs()` を使用して、絶対パスを拒否します。これにより、ファイルシステムのルートや親ディレクトリへのアクセスを防止します。

```
入力: "/etc/passwd"
結果: エラー "absolute path not allowed: /etc/passwd"
```

#### 3. パストラバーサル対策

パス文字列に `..` を含む場合を拒否します。これは Go の標準ライブラリとは異なり、`.Clean()` の使用ではなく、明示的に `..` を検出する実装です。

```
入力: "../../../etc/passwd"
結果: エラー "path traversal not allowed: ../../../etc/passwd"

入力: "notes/../../../etc/passwd"
結果: エラー "path traversal not allowed: notes/../../../etc/passwd"
```

#### 4. ファイル拡張子チェック

`.md` 拡張子のみを許可します。

```
入力: "notes/test.txt"
結果: エラー "only .md files allowed: notes/test.txt"

入力: "notes/test"
結果: エラー "only .md files allowed: notes/test"
```

Sources: [vault/vault.go:32-46](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go#L32-L46)

## 認証エラー

### Authorization ミドルウェア

すべての API リクエストは `authMiddleware` を通過します。認証に失敗した場合、処理はハンドラに到達せず、401 Unauthorized を返します。

**処理フロー**:

```mermaid
flowchart TD
    A["HTTP リクエスト受信"] --> B{"Authorization<br/>ヘッダ<br/>存在?"}
    B -->|No| C["401 Unauthorized<br/>authorization header required"]
    B -->|Yes| D{"Bearer<br/>プレフィックス<br/>確認"}
    D -->|No| E["401 Unauthorized<br/>invalid api key"]
    D -->|Yes| F{"API キー<br/>一致?"}
    F -->|No| E
    F -->|Yes| G["ハンドラに<br/>処理を委譲"]
    C --> H["エラー応答"]
    E --> H
    G --> I["API 処理"]
```

**実装**: `server/middleware.go:8-24`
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

**エラーシナリオ**:

| シナリオ | Authorization ヘッダ | 結果 |
|---|---|---|
| ヘッダなし | （ヘッダなし） | 401 - `authorization header required` |
| Bearer プレフィックスなし | `XXXYYYZZZ` | 401 - `invalid api key` |
| API キー不一致 | `Bearer invalid_key` | 401 - `invalid api key` |
| 正しい API キー | `Bearer correct_key` | 処理継続 |

Sources: [server/middleware.go:8-24](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/middleware.go#L8-L24)

## クライアント側のエラー処理

### HTTP ステータスコード検査

Client パッケージの `doJSON()` メソッドでは、すべてのステータスコード 400 以上をエラーと見なします。

**実装**: `client/client.go:41-72`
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

### エラーメッセージフォーマット

クライアントで返されるエラーは以下の形式に統一されます。

```
API error (409): file already exists
API error (404): file not found
API error (401): invalid api key
failed to encode request: <詳細>
request failed: <詳細>
failed to decode response: <詳細>
```

Sources: [client/client.go:41-72](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L41-L72)

### 各操作でのエラー処理

Client パッケージの各メソッドは、`doJSON()` の戻り値を利用します。エラーが発生した場合、そのまま呼び出し元に伝播されます。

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

Sources: [client/client.go:74-105](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go#L74-L105)

## エラーハンドリングのベストプラクティス

### API の利用者向け

1. **409 Conflict の処理**: Create 操作で 409 が返された場合、ファイルがすでに存在することを示しています。既存ファイルをアップデートするか、ファイル名を変更してから再度 Create を実行してください。

2. **404 Not Found の処理**: Read、Update、Delete で 404 が返された場合、ファイルが見つかりません。パスが正しいか確認してください。

3. **400 Bad Request の処理**: パストバリデーション失敗、無効な JSON、または path パラメータの不足が原因です。エラーメッセージを確認し、リクエストを修正してください。

4. **401 Unauthorized の処理**: API キーが無効です。Authorization ヘッダに正しい Bearer トークンを含めてください。

### パスの指定方法

- 相対パスのみを使用してください（例: `notes/test.md`、`folder/subfolder/note.md`）
- パスは必ず `.md` で終わってください
- `..` は使用しないでください
- 空の文字列は指定しないでください

## 関連ページ

- [REST API仕様](REST-API-Specification) — HTTP API エンドポイント、リクエスト/レスポンス形式、認証方法
- [Vault抽象化層](Vault-Abstraction-Layer) — ファイルシステム操作、パス検証ロジック、CRUD 操作の実装
- [認証とセキュリティ](Authentication-and-Security) — API キー管理、パストラバーサル対策、セキュリティベストプラクティス
- [HTTPサーバー実装](HTTP-Server-Implementation) — ハンドラの実装、ミドルウェアの仕組み、リクエスト処理フロー
- [HTTPクライアント実装](HTTP-Client-Implementation) — クライアントの設計、API サーバーとの通信方法
