# テスト戦略

obsidian-web-bridge は、ユニットテストと統合テストで構成されるテストスイートを備えています。本ページでは、プロジェクトのテスト構成、実行方法、各パッケージのテストカバレッジと狙いについて説明します。

## テスト構成の概要

obsidian-web-bridge は、Go 標準の `testing` パッケージを使用してテストを実装しています。テストは以下のカテゴリーに分類されます：

- **ユニットテスト**: 各パッケージの個別機能をテスト
- **統合テスト**: システム全体のエンドツーエンドの動作をテスト

```mermaid
graph TD
    A["テストスイート"] --> B["ユニットテスト"]
    A --> C["統合テスト"]
    B --> B1["vault パッケージ"]
    B --> B2["config パッケージ"]
    B --> B3["server パッケージ"]
    B --> B4["client パッケージ"]
    C --> C1["CRUD フロー"]
    C --> C2["セキュリティ検証"]
    C --> C3["認証検証"]
    B1 --> B1a["フロントマター処理"]
    B1 --> B1b["CRUD 操作"]
    B1 --> B1c["パス検証"]
```

## ユニットテスト

### vault パッケージのテスト

vault パッケージは、Obsidian Vault のファイルシステムへのアクセスと、ノート（Markdown ファイル）の CRUD 操作を担当します。

#### フロントマター処理テスト

YAMLフロントマターのシリアライゼーションとデシリアライゼーションをテストします。

**テスト対象**: `vault/frontmatter_test.go` — MarshalNote/UnmarshalNote 関数

テストケース:
- `TestMarshalFrontmatter`: フロントマターとボディをMarkdownに統合
- `TestUnmarshalFrontmatter`: Markdownからフロントマターとボディを分離
- `TestUnmarshalNoFrontmatter`: フロントマターなしのMarkdownを処理

**実装の詳細**: MarshalNote 関数は map をYAMLにシリアライズして `---` で囲みます。UnmarshalNote 関数は逆の処理を行い、`---` の区切り文字でフロントマターとボディを分離します。Sources: [vault/frontmatter.go:10-51](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/frontmatter.go)

#### CRUD 操作テスト

Vault のノート操作をテストします。

**テスト対象**: `vault/vault_test.go`

テストケース:
- `TestCreate`: ノート作成成功パス
- `TestCreateConflict`: 既存ファイルへの作成時エラー（errAlreadyExists）
- `TestRead`: ノート読み取り成功パス
- `TestReadNotFound`: 存在しないノート読み取り時エラー（errNotFound）
- `TestUpdate`: ノート更新成功パス
- `TestUpdateNotFound`: 存在しないノート更新時エラー
- `TestDelete`: ノート削除成功パス
- `TestDeleteNotFound`: 存在しないノート削除時エラー

**実装の詳細**: Vault 構造体はルートパスを保持し、すべてのファイルアクセスを relative パスで行います。CRUD 操作前にパス検証を実施します。Sources: [vault/vault.go:52-100](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go)

#### パス検証テスト

セキュリティ上重要なパス検証をテストします。

**テスト対象**: `vault/vault_test.go:TestValidatePath`

テストケース:
- `valid path`: 単階層のパス（例：Notes/test.md）が有効
- `valid nested`: ネストされたパス（例：DailyReports/2026/03/report.md）が有効
- `traversal attack`: `../etc/passwd` のようなパストラバーサル攻撃を検出
- `traversal in middle`: `Notes/../../../etc/passwd` のような隠蔽されたトラバーサルを検出
- `absolute path`: 絶対パス（/etc/passwd）を拒否
- `no md extension`: .md 拡張子以外（test.txt）を拒否
- `empty path`: 空のパスを拒否

パス検証は以下をチェックしています：
- 空文字列でないこと
- 絶対パスでないこと（filepath.IsAbs）
- `..` が含まれていないこと
- `.md` 拡張子で終わること

Sources: [vault/vault.go:32-46](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault.go)

### config パッケージのテスト

設定管理をテストします。

**テスト対象**: `config/config_test.go`

テストケース:
- `TestLoadConfig`: YAML ファイルから全パラメータを正しく読み込む
- `TestLoadConfigDefaults`: デフォルト値が正しく適用される

検証項目:
- `vault_path`: Vault ディレクトリのパス
- `port`: APIサーバーのポート（デフォルト：18484）
- `api_key`: Bearer トークン認証用のAPIキー
- `bind`: バインドアドレス（デフォルト：0.0.0.0）

### server パッケージのテスト

REST API サーバーの動作をテストします。

**テスト対象**: `server/server_test.go`

#### 認証ミドルウェアテスト

API 認証の実装をテストします。

テストケース:
- `TestAuthMiddleware_ValidKey`: 正しい Bearer トークンで認証成功
- `TestAuthMiddleware_InvalidKey`: 不正なトークンで 401 Unauthorized を返す
- `TestAuthMiddleware_NoHeader`: Authorization ヘッダーなしで 401 を返す

認証は Bearer スキーム（`Authorization: Bearer <api-key>`）で実装されています。

#### エンドポイントテスト

各 HTTP メソッドの処理をテストします。

テストケース:
- `TestCreateNote`: POST /api/v1/notes で 201 Created を返す
- `TestCreateNoteConflict`: 同じパスへの作成で 409 Conflict を返す
- `TestReadNote`: GET /api/v1/notes?path=... でノートを返す
- `TestReadNoteNotFound`: 存在しないノート読み取りで 404 Not Found を返す
- `TestUpdateNote`: PUT /api/v1/notes でノートを更新
- `TestDeleteNote`: DELETE /api/v1/notes でノートを削除

### client パッケージのテスト

HTTP クライアントの通信をテストします。

**テスト対象**: `client/client_test.go`

テストケース:
- `TestClientCreate`: POST リクエストで 201 を期待
- `TestClientCreateConflict`: 409 レスポンスをエラーに変換
- `TestClientRead`: GET リクエストで응답をパース
- `TestClientUpdate`: PUT リクエストを送信
- `TestClientDelete`: DELETE リクエストを送信

すべてのテストはモックサーバー（httptest.NewServer）を使用し、実際のサーバーに接続せずに通信フローを検証します。

Sources: [client/client.go:33-39](https://github.com/ha1t/obsidian-web-bridge/blob/main/client/client.go)

## 統合テスト

統合テストはエンドツーエンドのシナリオをテストし、ユニットテストでは検出されない問題を検出します。

**テスト対象**: `integration_test.go`

### CRUD フロー統合テスト

ノート操作の完全なライフサイクルをテストします。

**テストケース**: `TestIntegration_CRUDFlow`

フロー:
1. **Create**: ノート作成で 201 Created を返す
2. **Create同じパス**: 既存ファイルへの作成で 409 Conflict を返す
3. **Read**: 作成したノートを読み取り
4. **Update**: ノートのフロントマターとボディを更新
5. **Read確認**: 更新内容を検証
6. **Delete**: ノートを削除
7. **Read確認**: 削除後に 404 Not Found を返す

このテストでは一つのテンポラリディレクトリ内で Vault とサーバーを構築し、実際のファイルシステムに対する操作を検証します。

Sources: [integration_test.go:30-133](https://github.com/ha1t/obsidian-web-bridge/blob/main/integration_test.go)

### セキュリティテスト

#### パストラバーサル対策

**テストケース**: `TestIntegration_PathTraversal`

パストラバーサル攻撃（`../../../etc/passwd`）を送信すると 400 Bad Request が返されることを検証します。この検証により、server の validator が実装されていることを確認できます。

Sources: [integration_test.go:135-155](https://github.com/ha1t/obsidian-web-bridge/blob/main/integration_test.go)

#### 認証要件

**テストケース**: `TestIntegration_AuthRequired`

Authorization ヘッダーなしの リクエストで 401 Unauthorized が返されることを検証します。

Sources: [integration_test.go:157-170](https://github.com/ha1t/obsidian-web-bridge/blob/main/integration_test.go)

## テスト実行方法

### すべてのテストを実行

```bash
go test -v ./...
```

### カバレッジ付きでテストを実行

```bash
go test -v -cover ./...
```

### 特定パッケージのテストのみ実行

```bash
go test -v ./vault
go test -v ./config
go test -v ./server
go test -v ./client
```

### カバレッジレポートをファイルに出力

```bash
go test -coverprofile=coverage.out ./...
go tool cover -html=coverage.out
```

## テストカバレッジと各パッケージの狙い

```mermaid
graph LR
    A["vault<br/>88.1%"] --> A1["CRUD 操作の完全カバー<br/>パス検証の徹底"]
    B["client<br/>83.3%"] --> B1["HTTP 通信フローの検証<br/>エラーハンドリング"]
    C["config<br/>63.6%"] --> C1["YAML 解析<br/>デフォルト値"]
    D["server<br/>57.0%"] --> D1["エンドポイント検証<br/>認証ミドルウェア"]
    E["cmd<br/>0.0%"] --> E1["CLI コマンド実装のテスト不在"]
```

### パッケージごとのテストカバレッジと狙い

| パッケージ | カバレッジ | 主要なテスト目的 | 備考 |
|-----------|-----------|-----------------|------|
| **vault** | 88.1% | ファイルシステム操作、CRUD、パス検証 | 最も重要なパッケージ、セキュリティ検証含む |
| **client** | 83.3% | HTTP クライアント通信、エラーハンドリング | モックサーバーを使用した検証 |
| **config** | 63.6% | YAML 設定読み込み、デフォルト値 | 設定ファイル形式の検証 |
| **server** | 57.0% | HTTP ハンドラー、認証、ステータスコード | API エンドポイント動作の検証 |
| **cmd** | 0.0% | CLI コマンド処理 | 統合テストで部分的にカバーされる可能性 |

### テストカバレッジの分析

**高カバレッジ (vault, client)**:
vault パッケージは 88.1% のカバレッジを達成しており、以下を検証しています：
- ファイル作成・読み取り・更新・削除の全操作
- パストラバーサル攻撃を含む 7 種類のパス検証ケース
- ファイル不在時のエラーハンドリング

client パッケージは 83.3% で、5 つの CRUD 操作すべてと conflict 検出をテストしています。

**中程度のカバレッジ (config, server)**:
- config: YAML ファイル読み込みとデフォルト値の設定をテスト
- server: 認証ミドルウェア 3 ケース、CRUD エンドポイント 8 ケースをテスト

**非カバレッジ (cmd)**:
cmd パッケージのテストはありませんが、統合テストと個別パッケージのテストにより、全体的なシステム動作は検証されています。

## セキュリティテストの構成

obsidian-web-bridge は以下のセキュリティテストを実装しています：

```mermaid
sequenceDiagram
    participant Test
    participant Server
    participant Vault
    Test ->> Server: パストラバーサル攻撃<br/>../../../etc/passwd
    Server ->> Vault: ValidatePath
    Vault -->> Server: エラー返却
    Server -->> Test: 400 Bad Request
```

### テスト項目

1. **パストラバーサル対策**: `..` や `/` を含むパスの検証
2. **絶対パス拒否**: `/etc/passwd` のような絶対パスを拒否
3. **拡張子制限**: `.md` 以外のファイルを作成禁止
4. **認証必須化**: Authorization ヘッダーがないリクエストを 401 で拒否
5. **ファイル存在確認**: Create 時に既存ファイルで 409 Conflict

## テスト設計の原則

### Helper 関数の活用

各パッケージのテストは `setup*` helper 関数を使用して、重複するセットアップを削減しています。

- `setupTestVault(t *testing.T)`: テンポラリディレクトリと Vault インスタンスを作成
- `setupTestServer(t *testing.T)`: テスト用 Vault とサーバーを初期化

Sources: [vault/vault_test.go:9-14](https://github.com/ha1t/obsidian-web-bridge/blob/main/vault/vault_test.go), [server/server_test.go:13-18](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/server_test.go)

### テンポラリファイルの使用

vault と config のテストは `t.TempDir()` を使用してテンポラリディレクトリを作成し、テスト終了時に自動削除されるようにしています。これにより、テスト間の分離を確保し、副作用を防ぎます。

### モックサーバーの使用

client パッケージのテストは `httptest.NewServer()` を使用してモックサーバーを作成し、実際のサーバーに接続することなく HTTP クライアントの動作をテストしています。

## まとめ

obsidian-web-bridge のテスト戦略は、以下を重視しています：

1. **セキュリティ**: パストラバーサル、認証、ファイル検証の徹底
2. **エンドツーエンドテスト**: CRUD フロー全体の統合テスト
3. **高いカバレッジ**: vault, client で 80% 以上のカバレッジ
4. **エラーハンドリング**: 既存ファイル衝突、ファイル不在など例外系を網羅
5. **テスト独立性**: テンポラリディレクトリとモックサーバーによる分離

テストはシステムの信頼性とセキュリティを維持するための基盤となっています。

## Related Pages

- [システム概要](System-Overview) — プロジェクト全体の概要とユースケース
- [アーキテクチャ設計](Architecture-Design) — システムの構成とコンポーネント間の相互作用
- [Vault抽象化層](Vault-Abstraction-Layer) — Vault パッケージの実装と CRUD 操作の詳細
- [認証とセキュリティ](Authentication-and-Security) — API 認証とセキュリティ対策
- [エラーハンドリング](Error-Handling) — エラー型とステータスコード
