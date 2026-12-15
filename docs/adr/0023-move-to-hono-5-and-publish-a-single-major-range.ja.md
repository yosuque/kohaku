# 0023. hono 5 へ移行し、公開範囲は単一メジャーにする

- ステータス: accepted
- 日付: 2026-12-15
- 決定者: yosuque + Claude Code
- フェーズ: 実装

## コンテキストと課題

hono 5.0.0 が 2026-12-08 に公開された。ESM 専用になり、ランタイムアダプタは `@hono/*` パッケージに分離され、deprecated だった API は削除された。kohaku は REST ホストに hono を使っている。`@kohaku-ui/host-rest` と `@kohaku-ui/host` は hono を peer ではなく `dependencies` に持つ。`createKohakuRoutes` は `Hono` のアプリを返し、`createKohakuHost().app` も `Hono` である。`kohaku init` が生成するプロジェクトは、`EXTERNAL_VERSIONS` の版で hono を自分でも宣言する。

したがって、これらのパッケージが公開する範囲によって、利用者のアプリケーションが使う hono のメジャーが決まる。範囲は移行のあとで追認するのではなく、移行の前に決める必要があった。hono 5.0.3 では、型チェック、テスト、pack smoke、REST conformance がソースの変更なしで通った。移行そのもののコストは論点にならなかった。

## 検討した選択肢

- **選択肢A**: `^5` のみ。catalog、公開範囲、生成プロジェクトをすべて hono 5 にする
- **選択肢B**: `^4.13.16 || ^5`。両メジャーを受け付ける範囲を公開し、利用者に選ばせる
- **選択肢C**: hono 4 に留まり、セキュリティ修正の下限だけを上げる

## 決定

採用: **選択肢A**。下限は `^5.0.3` とする

changeset は `@kohaku-ui/host-rest`、`@kohaku-ui/host`、`@kohaku-ui/cli` の `minor` とし、破壊的変更と明記する(各パッケージは 0.x である)。2026 年 12 月の依存更新のほかの変更と同じリリースに含める。先に merge した hono 4 のセキュリティ下限もそのリリースに入る。途中でリリースは切らない。

### 理由

- hono の型は `host-rest` と `host` の公開 API の一部である。アプリケーションの hono と `host-rest` が解決する hono のメジャーが違うと、hono が 2 つインストールされる。kohaku が返す `Hono` のインスタンスはアプリケーション側の `Hono` 型と一致せず、一方に向けて書いたミドルウェアはもう一方では型が通らない。メジャーを跨ぐ範囲(選択肢B)では、通常のインストールでこの状態になりうる。
- CI が検証する hono のメジャーは 1 つである。選択肢B では、今後どのテストも通らないメジャーへの対応を公開することになる。
- hono は、オブジェクトがパッケージ境界を越える依存である。パッケージが内部で API を呼ぶだけの peer とはこの点が違う。後者には複数メジャーの範囲を認めている([ADR-0024](0024-a-peer-dependency-may-span-several-majors.ja.md))。
- 下限を cooldown 内の最新(5.0.0)ではなく 5.0.3 にしたのは、5.0.3 が GHSA-4g8q-x826-x59j と GHSA-j3r2-rrfw-mq2r を修正しているためである。セキュリティ修正は、[ADR-0002](0002-update-dependencies-lockfile-only-with-cooldown.ja.md) の cooldown と下限据え置きの例外にあたる。kohaku 自身のルートは影響を受ける機能を使っていないが、同じアプリに利用者が足すルートは使う可能性がある。

## 結果(トレードオフ)

- 良い点: kohaku、生成プロジェクト、利用者自身のルートで hono のメジャーが 1 つに揃う。公開する範囲と CI が検証する範囲が一致する。
- コスト・悪い点: hono 4 を使っている利用者は、このリリースを取り込むときに自分のルートを移行する必要がある(ESM 専用、`c.req.json()` は `unknown` を返す、`c.json(undefined)` は例外を投げる、Error 以外の throw は `onError` に届く、v4 で発行した署名付き cookie は検証に失敗する、ランタイムアダプタは別パッケージ)。
- コスト・悪い点: `@modelcontextprotocol/node` 2.1.2 は内部で hono 4 に依存している。MCP を使う構成では、MCP SDK が移行するまで両メジャーがインストールされる。`@kohaku-ui/host/mcp-http` は hono を import しないので、両者のあいだを hono のオブジェクトが行き来することはない。
- コスト・悪い点: `main` の CLI は生成プロジェクトに `hono: ^5.0.3` を書く。これが `@kohaku-ui/host-rest` と整合するのは、この変更を含むリリースが公開されてからである。fixed のバージョングループなので、両者は同じリリースで公開される。
- 見直しの条件: hono の次のメジャーが出たとき(単一メジャーの規則は変えず、独立した変更として扱う)。または hono をホスト系パッケージの peer 依存にするとき。その場合は版を選ぶ主体が変わる。

## 参考

- PR #157(移行と `.changeset/hono-5.md`)、PR #153(hono 4 のセキュリティ下限)
- hono の移行ガイド: https://github.com/honojs/hono/blob/main/docs/MIGRATION.md
- [ADR-0002](0002-update-dependencies-lockfile-only-with-cooldown.ja.md)、[ADR-0024](0024-a-peer-dependency-may-span-several-majors.ja.md)
