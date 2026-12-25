<div align="center">

<img src="docs/logo.svg" width="96" height="96" alt="seal-generator Logo" />

# Seal Generator V2

<p align="center">
  <img src="docs/cover.png" alt="seal-generator cover" width="800" />
</p>

**React・TypeScript・Go で構築されたオンライン印章デザイン＆商用エクスポートプラットフォーム。**

[![Release](https://img.shields.io/github/v/release/wangchaozhi/seal-generator?color=007aff&label=Release)](https://github.com/wangchaozhi/seal-generator/releases)
[![Stars](https://img.shields.io/github/stars/wangchaozhi/seal-generator?style=flat&color=f59e0b)](https://github.com/wangchaozhi/seal-generator/stargazers)

[简体中文](README.md) | [English](README.en.md) | **日本語**

[最新版をダウンロード](https://github.com/wangchaozhi/seal-generator/releases/latest)

</div>

React + TypeScript + Go で動作する印章編集・商用エクスポートプラットフォームです。プロダクト仕様の M1〜M4 を網羅しています。

## 実装済み機能

- **完全な SealConfig v2 エディタ**：円形・楕円・角印、6 種類のテキスト／中央画像レイヤー、枠線の詳細パラメータ、5 種類の決定論的テクスチャ、テンプレート、ローカル下書き、40 段階の Undo/Redo に対応。
- **プレビューおよび本番レンダリング**：ローカルでの SVG/PNG プレビュー出力に加え、Go バックエンドによる厳格なバリデーションと正式 SVG レンダリング、Node Worker（`resvg` + `sharp`）による PNG 生成・アップロード画像の再エンコード・メタデータ削除を実装。
- **認証とセッション管理**：メール登録・ログイン、QQ / WeChat / GitHub / Google OAuth 認証、PBKDF2 パスワードハッシュ、永続 HttpOnly セッション、デバイス一覧・失効、管理者 TOTP に対応。
- **クラウド保存と非同期ジョブ**：クラウド設定保存、非同期生成履歴、冪等ジョブ、プライベートオブジェクトストレージ、120 秒有効の使い切りダウンロードトークン。
- **決済と課金フロー**：サーバー固定価格、決済コールバックの HMAC 署名検証・金額検証・冪等処理、単発アンロック、VIP、返金、請求書フローを実装。
- **管理コンソール**：ユーザー・注文・ジョブ・返金・請求書・テンプレート・フォント・テクスチャ・監査ログの管理画面を提供。VIP リソースはサーバー側権限でフィルタリング。
- **柔軟な永続化とキュー**：PostgreSQL による業務データ管理と Redis による分散キュー・ルート単位のレート制限に対応。外部依存なしでもアトミック JSON ファイルとローカルキューへ自動フォールバック。
- **多層セキュリティ対策**：Origin/CSRF 防御、CORS ホワイトリスト、CSP レポート、アップロードファイルの実形式・サイズ・ピクセル・再エンコード検証、オブジェクト単位の認可、API `no-store`、Prometheus メトリクスを装備。

## ローカル開発

```bash
cp .env.example .env
make test
make dev            # API・Worker・Web を一括起動（Ctrl+C で全停止）
```

`./scripts/start-dev.sh` を直接実行することもできます。ログと PID は Git 管理外の `tmp/dev` に出力され、`OPEN_BROWSER=true` を設定すると準備完了時に自動でブラウザが開きます。個別サービスのデバッグには `make dev-api`、`make dev-worker`、`make dev-web` を利用してください。

`APP_DATABASE_URL` / `APP_REDIS_URL` を設定しない場合、API は `apps/api/tmp/data` 配下のローカル永続化を使用するため、外部依存なしで開発できます。

## フルコンテナ構成

```bash
docker compose up -d --build
BASE_URL=http://localhost:8080 ./scripts/smoke-test.sh
```

Web エントリポイントは `http://localhost:8088` です。Compose により PostgreSQL、マイグレーション、Redis、API、PNG Worker、Nginx Web が起動します。

本番環境では強固なランダム値の `APP_PAYMENT_CALLBACK_SECRET` と Base32 形式の `APP_ADMIN_MFA_SECRET` を必ず設定し、決済シミュレーションを無効化した上で TLS プロキシ配下で運用してください。デプロイと復旧手順は [deployment.md](docs/operations/deployment.md)、リリース判定基準は [acceptance.md](docs/operations/acceptance.md)、API 仕様は [openapi.yaml](docs/contracts/openapi.yaml) を参照してください。

## リリース

`main` ブランチのコミットにセマンティックバージョンタグ（例：`v2.1.0`）を付けてプッシュすると、Release CI が全テストを実行し、クロスプラットフォーム API バイナリ・Web／デプロイ用アーカイブ・SHA-256 チェックサム・ビルド来歴証明を生成するとともに、3 種類のマルチアーキテクチャ GHCR イメージを公開して GitHub Release を作成します。プレリリースタグ（例：`v2.1.0-rc.1`）にも対応しています。

## セキュリティ境界

ブラウザ上の抑止策はセキュリティ境界ではありません。透かしなし権限、価格、フォント／アセットのライセンス、アップロード処理、正式レンダリング、プライベートファイル、ダウンロード消費はすべてバックエンドで再計算されます。完全な商用フォントは `apps/web/public` や公開静的ディレクトリに配置しないでください。
