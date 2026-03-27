# CLIコマンドリファレンス

obsidian-web-bridgeのCLIコマンドには、APIサーバー起動用の`server`コマンドと、リモートサーバーとの通信に使用する`create`、`read`、`update`、`delete`コマンドが含まれます。すべてのコマンドはCobra フレームワークで実装されており、統一されたインターフェースと柔軟な設定機能を提供します。本ページでは、各コマンドの構文、フラグ、環境変数、実行例を詳細に説明します。

[システム概要](System-Overview)および[設定とデプロイメント](Configuration-and-Deployment)も参照してください。

## グローバルフラグ

すべてのコマンドで使用可能なグローバルフラグは、ルートコマンドで定義されます。

| フラグ | 環境変数 | 説明 |
|-------|--------|------|
| `--config <path>` | なし | 設定ファイルパス（デフォルト: `config.yaml`） |
| `--server <url>` | `OWB_SERVER` | APIサーバーのアドレス（例: `http://localhost:18484`） |
| `--api-key <key>` | `OWB_API_KEY` | API認証キー |

フラグの優先順位は以下の通りです（Sources: [cmd/root.go:62-89]()):
1. コマンドラインフラグ `--server`、`--api-key`
2. 環境変数 `OWB_SERVER`、`OWB_API_KEY`
3. 設定ファイル内の設定値
4. デフォルト値（サーバーアドレスは`http://localhost:18484`）

### 設定ファイル

クライアントコマンド用の設定ファイルはYAML形式で、以下の構造を持ちます（Sources: [config/config.go:10-16]()):

```yaml
server: "http://localhost:18484"  # APIサーバーのアドレス
api_key: "your-secret-key"        # API認証キー
port: 18484                       # （サーバー起動時のみ使用）
```

## server コマンド

APIサーバーを起動します。Obsidian vaultへのアクセスポイントとなります。

### 構文

```bash
obsidian-web-bridge server [options]
```

### フラグ

| フラグ | 型 | デフォルト | 説明 |
|-------|----|---------|----|
| `--config <path>` | string | なし | 設定ファイルパス |
| `--vault <path>` | string | なし | Obsidian vaultのパス（必須） |
| `--port <num>` | int | 18484 | リッスンポート番号 |
| `--server-api-key <key>` | string | なし | API認証キー（必須） |
| `--bind <addr>` | string | 0.0.0.0 | バインドアドレス |

Sources: [cmd/server.go:13-87]()

### 設定ファイル

設定ファイルを使用する場合、YAML形式で以下を指定できます（Sources: [config/config.go:10-16]()):

| フィールド | 型 | 必須 | デフォルト | 説明 |
|-----------|----|----|---------|------|
| `vault_path` | string | ○ | なし | Obsidian vaultのパス |
| `api_key` | string | ○ | なし | API認証キー |
| `port` | int | ✗ | 18484 | ポート番号 |
| `bind` | string | ✗ | 0.0.0.0 | バインドアドレス |
| `server` | string | ✗ | なし | クライアント用サーバーアドレス |

### 実行例

**設定ファイルを使用する場合:**

```bash
cp config.yaml.example config.yaml
vim config.yaml
./obsidian-web-bridge server --config config.yaml
```

**フラグで直接指定する場合:**

```bash
./obsidian-web-bridge server \
  --vault /path/to/ObsidianVault \
  --server-api-key "your-secret-key" \
  --port 18484 \
  --bind 127.0.0.1
```

**環境変数を使用する場合:**

```bash
export OWB_VAULT_PATH=/path/to/ObsidianVault
export OWB_API_KEY=your-secret-key
./obsidian-web-bridge server
```

### 起動フロー

1. 設定ファイルの読み込み（`--config`が指定されている場合）
2. コマンドラインフラグで設定値を上書き
3. 必須項目（`vault_path`、`api_key`）の検証
4. デフォルト値の適用（`port: 18484`、`bind: 0.0.0.0`）
5. vault パスの存在確認
6. 指定されたバインドアドレスとポートでリッスン開始

Sources: [cmd/server.go:24-77]()

## create コマンド

新しいノート（Markdownファイル）を作成します。

### 構文

```bash
obsidian-web-bridge create --path <path> [options]
```

### フラグ

| フラグ | 型 | 必須 | 説明 |
|-------|----|----|------|
| `--path <path>` | string | ○ | 作成するノートのパス（例: `Notes/test.md`） |
| `--title <title>` | string | ✗ | frontmatterのタイトル |
| `--tag <tag>` | string | ✗ | frontmatterのタグ（複数指定可） |
| `--body <text>` | string | ✗ | ノート本文 |
| `--file <path>` | string | ✗ | 本文をファイルから読み込み |

Sources: [cmd/create.go:13-18,40-47]()

### 本文入力の優先順位

本文は以下の優先順位で決定されます（Sources: [cmd/create.go:50-75]()):

1. `--file <path>` で指定されたファイル
2. 標準入力（stdinにデータがある場合）
3. `--body <text>` フラグで指定されたテキスト
4. すべてが空の場合はエラー

### Frontmatter

`--title`と`--tag`が指定された場合、frontmatterは以下の形式で自動生成されます（Sources: [cmd/create.go:77-93]()):

```yaml
---
title: "Your Title"
tags:
  - tag1
  - tag2
---
```

### 実行例

**フラグで本文を直接指定:**

```bash
obsidian-web-bridge create \
  --path "DailyReports/2026-03-27.md" \
  --title "日報" \
  --tag daily-report \
  --body "## 作業内容\n- タスク1\n- タスク2"
```

**ファイルから本文を読み込み:**

```bash
obsidian-web-bridge create \
  --path "Notes/article.md" \
  --title "技術記事" \
  --file ./article.md
```

**標準入力から本文を読み込み:**

```bash
cat report.md | obsidian-web-bridge create \
  --path "Notes/report.md" \
  --title "レポート"
```

**frontmatterなしで作成:**

```bash
obsidian-web-bridge create \
  --path "Notes/simple.md" \
  --body "シンプルなノート"
```

## read コマンド

ノートを読み取り、frontmatterと本文を標準出力に表示します。

### 構文

```bash
obsidian-web-bridge read --path <path>
```

### フラグ

| フラグ | 型 | 必須 | 説明 |
|-------|----|----|------|
| `--path <path>` | string | ○ | 読み取るノートのパス |

Sources: [cmd/read.go:11,38-40]()

### 出力形式

frontmatterが存在する場合は YAML フロントマター形式で出力されます（Sources: [cmd/read.go:24-33]()):

```
---
title: "Your Title"
tags:
  - tag1
  - tag2
---

本文がここに表示されます
```

frontmatterがない場合は本文のみが表示されます。

### 実行例

```bash
obsidian-web-bridge read --path "Notes/article.md"
```

**出力をファイルに保存:**

```bash
obsidian-web-bridge read --path "Notes/article.md" > output.md
```

**JQ で JSON 出力を解析:**

```bash
obsidian-web-bridge read --path "Notes/article.md" | grep "^title:"
```

## update コマンド

既存のノートを更新します。

### 構文

```bash
obsidian-web-bridge update --path <path> [options]
```

### フラグ

| フラグ | 型 | 必須 | 説明 |
|-------|----|----|------|
| `--path <path>` | string | ○ | 更新するノートのパス |
| `--title <title>` | string | ✗ | frontmatterのタイトル |
| `--tag <tag>` | string | ✗ | frontmatterのタグ（複数指定可） |
| `--body <text>` | string | ✗ | ノート本文 |
| `--file <path>` | string | ✗ | 本文をファイルから読み込み |

Sources: [cmd/update.go:10-16,38-45]()

`update`コマンドは`create`コマンドと同じフラグを使用します。本文入力の優先順位も同じです（Sources: [cmd/update.go:22-27]()）。

### 実行例

**本文を更新:**

```bash
obsidian-web-bridge update \
  --path "Notes/article.md" \
  --body "更新後の内容"
```

**frontmatterのみを更新:**

```bash
obsidian-web-bridge update \
  --path "Notes/article.md" \
  --title "新しいタイトル" \
  --tag important
```

**ファイルから本文を更新:**

```bash
obsidian-web-bridge update \
  --path "Notes/article.md" \
  --file ./updated-content.md
```

## delete コマンド

ノートを削除します。

### 構文

```bash
obsidian-web-bridge delete --path <path>
```

### フラグ

| フラグ | 型 | 必須 | 説明 |
|-------|----|----|------|
| `--path <path>` | string | ○ | 削除するノートのパス |

Sources: [cmd/delete.go:10,25-28]()

### 実行例

```bash
obsidian-web-bridge delete --path "Notes/article.md"
```

## 環境変数の設定

クライアントコマンドを繰り返し実行する場合、環境変数を設定すると便利です（Sources: [cmd/root.go:62-89]()):

```bash
export OWB_SERVER=http://192.168.1.100:18484
export OWB_API_KEY=your-secret-key

# これで --server と --api-key フラグが不要になる
obsidian-web-bridge create --path "Notes/test.md" --body "テスト"
obsidian-web-bridge read --path "Notes/test.md"
```

## コマンド実行フロー

各クライアントコマンド（create、read、update、delete）の実行フローを以下の図に示します。

```mermaid
graph TD
    A["CLIコマンド実行"] --> B{"グローバルフラグ<br/>環境変数を読み込み"}
    B --> C["サーバーアドレス決定"]
    C --> D["APIキー決定"]
    D --> E["HTTPクライアント作成"]
    E --> F{"コマンド種別<br/>判定"}
    F -->|create| G["Create API呼び出し"]
    F -->|read| H["Read API呼び出し"]
    F -->|update| I["Update API呼び出し"]
    F -->|delete| J["Delete API呼び出し"]
    G --> K["レスポンス処理"]
    H --> K
    I --> K
    J --> K
    K --> L{"ステータス<br/>コード判定"}
    L -->|成功| M["出力表示<br/>終了"]
    L -->|エラー| N["エラーメッセージ<br/>終了"]
```

## トラブルシューティング

### サーバーに接続できない

**エラー:**
```
error: connection refused
```

**原因と対策:**
1. サーバーが起動しているか確認
2. `--server`フラグまたは`OWB_SERVER`環境変数が正しいか確認
3. ファイアウォール設定を確認
4. ポート番号がサーバー設定と一致しているか確認

### API キー認証失敗

**エラー:**
```
error: unauthorized
```

**原因と対策:**
1. `--api-key`フラグまたは`OWB_API_KEY`環境変数が正しいか確認
2. 設定ファイルの`api_key`値が正しいか確認
3. サーバーの`api_key`設定と一致しているか確認

### ノートパスが無効

**エラー:**
```
error: invalid path
```

**原因と対策:**
1. パスがローカルファイルシステムパスではなく、vaultの相対パスであることを確認
2. パスのセパレータはスラッシュ（`/`）を使用
3. 拡張子（`.md`）を含める

### vault パスが見つからない

**エラー:**
```
vault path does not exist: /path/to/vault
```

**原因と対策:**
1. `--vault`フラグで指定したパスが存在するか確認
2. 設定ファイルの`vault_path`が正しいか確認
3. パスの相対パスではなく絶対パスを使用

## ビルド

CLIを再ビルドする場合：

```bash
go build -o obsidian-web-bridge .
```

出力バイナリは同じ名前`obsidian-web-bridge`になります。

## Related Pages

- [システム概要](System-Overview) — obsidian-web-bridgeの全体像、プロジェクト構成、ユースケース
- [REST API仕様](REST-API-Specification) — HTTPエンドポイント一覧、リクエスト/レスポンス形式
- [設定とデプロイメント](Configuration-and-Deployment) — 設定ファイル形式、デプロイメント方法
- [認証とセキュリティ](Authentication-and-Security) — API認証、セキュリティベストプラクティス
- [アーキテクチャ設計](Architecture-Design) — システム全体の構成、各パッケージの責務
