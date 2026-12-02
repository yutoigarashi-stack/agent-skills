# Renovate

確認日: 2026-12（Renovate 44）
公式: https://docs.renovatebot.com/configuration-options/#minimumreleaseage / https://docs.renovatebot.com/modules/manager/regex/

## renovate.json

```json
{
    "$schema": "https://docs.renovatebot.com/renovate-schema.json",
    "extends": ["config:recommended"],
    "minimumReleaseAge": "7 days",
    "internalChecksFilter": "strict",
    "customManagers": [
        {
            "description": "Dockerfile で入れる pnpm を package.json の packageManager と揃えて更新する",
            "customType": "regex",
            "managerFilePatterns": ["/(^|/)Dockerfile$/"],
            "matchStrings": ["npm install -g pnpm@(?<currentValue>\\S+)"],
            "depNameTemplate": "pnpm",
            "datasourceTemplate": "npm"
        }
    ],
    "packageRules": [
        {
            "matchDepNames": ["pnpm"],
            "groupName": "pnpm"
        }
    ]
}
```

- `internalChecksFilter: "strict"` にすると、cooldown を満たすまで PR 自体を作らない
- `packageManager` フィールドは Renovate が標準で更新する。Dockerfile の `RUN npm install -g pnpm@x` は自動検出されないので、`customManagers` で拾い、`groupName` で同じ PR にまとめる
- `managerFilePatterns` は旧名 `fileMatch`。どちらが有効かは Renovate のバージョンで確認する
- 検証: `pnpm dlx --package=renovate@<固定バージョン> renovate-config-validator --strict renovate.json`（実行には権限の確認が入ることがある）
