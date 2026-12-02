---
name: new-project-setup
description: 新規プロジェクトの開発環境を立ち上げるときの初期セットアップ。pnpm 化、依存更新の 7 日 cooldown（pnpm / Cargo / Renovate）、Docker 化、private リポジトリ作成と CI での検証までを行う。「新しくプロジェクトを作った」「pnpm 化」「docker 化」「cooldown を設定」「Renovate を入れて」などの依頼で使う。
---

# 新規プロジェクトの初期セットアップ

雛形を生成した直後のプロジェクトに、標準の設定群を入れる手順。既存プロジェクトでも、必要な reference だけを読めば流用できる。

## 方針

- パッケージマネージャーは pnpm。npm / yarn の lockfile は残さない
- 依存の解決・更新には **7 日の cooldown** を、対応している全ツールに設定する
- corepack は使わない（Node 25 以降は同梱されない）。Docker で pnpm を入れるときに限り、`npm install -g pnpm@<packageManager と同じバージョン>` で入れる
- バージョンは `latest` ではなく具体的に固定する

## 手順

1. **現状をコミットする**: git リポジトリでなければ `git init -b main` を実行し、雛形のまま初回コミットする。`.env` などの秘密情報が `.gitignore` で除外されていることを確認してからステージする
2. **トピックブランチを作る**（例: `build/pnpm-and-docker`）
3. **設定を入れる**: プロジェクトで使っているものに応じて reference を読む
   - Node / フロントエンド → [references/pnpm.md](references/pnpm.md)
   - Rust → [references/cargo.md](references/cargo.md)
   - 依存の自動更新 → [references/renovate.md](references/renovate.md)
   - コンテナ化 → [references/docker.md](references/docker.md)
   - リポジトリ作成と CI → [references/github.md](references/github.md)
4. **現行仕様を確認する**: reference の内容は確認日時点のもの。ツールのバージョンで設定キーや既定値が変わるため、適用前に reference に書いた公式ドキュメントで確認する。仕様が変わっていたら reference を更新する
5. **ローカルで検証する**: install、型チェック・lint、build、テスト、`docker compose up` で起動とヘルスチェック
6. **リポジトリを作り CI で検証する**: [references/github.md](references/github.md) に従う。作成先のアカウントや org は推測せず、ユーザーに確認する

## コミットの分け方

関心ごとに分ける。例:

1. `build: パッケージマネージャーを npm から pnpm に移行`
2. `build(cargo): 依存解決に 7 日間の cooldown を設定`
3. `build(docker): Dockerfile と compose.yaml を追加`
4. `ci(renovate): 7 日間の minimumReleaseAge 付きで Renovate を導入`
