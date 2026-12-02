# GitHub リポジトリと CI

## リポジトリの作成

- 作成先（個人アカウントか org か）は推測せず、ユーザーに確認する。`gh auth status` でログイン中のアカウント、`gh api user/orgs` で所属 org を確認できる
- private で作成し、main には雛形の初回コミットだけを push する。変更はトピックブランチから PR にする

```sh
gh repo create <name> --private --source . --remote origin
git push -u origin <初回コミットの SHA>:refs/heads/main
git push -u origin <topic-branch>
gh pr create --base main --title "..." --body "..."
```

## CI（GitHub Actions）

### pnpm

```yaml
# バージョンは package.json の packageManager から読み取る
- uses: pnpm/action-setup@v4

- uses: actions/setup-node@v7
  with:
      node-version: 24
      cache: pnpm

- run: pnpm install --frozen-lockfile
```

### Rust

- `dtolnay/rust-toolchain@stable` なら `registry.global-min-publish-age` に必要な Cargo のバージョンを満たす

### Docker

compose で起動し、ヘルスチェックとトップページの応答を確認する。

```yaml
docker:
    runs-on: ubuntu-latest
    steps:
        - uses: actions/checkout@v7
        - run: docker compose build
        # アプリが暗号鍵を必須とする場合は、ここで生成して .env に書く
        - run: docker compose up -d --wait app
        - run: |
              curl --fail --retry 10 --retry-delay 2 --retry-all-errors http://localhost:8000/up
              curl --fail --output /dev/null http://localhost:8000/
        - if: failure()
          run: docker compose logs
```

## CI が起動しないとき

- `gh api repos/<owner>/<repo>/actions/workflows` でワークフローが active か確認する
- GitHub 側の障害を疑う: https://www.githubstatus.com/api/v2/components.json の `Actions` の status を見る
