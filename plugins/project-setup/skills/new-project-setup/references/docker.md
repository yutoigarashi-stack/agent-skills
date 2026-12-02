# Docker

確認日: 2026-12

## pnpm の入れ方

```dockerfile
FROM node:24-trixie-slim AS assets
WORKDIR /app
# package.json の packageManager と同じバージョンを入れる
RUN npm install -g pnpm@12.5.1
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
RUN --mount=type=cache,target=/root/.local/share/pnpm/store \
    pnpm install --frozen-lockfile
```

- corepack は使わない（Node 25 以降は同梱されない）
- バージョンは `packageManager` と揃え、Renovate の `customManagers` で追従させる（[renovate.md](renovate.md)）
- 別案: pnpm 公式ドキュメント（https://pnpm.io/docker）は公式イメージ `ghcr.io/pnpm/pnpm:<version>` から `/opt/pnpm` を COPY する方式を載せている。npm を使いたくない場合はこちら
- `pnpm-workspace.yaml` も COPY する（`minimumReleaseAge` や `overrides`、`allowBuilds` が入っているため）

## 構成の基本

- マルチステージ: アセットのビルド → アプリのビルド → 実行用の slim イメージ
- ビルドのキャッシュは `RUN --mount=type=cache` を使う。キャッシュマウント上の成果物は後続ステージから見えないので、同じ `RUN` の中で外へコピーする
- 実行用イメージは非 root ユーザーで動かす
- コンテナ内のサーバーは `0.0.0.0` で listen させる
- ベースイメージのタグが存在するか、`docker manifest inspect <image>` で先に確認する

## .dockerignore

`.git`、`.env`、ビルド成果物（`target/`、`node_modules/`、`public/build` など）、ログやアップロード先のディレクトリを除外する。`.env` をイメージに入れない。

## compose.yaml

- アプリ・ワーカー・マイグレーション（1 回だけ実行）・DB を分ける
- `x-app: &app` のアンカーでイメージと環境変数を共有する
- DB は `healthcheck` を付け、マイグレーションは `condition: service_healthy`、アプリは `condition: service_completed_successfully` で待つ
- `.env` は `env_file: [{ path: .env, required: false }]` で任意読み込みにし、DB の接続先などコンテナ間で変わる値は `environment` で上書きする
- ホスト側のポートは `${APP_PORT:-8000}` のように変えられるようにする。DB のポートはホストに公開しない（ローカルの DB と衝突するため）
- compose の DB パスワードは開発用の固定値にとどめ、本番の秘密情報は書かない
- アプリが暗号鍵などを必須とする場合、未設定だとページが 500 になることがある。起動確認ではヘルスチェックだけでなくトップページも叩く
