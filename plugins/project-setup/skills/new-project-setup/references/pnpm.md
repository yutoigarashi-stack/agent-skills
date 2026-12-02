# pnpm

確認日: 2026-12（pnpm 12.5）
公式: https://pnpm.io/settings / https://pnpm.io/installation

## package.json

- `"packageManager": "pnpm@<x.y.z>"` で固定する。CI（`pnpm/action-setup`）はここからバージョンを読む
- scripts 内の `npm run` は `pnpm run` に置き換える
- `overrides` は package.json ではなく `pnpm-workspace.yaml` に移す

## pnpm-workspace.yaml

```yaml
# 公開から 7 日（10080 分）経過していないバージョンは解決しない
minimumReleaseAge: 10080

overrides:
    some-package: <置き換え先>

# ビルドスクリプトの実行可否を明示する
allowBuilds:
    some-native-package: true
    unneeded-postinstall: false
```

- `minimumReleaseAge` の単位は**分**
- 依存にビルドスクリプトがあると `pnpm install` が `ERR_PNPM_IGNORED_BUILDS` で止まる。何をするスクリプトかを確認してから `allowBuilds` で `true` / `false` を決める。不要なものは `false` にし、理由をコメントで残す
- pnpm が `allowBuilds` に仮の値（`set this to true or false`）を自動で書き込むことがある。手で追記すると重複キーでパースエラーになるので、ファイル全体を整理する

## 移行手順

1. 現状をコミットしてから、`package-lock.json` を `git rm` し、`node_modules` を削除する
2. `pnpm install`（cooldown を効かせるため、既存の lockfile は取り込まずに解決し直す）
3. 型チェック・lint・build を実行する。フォーマッタが `package.json` のキー順などを指摘したら、プロジェクトのフォーマッタで直す
4. README / AGENTS.md / スキルなどのドキュメント内のコマンドも `pnpm` に更新する
