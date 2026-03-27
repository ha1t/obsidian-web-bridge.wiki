# Vault抽象化層

Vault抽象化層は、obsidian-web-bridgeプロジェクトにおいてObsidian Vaultのファイルシステム操作を統一的に管理するコアコンポーネントです。ファイルシステムへの直接アクセスを抽象化し、セキュリティ検証、Frontmatter処理、CRUD操作を提供します。[アーキテクチャ設計](Architecture-Design)で説明されるシステム全体の中で、vaultパッケージはすべてのノート（Markdownファイル）の読み取り、書き込み、削除を担当し、HTTPサーバー([HTTPサーバー実装](HTTP-Server-Implementation))とCLIクライアント([CLIコマンドリファレンス](CLI-Command-Reference))から利用されます。

## Vault抽象化層の概要

Vaultパッケージは、Obsidian Vaultディレクトリをプログラムから安全にアクセスするための抽象化レイヤーです。ファイルシステムとの直接通信を隠蔽し、パストラバーサル攻撃の防止、YAML Frontmatterの自動処理、統一されたエラーハンドリングを提供します。

```mermaid
graph TD
    A["HTTPサーバー"] -->|vault.Create/Read/Update/Delete| B["Vault<br/>抽象化層"]
    C["CLIコマンド"] -->|vault操作| B
    D["設定ファイル<br/>config.yaml"] -->|VaultPath| B
    B -->|パス検証| E["パストバリデータ<br/>ValidatePath"]
    B -->|Frontmatter処理| F["MarshalNote<br/>UnmarshalNote"]
    B -->|ファイルI/O| G["ファイルシステム<br/>Vault Directory"]
    B -->|エラーハンドリング| H["エラー型<br/>errAlreadyExists<br/>errNotFound"]
```

## Vault構造体の設計

Vault構造体は単一の責務を持つ極めてシンプルな設計です。

```go
type Vault struct {
	rootPath string
}

func New(rootPath string) *Vault {
	return &Vault{rootPath: rootPath}
}
```

Sources: [vault/vault.go:24-30](github.com/ha1t/obsidian-web-bridge)

**Vaultの責務**：
- Vaultディレクトリの根パスを保持
- すべてのノートパスを相対パスとして正規化
- ファイルシステム操作のエントリーポイント

**fullPath()内部メソッド**：
相対パス文字列をファイルシステムの絶対パスに変換します。

```go
func (v *Vault) fullPath(notePath string) string {
	return filepath.Join(v.rootPath, notePath)
}
```

Sources: [vault/vault.go:48-50](github.com/ha1t/obsidian-web-bridge)

## パス検証ロジック

セキュリティの中核となるパス検証は、ValidatePathメソッドで実装されています。すべてのCRUD操作の直前に実行され、パストラバーサル攻撃、絶対パスの注入、非Markdownファイルへのアクセスを防止します。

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

Sources: [vault/vault.go:32-46](github.com/ha1t/obsidian-web-bridge)

### パス検証フロー

```mermaid
graph TD
    A["パス文字列受け取り"] --> B{"空かどうか"}
    B -->|Yes| C["エラー: empty"]
    B -->|No| D{"絶対パスか"}
    D -->|Yes| E["エラー: absolute"]
    D -->|No| F{".. を含むか"}
    F -->|Yes| G["エラー: traversal"]
    F -->|No| H{".md拡張子か"}
    H -->|Yes| I["検証成功"]
    H -->|No| J["エラー: extension"]
```

### 検証規則と具体例

| 入力パス | 検証結果 | 理由 |
|---------|--------|------|
| `Notes/test.md` | ✓ 合格 | 相対パス、.md拡張子 |
| `DailyReports/2026/03/report.md` | ✓ 合格 | ネストされた相対パス |
| `../etc/passwd` | ✗ 拒否 | `..`を含むパストラバーサル |
| `Notes/../../../etc/passwd` | ✗ 拒否 | 中間パスの`..` |
| `/etc/passwd` | ✗ 拒否 | 絶対パス |
| `Notes/test.txt` | ✗ 拒否 | .md以外の拡張子 |
| `` (空) | ✗ 拒否 | 空のパス文字列 |

Sources: [vault/vault_test.go:16-41](github.com/ha1t/obsidian-web-bridge)

## Frontmatter処理

Obsidian Vaultの標準形式であるYAML Frontmatterの処理は、MarshalNoteとUnmarshalNoteの2つの関数で実現されます。

### MarshalNote: メモリからMarkdownへ

MarshalNoteは、Goのmapとして保持されているfrontmatterデータとbodyテキストをMarkdown形式の文字列に変換します。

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

Sources: [vault/frontmatter.go:10-24](github.com/ha1t/obsidian-web-bridge)

### UnmarshalNote: Markdownからメモリへ

UnmarshalNoteは、ファイルから読み込んだMarkdown文字列をYAML Frontmatterとbodyに分割します。

```go
func UnmarshalNote(content string) (map[string]interface{}, string, error) {
	frontmatter := make(map[string]interface{})

	if !strings.HasPrefix(content, "---\n") {
		return frontmatter, content, nil
	}

	// 2つ目の---を探す
	rest := content[4:] // "---\n" の後
	endIdx := strings.Index(rest, "\n---")
	if endIdx == -1 {
		return frontmatter, content, nil
	}

	yamlStr := rest[:endIdx]
	if err := yaml.Unmarshal([]byte(yamlStr), &frontmatter); err != nil {
		return nil, "", err
	}

	// ---の後の本文を取得（先頭の改行を除去）
	body := rest[endIdx+4:]
	body = strings.TrimLeft(body, "\n")

	return frontmatter, body, nil
}
```

Sources: [vault/frontmatter.go:27-51](github.com/ha1t/obsidian-web-bridge)

### Frontmatter処理のフロー

```mermaid
graph TD
    subgraph "MarshalNote"
        A1["frontmatterマップ<br/>+ bodyテキスト"] --> A2{"frontmatterが<br/>空か"}
        A2 -->|No| A3["'---' 書き込み"]
        A3 --> A4["YAML変換・書き込み"]
        A4 --> A5["'---' 書き込み"]
        A5 --> A6["body追記"]
        A2 -->|Yes| A6
        A6 --> A7["Markdown文字列"]
    end

    subgraph "UnmarshalNote"
        B1["Markdown文字列"] --> B2{"'---\\n'で<br/>始まるか"}
        B2 -->|No| B3["Frontmatter=空<br/>body=全文"]
        B2 -->|Yes| B4["2番目の'---'を検索"]
        B4 --> B5{"見つかったか"}
        B5 -->|No| B3
        B5 -->|Yes| B6["YAML部分を抽出"]
        B6 --> B7["YAML解析"]
        B7 --> B8["body部分を抽出"]
        B8 --> B9["frontmatterマップ<br/>+ bodyテキスト"]
    end
```

### Frontmatter例

```yaml
---
title: テストノート
created: "2026-03-26 18:00"
tags:
  - daily-report
  - test
---

## 本文

テスト内容です。
```

Sources: [vault/frontmatter_test.go:32-43](github.com/ha1t/obsidian-web-bridge)

## CRUD操作の詳細

### Create: ノート新規作成

Createメソッドは新規ノートファイルを作成します。既存ファイルとの衝突を検出し、必要に応じてディレクトリを自動生成します。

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

Sources: [vault/vault.go:52-69](github.com/ha1t/obsidian-web-bridge)

**Createの処理ステップ**：
1. ValidatePathでパスの安全性を確認
2. fullPathでファイルシステム上の絶対パスを計算
3. os.Statでファイルの存在確認（存在時はerrAlreadyExists）
4. os.MkdirAllで必要なディレクトリ構造を作成（権限: 0755）
5. MarshalNoteでYAMLフロントマターとbodyを結合
6. os.WriteFileで.mdファイルを書き込み（権限: 0644）

### Read: ノート読み込み

Readメソッドはファイルからノートを読み込み、frontmatterとbodyに分割します。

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

Sources: [vault/vault.go:71-86](github.com/ha1t/obsidian-web-bridge)

**Readの処理ステップ**：
1. ValidatePathでパスの安全性を確認
2. os.ReadFileでファイル内容をバイト列として読み込み
3. ファイルが存在しない場合はerrNotFoundを返却
4. UnmarshalNoteでYAML frontmatterとbodyに分割
5. (frontmatter, body, error)を返却

### Update: ノート更新

Updateメソッドは既存ノートを上書きします。ファイルが存在しない場合はエラーになります。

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

Sources: [vault/vault.go:88-100](github.com/ha1t/obsidian-web-bridge)

**Updateの処理ステップ**：
1. ValidatePathでパスの安全性を確認
2. os.Statでファイルの存在確認（非存在時はerrNotFound）
3. MarshalNoteで新しいコンテンツを構築
4. os.WriteFileで既存ファイルを上書き

### Delete: ノート削除

Deleteメソッドはファイルを削除します。ファイルが存在しない場合はエラーになります。

```go
func (v *Vault) Delete(notePath string) error {
	if err := v.ValidatePath(notePath); err != nil {
		return err
	}

	fp := v.fullPath(notePath)
	if _, err := os.Stat(fp); os.IsNotExist(err) {
		return fmt.Errorf("%w: %s", errNotFound, notePath)
	}

	return os.Remove(fp)
}
```

Sources: [vault/vault.go:102-113](github.com/ha1t/obsidian-web-bridge)

**Deleteの処理ステップ**：
1. ValidatePathでパスの安全性を確認
2. os.Statでファイルの存在確認（非存在時はerrNotFound）
3. os.Removeでファイルを削除

### CRUD操作の統合フロー

```mermaid
sequenceDiagram
    participant Client
    participant Vault as Vault
    participant FS as ファイル<br/>システム

    Client->>Vault: Create(path, fm, body)
    Vault->>Vault: ValidatePath(path)
    Vault->>FS: Stat(path)
    FS-->>Vault: 存在チェック
    Vault->>FS: MkdirAll(dir)
    FS-->>Vault: ディレクトリ作成
    Vault->>Vault: MarshalNote(fm, body)
    Vault->>FS: WriteFile(content)
    FS-->>Vault: 完了

    Client->>Vault: Read(path)
    Vault->>Vault: ValidatePath(path)
    Vault->>FS: ReadFile(path)
    FS-->>Vault: ファイル内容
    Vault->>Vault: UnmarshalNote(content)
    Vault-->>Client: (fm, body)

    Client->>Vault: Update(path, fm, body)
    Vault->>Vault: ValidatePath(path)
    Vault->>FS: Stat(path)
    FS-->>Vault: 存在確認
    Vault->>Vault: MarshalNote(fm, body)
    Vault->>FS: WriteFile(content)
    FS-->>Vault: 完了

    Client->>Vault: Delete(path)
    Vault->>Vault: ValidatePath(path)
    Vault->>FS: Stat(path)
    FS-->>Vault: 存在確認
    Vault->>FS: Remove(path)
    FS-->>Vault: 削除完了
```

Sources: [vault/vault.go](github.com/ha1t/obsidian-web-bridge)

## ファイルシステムとの連携

### ディレクトリ構造

Vaultは設定ファイルで指定されたrootPathをベースにディレクトリツリーを管理します。

```
vault_root/
├── Notes/
│   ├── test.md
│   └── important.md
├── DailyReports/
│   └── 2026/
│       └── 03/
│           ├── 26-report.md
│           └── 27-report.md
└── Projects/
    ├── ProjectA.md
    └── ProjectB.md
```

Sources: [config/config.go:11](github.com/ha1t/obsidian-web-bridge)

### ファイルパーミッション

Vaultはファイル・ディレクトリの作成時に標準的なUNIXパーミッションを設定します。

| リソース | パーミッション | 説明 |
|---------|--------------|------|
| ディレクトリ | 0755 | 所有者: rwx, グループ: r-x, その他: r-x |
| ノートファイル | 0644 | 所有者: rw-, グループ: r--, その他: r-- |

Sources: [vault/vault.go:63, 68](github.com/ha1t/obsidian-web-bridge)

### ファイルエンコーディング

すべてのMarkdownファイルはUTF-8でエンコードされます。

## エラー処理とハンドリング

Vaultパッケージは2つのカスタムエラー型を定義しており、これらはHTTPステータスコードにマッピングされます。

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

Sources: [vault/vault.go:11-22](github.com/ha1t/obsidian-web-bridge)

### エラー型と対応するHTTPステータス

| エラー型 | HTTPステータス | 発生シーン | 説明 |
|---------|---------------|---------|------|
| errAlreadyExists | 409 Conflict | Create時にファイル既存 | 同じパスのノートが既に存在 |
| errNotFound | 404 Not Found | Read/Update/Delete時に非存在 | 指定パスのノートが存在しない |
| パス検証エラー | 400 Bad Request | ValidatePath失敗 | パストラバーサル、拡張子不正など |
| その他I/Oエラー | 400 Bad Request | ファイルシステムエラー | パーミッション不足、ディスク容量不足など |

Sources: [server/handler.go:54-61, 78-81, 101-105, 124-127](github.com/ha1t/obsidian-web-bridge)

## 他パッケージとの相互作用

### HTTPサーバーとの連携

serverパッケージはVaultのCRUD操作をHTTP APIとして公開します。

```go
type Server struct {
	vault  *vault.Vault
	apiKey string
}

func NewServer(v *vault.Vault, apiKey string) *Server {
	return &Server{vault: v, apiKey: apiKey}
}
```

Sources: [server/server.go:10-17](github.com/ha1t/obsidian-web-bridge)

HTTPハンドラはVaultメソッドを呼び出し、エラー型を検査してHTTPステータスコードを決定します。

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

Sources: [server/handler.go:44-66](github.com/ha1t/obsidian-web-bridge)

### CLIクライアントとの連携

CLIコマンドはclientパッケージ経由でHTTP APIを通じてVaultにアクセスします。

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

Sources: [client/client.go:74-81](github.com/ha1t/obsidian-web-bridge)

### 設定パッケージとの連携

configパッケージはYAML設定ファイルからVaultPathを読み込み、これがVaultの初期化に使用されます。

```go
type Config struct {
	VaultPath string `yaml:"vault_path"`
	Port      int    `yaml:"port"`
	APIKey    string `yaml:"api_key"`
	Bind      string `yaml:"bind"`
	Server    string `yaml:"server"`
}
```

Sources: [config/config.go:10-16](github.com/ha1t/obsidian-web-bridge)

### システム統合図

```mermaid
graph TB
    Config["Config<br/>config.yaml"] -->|VaultPath| VaultInit["Vault.New<br/>初期化"]
    VaultInit --> Vault["Vault<br/>抽象化層"]

    Vault -->|Create/Read/Update/Delete| Server["HTTPサーバー<br/>server/handler.go"]
    Server -->|"HTTP /api/v1/notes"| HTTP["HTTP API<br/>JSON"]

    HTTP -->|POST/GET/PUT/DELETE| Client["HTTPクライアント<br/>client/client.go"]
    Client -->|呼び出し| CLI["CLIコマンド<br/>cmd/"]

    User["ユーザー<br/>コマンドライン"] -->|CLI実行| CLI
```

## テストカバレッジ

Vaultパッケージは包括的なユニットテストを備えており、全操作とエラーケースをカバーしています。

```go
func TestValidatePath(t *testing.T) {
	// パス検証の7つのテストケース
	// 正常なパス、ネストされたパス、パストラバーサル攻撃、
	// 絶対パス、拡張子不正、空パス
}

func TestCreate(t *testing.T) {
	// ファイル作成の成功ケース
}

func TestCreateConflict(t *testing.T) {
	// ファイル衝突検出（errAlreadyExists）
}

func TestRead(t *testing.T) {
	// frontmatter + body の正確な分割
}

func TestReadNotFound(t *testing.T) {
	// 非存在ファイルの検出（errNotFound）
}

func TestUpdate(t *testing.T) {
	// ファイル上書き
}

func TestUpdateNotFound(t *testing.T) {
	// 非存在ファイルの更新試行
}

func TestDelete(t *testing.T) {
	// ファイル削除
}

func TestDeleteNotFound(t *testing.T) {
	// 非存在ファイルの削除試行
}
```

Sources: [vault/vault_test.go](github.com/ha1t/obsidian-web-bridge)

同様に、frontmatter処理もテストされています。

```go
func TestMarshalFrontmatter(t *testing.T) {
	// frontmatterとbodyの正確なMarkdown化
}

func TestUnmarshalFrontmatter(t *testing.T) {
	// Markdownの正確な分割と解析
}

func TestUnmarshalNoFrontmatter(t *testing.T) {
	// frontmatterなしの本文のみのケース
}
```

Sources: [vault/frontmatter_test.go](github.com/ha1t/obsidian-web-bridge)

## セキュリティ設計

Vaultパッケージのセキュリティ対策は以下の原則に基づいています。

### 入力検証

すべてのノートパスはValidatePath関数で厳密に検証されます。これはパストラバーサル攻撃（`../`の使用）、絶対パスの注入、.md以外のファイル型へのアクセスを防止します。

### ファイル型の制限

`.md`拡張子のみがサポートされ、実行可能ファイルやバイナリファイルへのアクセスが不可能です。

### 相対パスの強制

すべてのパスは相対パスのみ受け付け、絶対パスを厳密に拒否します。

### パーミッション設定

ファイルは0644（所有者のみ書き込み可能）、ディレクトリは0755で作成され、過剰な権限付与を防ぎます。

## 実装上の特徴

### strings.Builderの使用

MarshalNoteではstrings.Builderを使用して効率的な文字列構築を行い、複数の小さな文字列連結による性能低下を回避しています。

### filepath.Join の活用

filepath.Joinを使用してOSに依存せずパス操作を行い、Windowsと UNIX系OSの両対応を実現しています。

### エラーのラップ

エラーメッセージにはコンテキスト情報（パス名など）を含め、デバッグと監視を容易にしています。

### 検索アルゴリズム（Frontmatter解析）

UnmarshalNoteではstrings.Indexを使用して効率的にfrontmatterの終端を検索し、複雑な正規表現を使わない実装になっています。

## Related Pages

- [システム概要](System-Overview) — プロジェクト全体の構成と特徴
- [アーキテクチャ設計](Architecture-Design) — システム各パッケージの責務と相互作用
- [HTTPサーバー実装](HTTP-Server-Implementation) — VaultをHTTP APIで公開する仕組み
- [HTTPクライアント実装](HTTP-Client-Implementation) — HTTP API経由でVaultにアクセスする仕組み
- [Frontmatter処理](Frontmatter-Processing) — YAML Frontmatterの詳細仕様
- [認証とセキュリティ](Authentication-and-Security) — パストラバーサル対策など
- [エラーハンドリング](Error-Handling) — エラー型とHTTPステータスマッピング
- [CLIコマンドリファレンス](CLI-Command-Reference) — create, read, update, deleteコマンド
- [設定とデプロイメント](Configuration-and-Deployment) — vault_pathの設定方法
