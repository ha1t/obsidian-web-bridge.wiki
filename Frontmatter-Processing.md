# Frontmatter処理

YAMLフロントマター（YAML frontmatter）は、Markdownファイルの先頭に記述されるメタデータです。obsidian-web-bridgeでは、Markdownファイルの本文から独立した形でフロントマターを管理し、構造化されたメタデータの解析と生成を行う専用の処理層を備えています。このページでは、フロントマターの解析・生成メカニズム、MarshalNote/UnmarshalNote関数の動作、およびMarkdownファイル形式の仕様について詳細に説明します。

## 概要

obsidian-web-bridgeのフロントマター処理は、REST APIとCLIの両方で統一されたMarkdown形式を使用するための基盤です。YAML形式のメタデータ（title、created、tagsなど）と本文を分離して管理することで、APIやスクリプトでメタデータの自動操作を可能にします。

### 関連ページ
- [システム概要](System-Overview) — 全体的なプロジェクト構成
- [アーキテクチャ設計](Architecture-Design) — vaultパッケージの役割
- [Vault抽象化層](Vault-Abstraction-Layer) — ファイルシステムとのインタフェース
- [HTTPサーバー実装](HTTP-Server-Implementation) — APIサーバーでのフロントマター処理

## Markdownファイル形式仕様

### フロントマター付きファイルの構造

obsidian-web-bridgeが扱うMarkdownファイルは、以下の形式です：

```
---
key1: value1
key2: value2
tags:
  - tag1
  - tag2
---

# 本文の内容

本文のMarkdownテキスト。
```

### 形式の詳細

1. **フロントマターデリミタ**: `---\n`（3つのハイフンと改行）
2. **YAMLメタデータ**: フロントマター内のキーと値のペア
3. **終了デリミタ**: `\n---\n`（改行、3つのハイフン、改行）
4. **本文**: デリミタ以降のMarkdownコンテンツ

フロントマターが存在しない場合、ファイルは通常のMarkdownファイルとして扱われます。

Sources: [vault/frontmatter.go:30-31](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/frontmatter.go#L30)

### サポートされるYAMLデータ型

フロントマターはYAML v3ライブラリによって解析されるため、以下のデータ型をサポートします：

- 文字列: `title: "テストノート"`
- 日付/時刻文字列: `created: "2026-03-26 18:00"`
- 配列: `tags: [tag1, tag2]` または複数行形式
- マップ: `metadata: {key: value}`
- ブール値: `published: true`

Sources: [vault/frontmatter_test.go:8-12](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/frontmatter_test.go#L8-L12)

## MarshalNote関数

### 概要

`MarshalNote`関数は、フロントマター（map型）と本文（文字列）から完全なMarkdownコンテンツを生成します。REST APIのCreate/Update操作やCLI操作で、構造化されたデータをファイルに書き込む際に使用されます。

### 関数シグネチャ

```go
func MarshalNote(frontmatter map[string]interface{}, body string) string
```

- **入力**:
  - `frontmatter`: キーと値のペアを持つmap。空のmapの場合、フロントマターはスキップされる
  - `body`: Markdownの本文テキスト

- **出力**:
  - フロントマターと本文を含む完全なMarkdownファイルの内容

### 処理フロー

```mermaid
flowchart TD
    A["frontmatter, body入力"] -->|frontmatterが空か確認| B{frontmatterに<br/>データあるか?}
    B -->|あり| C["'---' を書き込み"]
    C --> D["yaml.Marshal<br/>でYAML化"]
    D --> E["YAMLをバッファに追加"]
    E --> F["'---' を書き込み<br/>改行を追加"]
    B -->|なし| G["bodyを直接<br/>バッファに追加"]
    F --> H["bodyを追加"]
    G --> I["結果を返す"]
    H --> I
```

### 実装の詳細

Sources: [vault/frontmatter.go:10-24](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/frontmatter.go#L10-L24)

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

### 処理の詳細

1. **バッファ初期化**: `strings.Builder`を使用して効率的に文字列を構築
2. **フロントマターチェック**: mapが空でない場合のみ処理
3. **デリミタ追加**: 開始デリミタ「---\n」を追加
4. **YAML変換**: `gopkg.in/yaml.v3`ライブラリの`Marshal`関数でYAML形式に変換
5. **エラーハンドリング**: YAML変換エラーは無視（エラー時も続行）
6. **終了デリミタ**: 「---\n\n」を追加（2番目の改行は本文との間隔を確保）
7. **本文追加**: bodyをバッファに追加して結果を返す

### 使用例

以下は、Create操作でMarshalNoteが呼ばれる例です：

Sources: [vault/vault.go:52-68](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go#L52-L68)

```go
func (v *Vault) Create(notePath string, frontmatter map[string]interface{}, body string) error {
	// ...パス検証と重複チェック...

	content := MarshalNote(frontmatter, body)
	return os.WriteFile(fp, []byte(content), 0644)
}
```

## UnmarshalNote関数

### 概要

`UnmarshalNote`関数は、Markdownファイルのコンテンツをパースしてフロントマターと本文に分離します。ファイルの読み込み操作で、ディスク上のMarkdownをメモリ上の構造化データに変換するために使用されます。

### 関数シグネチャ

```go
func UnmarshalNote(content string) (map[string]interface{}, string, error)
```

- **入力**:
  - `content`: Markdownファイルの全コンテンツ

- **出力**:
  - `map[string]interface{}`: 解析されたフロントマター（フロントマターなしの場合は空map）
  - `string`: 本文テキスト
  - `error`: YAMLパース失敗時のエラー

### 処理フロー

```mermaid
flowchart TD
    A["Markdownコンテンツ入力"] -->|開始が'---\n'か確認| B{フロントマター<br/>があるか?}
    B -->|いいえ| C["空のmapと全コンテンツを返す"]
    B -->|はい| D["'---\n'をスキップ"]
    D --> E["2番目の'---'位置を検索"]
    E --> F{2番目の'---'<br/>が見つかった?}
    F -->|いいえ| G["空のmapと全コンテンツを返す"]
    F -->|はい| H["YAML部分を抽出"]
    H --> I["yaml.Unmarshal<br/>でパース"]
    I --> J{パース<br/>成功?}
    J -->|失敗| K["エラーを返す"]
    J -->|成功| L["bodyを抽出"]
    L --> M["先頭の改行を除去"]
    M --> N["frontmatter,body,nilを返す"]
    C --> O["結果"]
    G --> O
    K --> O
    N --> O
```

### 実装の詳細

Sources: [vault/frontmatter.go:27-51](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/frontmatter.go#L27-L51)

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
	body := rest[endIdx+4:] // "\n---" の後
	body = strings.TrimLeft(body, "\n")

	return frontmatter, body, nil
}
```

### 処理ステップの詳細

1. **初期化**: 空のmapを初期化
2. **フロントマター有無判定**: コンテンツが「---\n」で始まるかチェック
   - 始まらない場合は、フロントマターなしと判定して空mapと全コンテンツを返す
3. **開始デリミタのスキップ**: 最初の「---\n」（4文字）をスキップ
4. **終了デリミタの検索**: 「\n---」の位置を検索
   - 見つからない場合は、フロントマターが未閉じと判定して全コンテンツを返す
5. **YAML抽出**: 開始デリミタから終了デリミタまでの部分がYAML
6. **パース**: `yaml.Unmarshal`でYAML文字列をmapに変換
   - エラーが発生した場合は即座にエラーを返す
7. **本文抽出**: 終了デリミタ「\n---」（4文字）以降をbodyとする
8. **前後の改行処理**: `strings.TrimLeft`で先頭の改行を除去

### インデックス計算の重要性

関数内の位置計算に注意が必要です：

| ステップ | 説明 |
|---------|------|
| `rest := content[4:]` | 最初の「---\n」の4文字をスキップ |
| `endIdx := strings.Index(rest, "\n---")` | restの中で「\n---」の開始位置を検索 |
| `yamlStr := rest[:endIdx]` | 開始からendIdxまでがYAML |
| `body := rest[endIdx+4:]` | endIdx+4文字目から先がbody |

例えば、以下のコンテンツをパースする場合：

```
---
title: Test
---
Body
```

計算結果：
- `content = "---\ntitle: Test\n---\nBody"`
- `rest = "title: Test\n---\nBody"` （インデックス4から）
- `endIdx = 12` （"title: Test"は12文字）
- `yamlStr = "title: Test"`
- `body = "Body"` （位置16から）

### 使用例

Sources: [vault/vault.go:71-86](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go#L71-L86)

```go
func (v *Vault) Read(notePath string) (map[string]interface{}, string, error) {
	// ...パス検証...

	data, err := os.ReadFile(fp)
	if err != nil {
		// エラーハンドリング...
	}

	return UnmarshalNote(string(data))
}
```

## データフロー

### Create操作

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Handler
    participant Vault
    participant MarshalNote
    participant FileSystem

    Client->>Server: POST /api/v1/notes<br/>path, frontmatter, body
    Server->>Handler: handleCreate(NoteRequest)
    Handler->>Vault: Create(path, frontmatter, body)
    Vault->>MarshalNote: MarshalNote(frontmatter, body)
    MarshalNote->>MarshalNote: YAMLに変換
    MarshalNote->>Vault: Markdownコンテンツ
    Vault->>FileSystem: WriteFile
    FileSystem->>Vault: 成功/失敗
    Vault->>Handler: 結果
    Handler->>Server: NoteResponse
    Server->>Client: 201 Created
```

### Read操作

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Handler
    participant Vault
    participant FileSystem
    participant UnmarshalNote

    Client->>Server: GET /api/v1/notes?path=...
    Server->>Handler: handleRead(path)
    Handler->>Vault: Read(path)
    Vault->>FileSystem: ReadFile
    FileSystem->>Vault: Markdownコンテンツ
    Vault->>UnmarshalNote: UnmarshalNote(content)
    UnmarshalNote->>UnmarshalNote: YAMLをパース
    UnmarshalNote->>Vault: frontmatter, body
    Vault->>Handler: 返却
    Handler->>Server: NoteResponse
    Server->>Client: 200 OK
```

### Update操作

```mermaid
sequenceDiagram
    participant Client
    participant Server
    participant Handler
    participant Vault
    participant MarshalNote
    participant FileSystem

    Client->>Server: PUT /api/v1/notes<br/>path, frontmatter, body
    Server->>Handler: handleUpdate(NoteRequest)
    Handler->>Vault: Update(path, frontmatter, body)
    Vault->>FileSystem: 存在確認
    FileSystem->>Vault: OK
    Vault->>MarshalNote: MarshalNote(frontmatter, body)
    MarshalNote->>Vault: Markdownコンテンツ
    Vault->>FileSystem: WriteFile
    FileSystem->>Vault: 成功
    Vault->>Handler: 結果
    Handler->>Server: NoteResponse
    Server->>Client: 200 OK
```

## API層での使用

### NoteRequest/NoteResponseの構造

Sources: [server/handler.go:10-24](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L10-L24)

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

APIレイヤーでは、フロントマターと本文をJSON形式で分離して扱います。ディスク上ではMarshalNoteによって単一のMarkdownファイルになり、メモリ上ではJSON形式で分けられています。

### Create操作での処理

Sources: [server/handler.go:44-66](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L44-L66)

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

### Read操作での処理

Sources: [server/handler.go:68-89](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/handler.go#L68-L89)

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

## 実装上の重要なポイント

### エラーハンドリング

UnmarshalNote関数では以下のケースでエラーを返します：

1. **YAML解析エラー**: フロントマターのYAML構文が不正な場合、`yaml.Unmarshal`がエラーを返す
   - この場合、関数は`(nil, "", error)`を返す

2. **フロントマターなし**: ファイルが「---\n」で始まらない場合、エラーなしで空mapを返す

3. **フロントマターが未閉じ**: 2番目の「---」が見つからない場合、全コンテンツをbodyとして返す

### YAMLライブラリの動作

Sources: [vault/frontmatter.go:6](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/frontmatter.go#L6)

```go
import (
	"gopkg.in/yaml.v3"
)
```

- **Marshal**: Goの値をYAML形式の`[]byte`に変換
- **Unmarshal**: YAML形式の`[]byte`をGoの値に変換
- 複雑なデータ構造にも対応（ネストされたmapや配列など）

### パフォーマンス考慮事項

1. **文字列ビルダー**: MarshalNoteで`strings.Builder`を使用することで、効率的に文字列を構築
2. **インデックス探索**: UnmarshalNoteで`strings.Index`を使用して線形探索でデリミタを検出
3. **メモリ使用**: ファイル全体をメモリにロードするため、超大型ファイルでは注意が必要

## テストケース

Sources: [vault/frontmatter_test.go:7-62](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/frontmatter_test.go#L7-L62)

フロントマター処理のテストケースは以下を網羅します：

1. **MarshalFrontmatter**: 複数のデータ型を含むfrontmatterが正しくMarkdown形式に変換される
2. **UnmarshalFrontmatter**: YAMLフロントマター付きのMarkdownが正しく分離される
3. **UnmarshalNoFrontmatter**: フロントマターなしのMarkdownが本文のままで返される

## 仕様のまとめ

| 項目 | 仕様 |
|------|------|
| デリミタ | `---\n`と`\n---\n` |
| YAMLライブラリ | gopkg.in/yaml.v3 |
| datatype | map[string]interface{} |
| エラーハンドリング | UnmarshalでYAML解析失敗時のみエラー |
| フロントマター必須 | いいえ（オプション） |
| エンコーディング | UTF-8 |
| 改行処理 | 本文の先頭改行は除去 |

## Related Pages

- [システム概要](System-Overview)
- [アーキテクチャ設計](Architecture-Design)
- [Vault抽象化層](Vault-Abstraction-Layer)
- [HTTPサーバー実装](HTTP-Server-Implementation)
- [HTTPクライアント実装](HTTP-Client-Implementation)
