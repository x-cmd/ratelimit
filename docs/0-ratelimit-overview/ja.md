---
x-title: x-cmd/ratelimit — 概要
x-desc: Cloudflare、Aliyun、Tencent Cloud、GitHub、Vercel、BandwagonHost の API レート制限とクォータ上限のリファレンスです。データの利用方法、YAML スキーマの読み方、ベンダー別記事の構成を説明します。**特定のプロジェクトに依存せず、検証状況は明記しています。**
x-sidebar: x-cmd/ratelimit 概要
x-keywords: ratelimit, レート制限, API クォータ, qps, rpm, x-cmd/ratelimit, ベンダー API, GitHub レート制限, Cloudflare レート制限
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'x-cmd/ratelimit — ベンダー API のレート制限'
      inLanguage: 'ja'
      about: 'ベンダー API レート制限リファレンス'
---

# x-cmd/ratelimit — 概要

チームがよく利用するサービスの API レート制限とクォータ上限をまとめたリファレンスです。レート制限の仕組みはすでに理解していて、パラメータだけを知りたいエンジニア向けに作られています。詳しくはベンダー別の記事を参照するか、機械可読版の `data/<vendor>.yaml` を直接参照してください。

このページは 1 ページにまとめた要約です。以降の記事では、データが*どのように*構造化されているか、各ベンダーのレート制限が*どのようなもの*か、クライアントコードでレート制限を*どう*処理するか（バックオフ、ヘッダー解析、フォールバック戦略）を詳しく説明します。

## このリポジトリについて

- **エンジニア向けのクイックリファレンスです。** 「Cloudflare のユーザー単位の API クォータ」や「GitHub の二次レート制限の発動条件」を調べるためのものです。構造化データは `data/<vendor>.yaml` に、ベンダー別の記事は `docs/` にあります。
- **上流から更新できます。** 各 YAML には `verified` フラグと `docs_source` URL があります。今後追加するワークフロージョブが公式ドキュメントを定期的に再取得して YAML との差分を確認し、上流の数値が変わった場合は PR を作成する予定です。
- **デュアルライセンスです。** コード、文章、スクリプトは Apache 2.0（`LICENSE`）です。`data/` 配下のデータ表は CC-BY-4.0（`LICENSE-data`）で、帰属表示が必須、商用利用が可能です。

## 対象ベンダー

| ベンダー | 対象範囲 | ステータス | 記事 |
| --- | --- | --- | --- |
| **GitHub** | REST + GraphQL + Actions + 二次制限 + **5 つのダウンロード戦略（release / HTML / archive / raw / CDN）** | 検証済み 2024-11 | [`2-github`](./2-github.en.md) |
| Cloudflare | REST API + 製品ごとの HTTP 上限 | 未検証 | [`3-cloudflare`](./3-cloudflare.en.md) |
| 阿里云（Aliyun） | OpenAPI の製品ごとの QPS | 未検証 | [`4-aliyun`](./4-aliyun.en.md) |
| 腾讯云（Tencent Cloud） | Cloud API 3.0 | 未検証 | [`5-tencent`](./5-tencent.en.md) |
| Vercel | Function / Edge + REST API | 未検証 | [`6-vercel`](./6-vercel.en.md) |
| BandwagonHost | VPS レベルの上限 | 未検証 | [`7-bandwagonhost`](./7-bandwagonhost.en.md) |
| ベンダー共通 | HTTP のレート制限ヘッダー、バックオフ | n/a | [`1-rate-limit-headers-cheatsheet`](./1-rate-limit-headers-cheatsheet.en.md) |

## 利用方法

### YAML を直接参照する

YAML のデータが信頼できる唯一の情報源です。

```sh
# Cloudflare per-user REST API quota
yq '.plans[].api_rate_limit' data/cloudflare.yaml

# GitHub REST authenticated quota
yq '.plans[] | select(.name == "Authenticated via PAT (REST)") | .api_rate_limit' data/github.yaml

# All vendors' header conventions at a glance
yq '.header_conventions' data/*.yaml
```

`yq` があると便利ですが必須ではありません。YAML は Python、Ruby、`awk` でも問題なく解析できます。

### ベンダー別の詳細記事

ベンダーごとに、固有の実践パターン（ヘッダーの意味、エラーコードの規則、注意点）を扱う記事があります。

- [`2-github`](./2-github.en.md) — REST + GraphQL + Actions + Search + 二次レート制限、ヘッダーの意味。
- [`3-cloudflare`](./3-cloudflare.en.md) — REST のクォータ、`cf-mitigated` と 429 の違い。
- [`4-aliyun`](./4-aliyun.en.md) — Open API のユーザー単位の QPS、`Throttling.*` エラーコード体系。
- [`5-tencent`](./5-tencent.en.md) — Cloud API 3.0、`X-RateLimit-*` ヘッダー、`DescribeApiRateLimit`。
- [`6-vercel`](./6-vercel.en.md) — Function / Edge Function のクォータ、REST API のデフォルト 1 RPS、RFC 9745 ヘッダー。
- [`7-bandwagonhost`](./7-bandwagonhost.en.md) — VPS のポート 25 ブロック、帯域幅の上限、接続数の制限。
- [`1-rate-limit-headers-cheatsheet`](./1-rate-limit-headers-cheatsheet.en.md) — 各ベンダーの HTTP レート制限ヘッダーの規則と、ベンダー別記事への相互参照。

## 検証状況

CI スクレイパーが完成するまで、すべての YAML に `verified` フラグを付けています。`github.yaml` は検証済み（2024-11）です。それ以外は `verified: false` で、最初のスクレイパー実行を待っています。フラグを切り替える前に、チームが手作業で照合します。

## 次に読むもの

- [`RATELIMIT-RESEARCH.md`](../../RATELIMIT-RESEARCH.md) — 作業メモです。チームが検証済みの項目と未対応の項目も記載しています。
- [`SKILL.md`](../../SKILL.md) — AI エージェント向けのレシピです。
- [`CONTRIBUTING.md`](../../CONTRIBUTING.md) — 新しいベンダーの追加や既存エントリの修正に貢献する方法です。

## 出典

この記事は、記事 1〜7 のそれぞれに記載したベンダー別の出典を参照しています。ベンダー共通の標準は次のとおりです。

- IETF RFC 9745（RateLimit-* ヘッダーのドラフト、2024 年に確定）：<https://datatracker.ietf.org/doc/rfc9745/>
- RFC 6585（Retry-After の起源）：<https://datatracker.ietf.org/doc/html/rfc6585>
