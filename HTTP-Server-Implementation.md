# HTTPサーバー実装

本ページは、obsidian-web-bridgeプロジェクトのHTTPサーバーパッケージ（`server`）の設計、ハンドラー実装、ミドルウェアの仕組み、リクエスト処理フロー、レスポンス形式を詳細に説明します。このページは、[システム概要](System-Overview)および[アーキテクチャ設計](Architecture-Design)と連携し、サーバーレイヤーの具体的な実装を深掘りします。

## サーバー全体アーキテクチャ

HTTPサーバーは、クライアントからのリクエストを受け取り、[Vault抽象化層](Vault-Abstraction-Layer)を介してNote（マークダウンファイル）に対するCRUD操作を実行し、JSON形式のレスポンスを返します。サーバーパッケージは、Go標準ライブラリの`net/http`をベースにしており、認証、ルーティング、エラーハンドリングを統合的に管理しています。

### リクエスト処理フロー

```mermaid
sequenceDiagram
    participant Client
    participant AuthMW as 認証ミドルウェア
    participant Router as ルーター
    participant Handler as ハンドラー
    participant Vault as Vaultレイヤー

    Client->>AuthMW: HTTPリクエスト<br/>(Authorization ヘッダー付き)
    AuthMW->>AuthMW: Bearerトークン検証
    alt トークン無効
        AuthMW-->>Client: 401 Unauthorized
    else トークン有効
        AuthMW->>Router: 次へ
        Router->>Handler: メソッド別ハンドラへ振り分け
        Handler->>Handler: リクエストボディ解析
        Handler->>Vault: CRUD操作実行
        Vault-->>Handler: 結果またはエラー
        Handler->>Handler: レスポンス構築
        Handler-->>Client: JSON レスポンス
    end
```

## Server構造体とハンドラー設定

### Server構造体の定義

Serverは、VaultインスタンスとAPI認証キーを保持する構造体です。Sources: [server/server.go:10-13](https://github.com/ha1t/obsidian-web-bridge)

```go
type Server struct {
	vault  *vault.Vault
	apiKey string
}
```

Serverは以下の責務を持ちます：
- Vaultとの通信を仲介
- 認証トークンの検証
- HTTP ハンドラーの登録と管理
- リスニング（ポートバインド）

### NewServer関数

Sources: [server/server.go:15-17](https://github.com/ha1t/obsidian-web-bridge)

```go
func NewServer(v *vault.Vault, apiKey string) *Server {
	return &Server{vault: v, apiKey: apiKey}
}
```

### Handler関数でのルーティング設定

Sources: [server/server.go:19-23](https://github.com/ha1t/obsidian-web-bridge)

`Handler()`メソッドは、HTTPルーターを設定し、認証ミドルウェアを適用します。

```go
func (s *Server) Handler() http.Handler {
	mux := http.NewServeMux()
	mux.HandleFunc("/api/v1/notes", s.handleNotes)
	return s.authMiddleware(mux)
}
```

このフローは：
1. `http.NewServeMux()`で新規ルーターを作成
2. `/api/v1/notes`エンドポイントを`handleNotes`ハンドラーに登録
3. ルーター全体に認証ミドルウェアをラップして返却

## 認証ミドルウェア

### authMiddlewareの実装

Sources: [server/middleware.go:8-24](https://github.com/ha1t/obsidian-web-bridge)

認証ミドルウェアは、すべてのリクエストに対してBearer トークンの検証を行います。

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

認証の検証ステップ：
1. **Authorizationヘッダーの確認**：ヘッダーが存在しない場合は401を返却
2. **Bearerプレフィックスの削除**：`Authorization: Bearer <token>`から`<token>`を抽出
3. **トークン検証**：抽出したトークンとサーバーの`apiKey`を比較
4. **検証失敗時の処理**：不一致または形式エラーの場合は401を返却
5. **次のハンドラーへの委譲**：検証成功時は`next.ServeHTTP(w, r)`で次のハンドラーを実行

## ハンドラーの実装

### メソッド別ハンドラー振り分け

Sources: [server/handler.go:26-42](https://github.com/ha1t/obsidian-web-bridge)

`handleNotes`は、HTTPメソッドに基づいてCRUD操作を振り分けます。

```go
func (s *Server) handleNotes(w http.ResponseWriter, r *http.Request) {
	w.Header().Set("Content-Type", "application/json")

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
}
```

#### ルーティングマッピング

| HTTPメソッド | ハンドラー関数 | 操作 | ステータスコード |
|:---:|:---:|:---:|:---:|
| POST | `handleCreate` | Note作成 | 201 Created |
| GET | `handleRead` | Note読み取り | 200 OK |
| PUT | `handleUpdate` | Note更新 | 200 OK |
| DELETE | `handleDelete` | Note削除 | 200 OK |
| その他 | - | - | 405 Method Not Allowed |

### リクエスト型とレスポンス型

Sources: [server/handler.go:10-24](https://github.com/ha1t/obsidian-web-bridge)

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

**NoteRequest**の役割：
- `Path`：Note のファイルパス（相対パス、`.md`拡張子必須）
- `Frontmatter`：YAMLフロントマターをMap形式で送信（オプション）
- `Body`：Markdownボディテキスト（オプション）

**NoteResponse**の役割：
- `Path`、`Frontmatter`、`Body`：リクエストされたNoteの情報を返却
- `Created`、`Updated`、`Deleted`：操作の成功フラグ
- `Error`：エラーメッセージ（エラー発生時のみ）

### Create ハンドラー

Sources: [server/handler.go:44-66](https://github.com/ha1t/obsidian-web-bridge)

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

**Create処理フロー**：
1. リクエストボディをJSONとしてデコード
2. `Vault.Create()`を実行
3. エラーハンドリング：
   - `IsErrAlreadyExists()`がtrueの場合は409（Conflict）
   - その他のエラーは400（Bad Request）
4. 成功時は201（Created）で`Created: true`を返却

### Read ハンドラー

Sources: [server/handler.go:68-89](https://github.com/ha1t/obsidian-web-bridge)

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

**Read処理フロー**：
1. URLクエリパラメータ`path`を取得
2. 空の場合は400（Bad Request）を返却
3. `Vault.Read()`を実行して、Frontmatterとボディを取得
4. エラーハンドリング：
   - `IsErrNotFound()`がtrueの場合は404（Not Found）
   - その他のエラーは400（Bad Request）
5. 成功時は200（OK）で、Frontmatter、Body、Pathを返却

### Update ハンドラー

Sources: [server/handler.go:91-112](https://github.com/ha1t/obsidian-web-bridge)

```go
func (s *Server) handleUpdate(w http.ResponseWriter, r *http.Request) {
	var req NoteRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		w.WriteHeader(http.StatusBadRequest)
		json.NewEncoder(w).Encode(NoteResponse{Error: "invalid request body"})
		return
	}

	err := s.vault.Update(req.Path, req.Frontmatter, req.Body)
	if err != nil {
		if vault.IsErrNotFound(err) {
			w.WriteHeader(http.StatusNotFound)
			json.NewEncoder(w).Encode(NoteResponse{Error: "file not found", Path: req.Path})
			return
		}
		w.WriteHeader(http.StatusBadRequest)
		json.NewEncoder(w).Encode(NoteResponse{Error: err.Error()})
		return
	}

	json.NewEncoder(w).Encode(NoteResponse{Path: req.Path, Updated: true})
}
```

**Update処理フロー**：
1. リクエストボディをJSONとしてデコード
2. `Vault.Update()`を実行
3. エラーハンドリング：
   - `IsErrNotFound()`がtrueの場合は404（Not Found）
   - その他のエラーは400（Bad Request）
4. 成功時は200（OK）で`Updated: true`を返却

### Delete ハンドラー

Sources: [server/handler.go:114-135](https://github.com/ha1t/obsidian-web-bridge)

```go
func (s *Server) handleDelete(w http.ResponseWriter, r *http.Request) {
	var req NoteRequest
	if err := json.NewDecoder(r.Body).Decode(&req); err != nil {
		w.WriteHeader(http.StatusBadRequest)
		json.NewEncoder(w).Encode(NoteResponse{Error: "invalid request body"})
		return
	}

	err := s.vault.Delete(req.Path)
	if err != nil {
		if vault.IsErrNotFound(err) {
			w.WriteHeader(http.StatusNotFound)
			json.NewEncoder(w).Encode(NoteResponse{Error: "file not found", Path: req.Path})
			return
		}
		w.WriteHeader(http.StatusBadRequest)
		json.NewEncoder(w).Encode(NoteResponse{Error: err.Error()})
		return
	}

	json.NewEncoder(w).Encode(NoteResponse{Path: req.Path, Deleted: true})
}
```

**Delete処理フロー**：
1. リクエストボディをJSONとしてデコード
2. `Vault.Delete()`を実行
3. エラーハンドリング：
   - `IsErrNotFound()`がtrueの場合は404（Not Found）
   - その他のエラーは400（Bad Request）
4. 成功時は200（OK）で`Deleted: true`を返却

## エラーハンドリング

HTTPサーバーは、Vaultレイヤーから返却されるエラーを、適切なHTTPステータスコードにマッピングします。Sources: [vault/vault.go:11-22](https://github.com/ha1t/obsidian-web-bridge)

Vaultの定義するエラー型：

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

### ステータスコードマッピング

| エラー条件 | HTTPステータスコード | 説明 |
|:---|:---:|:---|
| Authorizationヘッダー欠落 | 401 Unauthorized | 認証トークンが提供されていない |
| トークン無効 | 401 Unauthorized | APIキーが一致していない |
| JSONデコードエラー | 400 Bad Request | リクエストボディが無効なJSON |
| パス検証エラー | 400 Bad Request | パスが空、絶対パス、パストラバーサル、`.md`以外 |
| ファイル重複（Create時） | 409 Conflict | 同じパスのファイルが既に存在 |
| ファイル未検出（Read/Update/Delete時） | 404 Not Found | 指定されたパスのファイルが存在しない |
| その他のエラー | 400 Bad Request | ディレクトリ作成失敗、ファイルI/Oエラーなど |
| 許可されないHTTPメソッド | 405 Method Not Allowed | サポートされていないHTTPメソッド |

## サーバー起動フロー

Sources: [cmd/server.go:21-87](https://github.com/ha1t/obsidian-web-bridge)

### コマンドラインから起動時の流れ

```mermaid
flowchart TD
    A[serverコマンド実行] --> B{設定ファイル指定？}
    B -->|Yes| C[YAML設定読み込み]
    B -->|No| D[フラグから設定構築]
    C --> E[フラグで上書き]
    D --> E
    E --> F{VaultPath設定済み？}
    F -->|No| G[エラー: Vault path未指定]
    F -->|Yes| H{APIKey設定済み？}
    H -->|No| I[エラー: API key未指定]
    H -->|Yes| J{VaultPath存在？}
    J -->|No| K[エラー: Vault path存在しない]
    J -->|Yes| L[Vault初期化]
    L --> M[Server初期化]
    M --> N[ListenAndServe実行]
    N --> O[ポートでリッスン開始]
```

### ListenAndServe関数

Sources: [server/server.go:25-29](https://github.com/ha1t/obsidian-web-bridge)

```go
func (s *Server) ListenAndServe(bind string, port int) error {
	addr := fmt.Sprintf("%s:%d", bind, port)
	fmt.Printf("Starting server on %s\n", addr)
	return http.ListenAndServe(addr, s.Handler())
}
```

このメソッドは：
1. バインドアドレスとポート番号から、リスニングアドレスを構築
2. サーバー起動メッセージをコンソール出力
3. 指定したアドレスでHTTPサーバーをリッスン開始

## テストと検証

Sources: [server/server_test.go:1-200](https://github.com/ha1t/obsidian-web-bridge)

テストスイートは、認証、CRUD操作、エラーハンドリングを検証します。

### テスト構成

```mermaid
flowchart LR
    A[TestAuthMiddleware_ValidKey] --> B[認証成功]
    C[TestAuthMiddleware_InvalidKey] --> D[認証失敗]
    E[TestAuthMiddleware_NoHeader] --> F[ヘッダー欠落]
    G[TestCreateNote] --> H[作成成功]
    I[TestCreateNoteConflict] --> J[重複エラー]
    K[TestReadNote] --> L[読み取り成功]
    M[TestReadNoteNotFound] --> N[未検出エラー]
    O[TestUpdateNote] --> P[更新成功]
    Q[TestDeleteNote] --> R[削除成功]
```

### テスト実行例

テストサーバーは一時ディレクトリを使用し、各テストケースで独立したVault環境を構築します。

```go
func setupTestServer(t *testing.T) *Server {
	t.Helper()
	dir := t.TempDir()
	v := vault.New(dir)
	return NewServer(v, "test-api-key")
}
```

## HTTPレスポンス例

### 成功レスポンス（Create）

```json
{
  "path": "Notes/test.md",
  "created": true
}
```

ステータスコード：201 Created

### 成功レスポンス（Read）

```json
{
  "path": "Notes/test.md",
  "frontmatter": {
    "title": "テスト",
    "date": "2026-03-27"
  },
  "body": "これはノートの本文です。"
}
```

ステータスコード：200 OK

### エラーレスポンス（既に存在）

```json
{
  "path": "Notes/test.md",
  "error": "file already exists"
}
```

ステータスコード：409 Conflict

### エラーレスポンス（未検出）

```json
{
  "path": "Notes/nonexistent.md",
  "error": "file not found"
}
```

ステータスコード：404 Not Found

### エラーレスポンス（認証失敗）

```json
{"error":"invalid api key"}
```

ステータスコード：401 Unauthorized

## ハンドラーデザインパターン

### 一貫したエラーハンドリング

すべてのハンドラーは、同一の構造に従います：

1. **入力検証**：リクエストボディまたはクエリパラメータの検証
2. **ビジネスロジック実行**：Vaultレイヤーへの呼び出し
3. **エラー分類**：エラータイプに基づくステータスコード選択
4. **レスポンス送信**：JSON形式でのレスポンス返却

### ステータスコード設定の位置づけ

ハンドラーは、`json.NewEncoder().Encode()`の前に`w.WriteHeader()`を実行します。これはGoの`http.ResponseWriter`の仕様として、ヘッダー送信後のステータスコード変更が無効になるため、必須です。

Sources: [server/handler.go:44-66](https://github.com/ha1t/obsidian-web-bridge)

## ミドルウェアチェーン

Serverの設計では、認証ミドルウェアは全ハンドラーの外側に配置されます。

```
クライアント
    ↓
認証ミドルウェア（authMiddleware）
    ↓
ルーター（http.ServeMux）
    ↓
ハンドラー（handleNotes）
    ↓
メソッド別ハンドラー（handleCreate, handleRead, など）
```

このチェーンにより、認証を一度で検証してから、ルーティングが行われます。

## Related Pages

- [システム概要](System-Overview) — プロジェクト全体像と主な特徴
- [アーキテクチャ設計](Architecture-Design) — 各パッケージの責務とコンポーネント間の相互作用
- [REST API仕様](REST-API-Specification) — HTTPエンドポイントの詳細仕様
- [Vault抽象化層](Vault-Abstraction-Layer) — Vaultパッケージの実装詳細
- [認証とセキュリティ](Authentication-and-Security) — Bearer トークン認証とセキュリティベストプラクティス
- [エラーハンドリング](Error-Handling) — エラー型とステータスコードの詳細
- [テスト戦略](Testing-Strategy) — テスト構成とテストケースの詳細
