# Cargo

確認日: 2026-12（Cargo 1.100）
公式: https://doc.rust-lang.org/cargo/reference/config.html （`registry.global-min-publish-age`）/ https://doc.rust-lang.org/cargo/reference/resolver.html

## .cargo/config.toml

```toml
# 公開から 7 日経過していないバージョンは依存解決で選ばない（Cargo 1.100 以降）
[registry]
global-min-publish-age = "7 days"
```

- レジストリ単位で上書きするなら `[registries.<name>] min-publish-age = "..."`
- 環境変数は `CARGO_REGISTRY_GLOBAL_MIN_PUBLISH_AGE`
- パッケージ単位の例外指定はない。一時的に外すなら `CARGO_RESOLVER_INCOMPATIBLE_PUBLISH_AGE=allow`

## 注意点

- **Cargo 1.100 で安定化**。1.99 以前は `warning: ignoring registry.global-min-publish-age without -Zmin-publish-age` を出して無視するだけでエラーにはならない。設定が黙って効かない状態を避けるため、`Cargo.toml` の `rust-version` を 1.100 以上にする
- cooldown は依存解決にだけ効く。**`Cargo.lock` に既にあるバージョンはそのまま使われる**ので、既存の lockfile でのビルドは通る
- 依存クレートが全バージョンとも 7 日未満（公開直後のフレームワークなど）だと、`cargo update` は失敗する。PR などに注意として書いておく
- 検証: `cargo update --dry-run` で、新しすぎるバージョンが `too new (published ... ago, minimum age 7 days)` と表示されれば効いている
- mise などでツールチェーンを切り替えた場合、起動済みのシェルに `RUSTUP_TOOLCHAIN` が古い値のまま残ることがある。`cargo --version` で確認する
