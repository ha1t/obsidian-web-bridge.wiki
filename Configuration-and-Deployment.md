# 設定とデプロイメント

本ページでは、obsidian-web-bridgeの設定方法、ビルド手順、サーバー起動方法、利用可能なコマンドラインフラグと環境変数について詳細に説明します。本システムは、設定ファイル（YAML形式）とコマンドラインフラグの両方の方法で構成できます。詳細は[システム概要](System-Overview)および[CLIコマンドリファレンス](CLI-Command-Reference)も併せて参照してください。

## ビルド

obsidian-web-bridgeは、単一のGoバイナリとしてビルドされます。APIサーバーとCLIクライアント機能が同じバイナリに含まれています。

### ビルドコマンド

最もシンプルなビルド方法は、プロジェクトルートで以下のコマンドを実行することです。

```bash
go build -o obsidian-web-bridge .
```

このコマンドにより、`obsidian-web-bridge`という実行可能ファイルが生成されます。Sources: [main.go:1-7](https://github.com/ha1t/obsidian-web-bridge/blob/main/main.go)

### 前提条件

ビルドにはGo 1.22.2以上が必要です。Sources: [go.mod:3](https://github.com/ha1t/obsidian-web-bridge/blob/main/go.mod)

## 設定ファイル形式（YAML）

### ファイルレイアウト

obsidian-web-bridgeはYAML形式の設定ファイルをサポートします。サーバー起動時に設定ファイルをロードすることで、複数のパラメータを一度に指定できます。

### 設定項目

```yaml
vault_path: /path/to/your/ObsidianVault
port: 18484
api_key: "your-secret-key"
bind: "0.0.0.0"
server: "http://localhost:18484"
```

Sources: [config.yaml.example](https://github.com/ha1t/obsidian-web-bridge/blob/main/config.yaml.example)

各項目の詳細は以下の通りです。

| 項目 | 型 | デフォルト | 必須 | 説明 |
|------|-----|-----------|------|------|
| `vault_path` | 文字列 | なし | ✓ | Obsidian vaultのディレクトリパス。絶対パスまたは相対パスで指定できます。 |
| `api_key` | 文字列 | なし | ✓ | APIサーバーの認証キー。クライアントからのリクエスト時に`Authorization: Bearer`ヘッダーで指定されます。 |
| `port` | 整数 | 18484 | | APIサーバーがリッスンするポート番号。1～65535の範囲で指定できます。 |
| `bind` | 文字列 | 0.0.0.0 | | APIサーバーがバインドするIPアドレス。0.0.0.0ですべてのネットワークインターフェースをリッスンします。 |
| `server` | 文字列 | なし | | CLIクライアントが接続するサーバーアドレス。クライアントコマンド実行時の接続先デフォルト値として使用されます。 |

Sources: [config/config.go:10-16](https://github.com/ha1t/obsidian-web-bridge/blob/main/config/config.go)

### デフォルト値の適用

設定ファイルに記載されていない項目には、デフォルト値が自動的に適用されます。

- `port`: 18484
- `bind`: 0.0.0.0

Sources: [config/config.go:24-27](https://github.com/ha1t/obsidian-web-bridge/blob/main/config/config.go)

### 必須項目の検証

サーバー起動時には、`vault_path`と`api_key`の両項目が必須です。どちらかが設定されていない場合、サーバーは起動に失敗します。

Sources: [config/config.go:33-38](https://github.com/ha1t/obsidian-web-bridge/blob/main/config/config.go)

## 環境変数

CLIクライアントは、以下の環境変数をサポートします。環境変数の値は、コマンドラインフラグよりも優先順位が低く、設定ファイルの値よりも優先順位が高い位置付けです。

### サポートされている環境変数

| 環境変数 | 説明 |
|---------|------|
| `OWB_SERVER` | CLIクライアントが接続するAPIサーバーのアドレス。デフォルト値: `http://localhost:18484` |
| `OWB_API_KEY` | APIサーバーへの認証キー。 |

Sources: [cmd/root.go:62-89](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/root.go)

### 環境変数設定例

```bash
export OWB_SERVER=http://192.168.1.100:18484
export OWB_API_KEY=your-secret-key
obsidian-web-bridge create --path "Notes/test.md" --body "Hello"
```

## コマンドラインフラグ

### グローバルフラグ

すべてのCLIコマンドで使用可能なグローバルフラグは以下の通りです。

| フラグ | 短縮形 | 型 | デフォルト | 説明 |
|--------|--------|-----|-----------|------|
| `--config` | | 文字列 | | 設定ファイルのパス。指定されない場合、バイナリのディレクトリ内の`config.yaml`が自動的に探索されます。 |
| `--server` | | 文字列 | `http://localhost:18484` | APIサーバーのアドレス。環境変数`OWB_SERVER`で上書き可能です。 |
| `--api-key` | | 文字列 | | APIキー。環境変数`OWB_API_KEY`で上書き可能です。 |

Sources: [cmd/root.go:30-34](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/root.go)

### サーバーコマンドのフラグ

`server`サブコマンドは、以下のフラグをサポートします。

| フラグ | 型 | デフォルト | 必須 | 説明 |
|--------|-----|-----------|------|------|
| `--config` | 文字列 | | | 設定ファイルのパス。指定された場合、他のフラグで上書きできます。 |
| `--vault` | 文字列 | | | Obsidian vaultのディレクトリパス。 |
| `--port` | 整数 | 18484 | | APIサーバーがリッスンするポート番号。 |
| `--server-api-key` | 文字列 | | | APIキー。 |
| `--bind` | 文字列 | 0.0.0.0 | | バインドアドレス。 |

Sources: [cmd/server.go:80-86](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/server.go)

### CLIコマンドのフラグ

#### create コマンド

```bash
obsidian-web-bridge create [flags]
```

| フラグ | 型 | 必須 | 説明 |
|--------|-----|------|------|
| `--path` | 文字列 | ✓ | 作成するノートのパス。vaultルートからの相対パスで指定します。 |
| `--title` | 文字列 | | frontmatterに設定するタイトル。 |
| `--tag` | 文字列スライス | | frontmatterに設定するタグ。複数回指定で複数のタグを設定可能です。 |
| `--body` | 文字列 | | ノートの本文。`--file`またはstdinと共存できません。 |
| `--file` | 文字列 | | 本文を読み込むファイルパス。 |

Sources: [cmd/create.go:40-47](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/create.go)

#### read コマンド

```bash
obsidian-web-bridge read [flags]
```

| フラグ | 型 | 必須 | 説明 |
|--------|-----|------|------|
| `--path` | 文字列 | ✓ | 取得するノートのパス。vaultルートからの相対パスで指定します。 |

Sources: [cmd/read.go:37-40](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/read.go)

#### update コマンド

```bash
obsidian-web-bridge update [flags]
```

| フラグ | 型 | 必須 | 説明 |
|--------|-----|------|------|
| `--path` | 文字列 | ✓ | 更新するノートのパス。vaultルートからの相対パスで指定します。 |
| `--title` | 文字列 | | frontmatterに設定するタイトル。 |
| `--tag` | 文字列スライス | | frontmatterに設定するタグ。複数回指定で複数のタグを設定可能です。 |
| `--body` | 文字列 | | ノートの本文。 |
| `--file` | 文字列 | | 本文を読み込むファイルパス。 |

Sources: [cmd/update.go:38-46](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/update.go)

#### delete コマンド

```bash
obsidian-web-bridge delete [flags]
```

| フラグ | 型 | 必須 | 説明 |
|--------|-----|------|------|
| `--path` | 文字列 | ✓ | 削除するノートのパス。vaultルートからの相対パスで指定します。 |

Sources: [cmd/delete.go:25-28](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/delete.go)

## サーバー起動方法

### 起動フロー

サーバーの起動には、`server`サブコマンドを使用します。下図は、設定ロード時の優先順位を示しています。

```mermaid
flowchart TD
    A["server サブコマンド実行"] --> B["--config フラグ確認"]
    B -->|指定あり| C["設定ファイルロード"]
    B -->|指定なし| D["コマンドラインフラグから構築"]
    C --> E["コマンドラインフラグで上書き"]
    D --> F["デフォルト値を適用"]
    E --> G["vault_path と api_key の検証"]
    F --> G
    G -->|OK| H["Vault インスタンス初期化"]
    G -->|NG| I["エラー出力"]
    H --> J["Server インスタンス作成"]
    J --> K["ListenAndServe 実行"]
    K --> L["HTTP サーバー起動"]
```

Sources: [cmd/server.go:21-77](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/server.go)

### 設定ファイルを使用した起動

最も推奨される方法は、YAML形式の設定ファイルを使用することです。まず、設定ファイルのサンプルをコピーして、必要に応じて編集します。

```bash
cp config.yaml.example config.yaml
# config.yaml を編集して vault_path と api_key を設定
./obsidian-web-bridge server --config config.yaml
```

サーバーが正常に起動すると、以下のメッセージが表示されます。

```
Starting server on 0.0.0.0:18484
```

### コマンドラインフラグを使用した起動

設定ファイルを使わず、すべてのパラメータをコマンドラインフラグで指定することもできます。

```bash
./obsidian-web-bridge server \
  --vault /path/to/ObsidianVault \
  --server-api-key "your-secret-key"
```

デフォルトポート18484でサーバーが起動します。異なるポートで起動する場合は、`--port`フラグを指定します。

```bash
./obsidian-web-bridge server \
  --vault /path/to/ObsidianVault \
  --server-api-key "your-secret-key" \
  --port 8080 \
  --bind "127.0.0.1"
```

### 設定ロード優先順位

サーバー起動時の設定値は、以下の優先順位でマージされます。

1. コマンドラインフラグ（最優先）
2. 設定ファイル内の値
3. デフォルト値（最優先度が低い）

Sources: [cmd/server.go:42-54](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/server.go)

## CLIクライアントの設定優先順位

CLIコマンド実行時のサーバーアドレスとAPIキーは、以下の優先順位で決定されます。

```mermaid
flowchart TD
    A["CLI コマンド実行"] --> B["--server フラグ確認"]
    B -->|指定あり| C["その値を使用"]
    B -->|指定なし| D["OWB_SERVER 環境変数確認"]
    D -->|設定あり| E["その値を使用"]
    D -->|設定なし| F["設定ファイル読み込み"]
    F -->|読み込み成功| G["config.server の確認"]
    G -->|指定あり| H["その値を使用"]
    G -->|指定なし| I["port からデフォルト URL 構築"]
    F -->|読み込み失敗| J["デフォルト値を使用"]
    I --> J
    J --> K["http://localhost:18484"]
```

Sources: [cmd/root.go:62-89](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/root.go)

## パラメータの詳細説明

### vault_path

Obsidian vaultのディレクトリパスを指定します。このディレクトリには、複数の`.md`ファイルと、サブディレクトリ内にさらにMarkdownファイルが存在する可能性があります。相対パスまたは絶対パスの両方に対応しています。

サーバー起動時に、指定されたパスの存在確認が行われます。パスが存在しない場合は、起動に失敗します。

Sources: [cmd/server.go:69-72](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/server.go)

### api_key

APIサーバーの認証に使用される秘密キーです。CLIクライアントがリクエストを送信する際に、`Authorization: Bearer <api_key>`ヘッダーで指定されます。本番環境では、十分に長く複雑なキーを設定することを強く推奨します。

Sources: [server/server.go:10-17](https://github.com/ha1t/obsidian-web-bridge/blob/main/server/server.go)

### port

APIサーバーがリッスンするポート番号です。デフォルト値は18484です。複数のサーバーインスタンスを同時実行する場合は、各インスタンスに異なるポート番号を指定してください。

Sources: [cmd/server.go:62-64](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/server.go)

### bind

APIサーバーがバインドするIPアドレスです。以下のいずれかを指定できます。

- `0.0.0.0`: すべてのネットワークインターフェースでリッスン
- `127.0.0.1`: ローカルホストのみでリッスン
- `192.168.1.100`: 特定のIPアドレスでリッスン

デフォルト値は`0.0.0.0`です。

Sources: [cmd/server.go:65-67](https://github.com/ha1t/obsidian-web-bridge/blob/main/cmd/server.go)

## 実行例

### シナリオ1: ローカルマシンでの開発

ローカル開発環境では、設定ファイルを使わずにコマンドラインフラグでサーバーを起動することが多いです。

```bash
# ビルド
go build -o obsidian-web-bridge .

# サーバー起動（ローカルのObsidian vaultで動作）
./obsidian-web-bridge server \
  --vault ~/Documents/MyVault \
  --server-api-key "dev-key-12345"

# 別のターミナルでCLIコマンド実行
./obsidian-web-bridge create \
  --server http://localhost:18484 \
  --api-key "dev-key-12345" \
  --path "DailyReports/2026-03-27.md" \
  --title "開発作業日報" \
  --body "## 本日の作業\n- 機能実装\n- テスト実施"
```

### シナリオ2: 本番サーバーでのデプロイ

本番環境では、設定ファイルを使用して、セキュアにサーバーを起動します。

```bash
# 設定ファイルの準備
cat > config.yaml << EOF
vault_path: /var/obsidian/vault
port: 18484
api_key: "$(openssl rand -hex 32)"
bind: "0.0.0.0"
EOF

# サーバー起動
/usr/local/bin/obsidian-web-bridge server --config /etc/obsidian-web-bridge/config.yaml

# CLIから環境変数経由でアクセス
export OWB_SERVER=http://192.168.1.100:18484
export OWB_API_KEY=$(grep api_key config.yaml | cut -d: -f2 | tr -d ' "')
./obsidian-web-bridge read --path "Documents/important.md"
```

### シナリオ3: Docker での実行

Dockerコンテナ内でサーバーを実行する場合の例です。

```bash
# Dockerfile
FROM golang:1.22.2 AS builder
WORKDIR /build
COPY . .
RUN go build -o obsidian-web-bridge .

FROM golang:1.22.2
COPY --from=builder /build/obsidian-web-bridge /usr/local/bin/
COPY config.yaml.example /etc/obsidian-web-bridge/config.yaml
EXPOSE 18484
CMD ["obsidian-web-bridge", "server", "--config", "/etc/obsidian-web-bridge/config.yaml"]
```

コンテナ起動時に環境変数で設定ファイルのパスを指定できます。

```bash
docker build -t obsidian-web-bridge .
docker run -d \
  -p 18484:18484 \
  -v /path/to/vault:/var/obsidian/vault \
  -e VAULT_PATH=/var/obsidian/vault \
  -e API_KEY=your-secret-key \
  obsidian-web-bridge
```

## Related Pages

- [システム概要](System-Overview) — プロジェクト構成、技術スタック、主な特徴
- [CLIコマンドリファレンス](CLI-Command-Reference) — すべてのCLIコマンドの詳細
- [REST API仕様](REST-API-Specification) — HTTP API エンドポイント仕様
- [認証とセキュリティ](Authentication-and-Security) — API認証とセキュリティベストプラクティス
- [HTTPサーバー実装](HTTP-Server-Implementation) — サーバー実装の詳細
