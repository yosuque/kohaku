# 0022. Python の Gemini アダプタは API バージョンと backend を明示固定する

- ステータス: accepted
- 日付: 2026-12-15
- 決定者: yosuque + Claude Code
- フェーズ: 実装

## コンテキストと課題

Python の Gemini アダプタ(`python/kohaku/src/kohaku/llm/adapters/gemini_native.py`)は、API バージョンを指定せずに `google-genai` のクライアントを作っていた。`HttpOptions` を作るのも `base_url` が設定されているときだけだった。そのためリクエスト URL のバージョン部分は SDK の既定値で決まっていた。google-genai 3.0 はこの既定値を `v1beta` から `v1` に変更した。

`gemini` extra の宣言は `google-genai>=1.0` で上限が無い。公開済みの `kohaku-ui[gemini]` を今インストールすると 3.x が解決され、リクエストは `/v1` に送られる。一方、TypeScript のアダプタ(`packages/llm/src/base-url.ts`)と cross-language の golden は `/v1beta` を明示している。二つの実装は wire 互換であることを前提にしている。

修正のレビューで、暗黙の入力がもう一つ見つかった。SDK は環境変数 `GOOGLE_GENAI_USE_VERTEXAI` を読む。これが `true` だとクライアントは Vertex AI の backend に切り替わり、固定した `v1beta` を Vertex AI に送っていた。google-genai 2.34.0 と 3.9.0 で再現した。

## 検討した選択肢

- **選択肢A**: SDK の既定値に依存し続ける(変更前の状態)
- **選択肢B**: API バージョンだけを固定する。`HttpOptions(api_version="v1beta")` を常に渡す
- **選択肢C**: API バージョンと backend を固定する。選択肢B に加えて、クライアントに `vertexai=False` を渡す

## 決定

採用: **選択肢C**

アダプタは `base_url` の有無に関わらず、`genai.Client` に `types.HttpOptions(api_version=GEMINI_API_VERSION, base_url=…)` と `vertexai=False` を渡す。`GEMINI_API_VERSION = "v1beta"` は `python/kohaku/src/kohaku/llm/base_url.py` に置く。base URL の正規化が取り除くバージョン部分にも同じ定数を使う。

`google-genai` の下限は `>=1.0` のままにする。1.0.0 でもこれらの引数は受け付けられ、明示的に渡していることを検証するテストは通る。

### 理由

- リクエスト URL は、Python 版が TypeScript 実装と共有すべきものの一部である。公開している extra に上限が無いので、SDK のリリースや環境変数で変わる値は lockfile では固定できない。インストールされる SDK のどの版でも値を保てるのは、アダプタで指定した場合だけである。
- 選択肢B では backend が環境に委ねられる。別のライブラリのために `GOOGLE_GENAI_USE_VERTEXAI` を設定したプロセスでは、このアダプタが対応していない backend に黙って切り替わる。バージョン部分はもう一方の backend 向けに選んだ値のままである。
- アダプタの設定項目(`api_key`、`base_url`)は Gemini Developer API のものである。Vertex AI には project、location、別種の認証情報が要るが、アダプタはどれも受け取らない。

## 結果(トレードオフ)

- 良い点: Python のアダプタは、下限から 3.x までのどの google-genai でも TypeScript と同じ `/v1beta` のパスに送る。SDK の既定値が変わっても wire は変わらない。
- 良い点: SDK に渡る `(vertexai, api_version, base_url)` の組と、Vertex の環境変数でアダプタが切り替わらないことをテストで検証している。
- コスト・悪い点: `GOOGLE_GENAI_USE_VERTEXAI=true` を設定してこのアダプタから Vertex AI に到達していた環境では、到達しなくなる。サポートしていた構成ではないが挙動の変更であり、changeset に明記した。
- コスト・悪い点: `v1` への移行は SDK の更新では起きなくなり、この定数と TypeScript の base URL の 2 か所を意図して変える作業になる。
- 見直しの条件: アダプタが使う機能が `v1` で提供され、TypeScript 側も移行するとき。または Vertex AI への対応が必要になったとき。後者は環境変数による切り替えではなく、独立した provider 設定として扱う。

## 参考

- PR #151(修正と `.changeset/python-gemini-api-version-pin.md`)、PR #155(lockfile を google-genai 3.8.0 に更新)
- [ADR-0002](0002-update-dependencies-lockfile-only-with-cooldown.ja.md) — 下限を上げるのは挙動に依存する場合に限る。今回は不要だった
- `python/kohaku/tests/llm/test_gemini_native_wire.py`
