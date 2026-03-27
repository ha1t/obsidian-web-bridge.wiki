# obsidian-web-bridge

Obsidian vaultをHTTP API経由でCRUD操作できるGoアプリケーション。単一バイナリにAPIサーバーとCLIクライアントを同居させており、複数端末からノートの作成・取得・更新・削除が可能。

Generated: 2026-03-27 18:32:32

## Pages

- [システム概要](System-Overview) — obsidian-web-bridgeの全体像、プロジェクト構成、技術スタック、主な特徴を説明。APIサーバーとCLIクライアントの関係性、ユースケースを記述。
- [アーキテクチャ設計](Architecture-Design) — システム全体の構成、各パッケージ（server, client, vault, config, cmd）の責務、データの流れ、コンポーネント間の相互作用を説明。
- [REST API仕様](REST-API-Specification) — HTTP APIエンドポイント一覧、リクエスト/レスポンス形式、ステータスコード、認証方法、具体的なcurlコマンド例を記述。
- [CLIコマンドリファレンス](CLI-Command-Reference) — すべてのCLIコマンド（create, read, update, delete, server）の使用方法、オプション、環境変数、具体的な実行例を記述。
- [Vault抽象化層](Vault-Abstraction-Layer) — Vaultパッケージの設計と実装、ファイルシステムとの連携、パス検証ロジック、CRUD操作の詳細な仕組みを説明。
- [Frontmatter処理](Frontmatter-Processing) — YAMLフロントマターの解析と生成、MarshalNote/UnmarshalNote関数の動作、Markdownファイル形式の仕様を詳細に説明。
- [設定とデプロイメント](Configuration-and-Deployment) — 設定ファイル形式（YAML）、環境変数、コマンドラインフラグ、ビルド方法、サーバー起動方法、各パラメータの説明。
- [認証とセキュリティ](Authentication-and-Security) — Bearer トークンベースのAPI認証、APIキー管理、パストラバーサル対策、ファイル検証ロジック、セキュリティベストプラクティスを説明。
- [エラーハンドリング](Error-Handling) — エラー型（errAlreadyExists, errNotFound）、HTTPステータスコード（409, 404, 400など）、エラーメッセージ、エラー対処フロー（衝突時の処理など）。
- [テスト戦略](Testing-Strategy) — ユニットテストと統合テストの構成、テスト方法、テストの実行、各パッケージのテストカバレッジと狙いを説明。
- [HTTPクライアント実装](HTTP-Client-Implementation) — clientパッケージの設計、APIサーバーとの通信方法、リクエスト/レスポンス処理、エラーハンドリングを詳細に説明。
- [HTTPサーバー実装](HTTP-Server-Implementation) — serverパッケージの設計、ハンドラの実装、ミドルウェアの仕組み、リクエスト処理フロー、レスポンス形式を詳細に説明。
