# 0024. パッケージが使う API が共通なら、peer 依存は複数メジャーを許容する

- ステータス: accepted
- 日付: 2026-12-15
- 決定者: yosuque + Claude Code
- フェーズ: 運用

## コンテキストと課題

jsdom 31 は CSS の解析、セレクタ、computed style の実装を置き換えた。このリポジトリではテストの期待値が 5 件変わり、実装の変更は無かった。`@kohaku-ui/sandbox` は jsdom を optional な peer 依存として宣言しており、使うのは `@kohaku-ui/sandbox/smoke` だけである。peer の範囲は catalog の `^30.1.1` だった。

catalog を `^31.0.1` に上げると、公開する peer の範囲も一緒に上がる。jsdom 30 を使っている利用者は、kohaku の jsdom の使い方が何も変わらないリリースを取り込むために、jsdom を上げることになる。同じ状況は以前にもあり、`@kohaku-ui/storage-redis` は `ioredis: ^5.11.1 || ^6.0.0` を公開している。そのときは 1 パッケージについての判断だった。この ADR はそれを規則として定める。

## 検討した選択肢

- **選択肢A**: catalog に従う。peer の範囲は最新メジャーだけになる(`^31.0.1`)
- **選択肢B**: 範囲を広げる。以前のメジャーを残して新しいメジャーを加える(`^30.1.1 || ^31.0.0`)。devDependency と lockfile は最新に上げる
- **選択肢C**: 以前のメジャーに留まる

## 決定

採用: **選択肢B**

サードパーティの peer 依存に新しいメジャーが出て、パッケージが使う API が両メジャーで同じ場合は、公開する peer の範囲を `catalog:` ではなく `^<以前の下限> || ^<新メジャー>.0.0` と書く。devDependency は `catalog:` のままにする。catalog は新しいメジャーに上がるので、CI が検証するのは最新メジャーだけになる。

jsdom では、`packages/sandbox/package.json` に `jsdom: ^30.1.1 || ^31.0.0` と宣言する。smoke のエントリが使うのは、`pretendToBeVisual` を指定した `JSDOM`、`window.MessageEvent`、`addEventListener` / `dispatchEvent`、`close` で、対象は空のドキュメントである。jsdom 31 はこのどれも変更しておらず、smoke のソースも変えていない。

オブジェクトや型がパッケージの公開 API を越える依存は、この規則の対象外とする。その場合は利用者と kohaku のメジャーを 1 つに揃える([ADR-0023](0023-move-to-hono-5-and-publish-a-single-major-range.ja.md)、hono)。

### 理由

- peer は利用者がインストールする。実際に動く範囲より狭く宣言すると、kohaku 側に変更が無いのに、利用者は peer を上げるか peer の警告を受けることになる。
- パッケージは peer を内部で使うだけである。kohaku のシグネチャに jsdom や ioredis の型は現れず、利用者が持つ版と型を合わせる必要が無い。二つのメジャーが出会う箇所が無い。
- `storage-redis` が ioredis にすでに適用している扱いと同じであり、公開する manifest が一つの規則に揃う。

## 結果(トレードオフ)

- 良い点: 利用者は自分の都合で peer を上げられる。kohaku のリリースがそれを強制しない。
- コスト・悪い点: 古い側のメジャーは検証されなくなる。その対応の根拠は、そのメジャーで動いていた最後の `main` と、それ以降パッケージのソースが変わっていないことだけである。範囲を広げたとき、jsdom 30 での再実行はしていない。
- コスト・悪い点: pack smoke は peer を lockfile からではなく、範囲に従ってレジストリから解決する。lockfile より新しく cooldown の外にある版を引くことがあり、上流の 1 リリースで無関係な pull request の `build` ジョブが落ちうる(2026-12-01 に ioredis の型で実際に起きた)。
- コスト・悪い点: 範囲は手書きになり、catalog に追従しない。次のメジャーが出たら意図して書き換える必要がある。
- 見直しの条件: パッケージが新しいメジャーにしかない API を使い始めたとき。または古いメジャーでだけ起きる不具合が報告されたとき。その場合は changeset を付けて、古いメジャーを範囲から外す。

## 参考

- PR #158(jsdom 31.0.1、`.changeset/jsdom-31.md`)
- `packages/storage-redis/package.json`(ioredis の前例)
- [ADR-0002](0002-update-dependencies-lockfile-only-with-cooldown.ja.md)、[ADR-0023](0023-move-to-hono-5-and-publish-a-single-major-range.ja.md)
