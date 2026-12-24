---
x-title: Vercel レート制限 — 関数実行、Edge のクォータ、REST API
x-desc: Vercel のプラン別の関数 / Edge Function クォータ（Hobby は 100 GB-hr/mo、Pro は 1 TB-hr/mo）、REST API のデフォルト 1 RPS、RFC 9745 の小文字の `ratelimit-*` ヘッダー、関数実行の上限を踏まえた設計方法を説明します。
x-sidebar: Vercel レート制限
x-keywords: vercel, ratelimit, レート制限, gb-hr, serverless function, edge function, 帯域幅, デプロイ, rfc 9745
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Vercel のレート制限'
      inLanguage: 'ja'
      about: 'Vercel の関数、Edge、API のレート制限'
---

# Vercel のレート制限 — 関数実行、Edge のクォータ、REST API

Vercel は、Cloudflare や GitHub のような API レート制限が中心のベンダーとは構造が異なります。主な制約は**関数の実行枠**（メモリ × 時間 × 呼び出し回数）と**帯域幅**で、API レート制限は二次的なものです。

## プラン別の製品制限

| 制限 | Hobby（無料） | Pro | Enterprise |
| --- | --- | --- | --- |
| Serverless Function の実行量 | 100 GB-hr / 月 | 1,000 GB-hr / 月 | カスタム |
| Serverless Function のタイムアウト（デフォルト） | 10s | 60s | 900s |
| Edge Function の呼び出し回数 | 500,000 / 月 | 5,000,000 / 月 | カスタム |
| Edge Function のコードサイズ | 1 MB | 4 MB | カスタム |
| 帯域幅（Fast Data Transfer） | 100 GB / 月 | 1 TB / 月 | カスタム |
| ビルド時間（分） | 100 / 月 | 400 / 月 | カスタム |
| デプロイ（本番） | 100 / 日 | 3,000 / 日 | カスタム |
| プレビューデプロイ | 無制限 | 無制限 | 無制限 |

上の数値は、学習データの知識の時点で公開されていたプラン上限です。`vercel.com/docs/concepts/limits/overview` で確認してください。

## 「GB-hours」の考え方

Vercel の実行クォータは **GB-hours** で計測され、次のように定義されます。

```
GB-hours = (memory in GB) × (execution time in hours)
         × (number of invocations)
```

例：メモリ 1 GB に設定した関数を、平均 1 秒で 100,000 回実行する場合：

```
1 GB × (1 / 3600) hours × 100,000 invocations
= 27.78 GB-hours
```

Hobby プランの 100 GB-hours のクォータなら、このワークロードの約 3.6 倍まで実行できます。Pro プランでは 36 倍です。

## Vercel REST API

| 対象 | デフォルト | 単位 |
| --- | --- | --- |
| Vercel REST API | 1 req / sec | token |

ほとんどの Vercel REST エンドポイントはこのデフォルトを共有します。バッチ系エンドポイント（`/v13/bulk-deployments` など）は通常、より高い上限を許可します。API 自体のドキュメントは `vercel.com/docs/rest-api` にあります。

## Vercel が出力するヘッダー

Vercel の REST API は小文字の `RateLimit-*` というヘッダー名を使い、IETF ドラフト（RFC 9745）に準拠しています。

```http
ratelimit-limit: 60
ratelimit-remaining: 59
ratelimit-reset: 60
retry-after: 60
```

このリポジトリで扱うベンダーの中で最も整ったヘッダー形式です。`retry-after` は秒（整数）で、`ratelimit-*` は IETF ドラフトに正確に従います。

## 実践パターン

### 予算に合わせたメモリとタイムアウトの選び方

Hobby（100 GB-hr/mo）で、月 1M 回の呼び出しを見込む場合：

```
Memory × Time_per_invocation × 1M ≤ 100 GB-hours
```

1M 回の呼び出しと 100 GB-hr の場合：

```
Memory × Time ≤ 3.6 × 10⁻⁴ GB-hour
         = 1.3 second-GB per invocation

So a 256 MB function with 5s timeout = 1.28 GB-second,
which would exhaust budget at ~78k invocations/month.
A 128 MB function with 2s timeout = 0.256 GB-second, good
for ~390k invocations/month.
```

トレードオフは、メモリを減らすと呼び出しあたりのコストは下がる一方、メモリを多く使う処理で OOM クラッシュのリスクが高まることです。

### 「Hobby の上限超過」と「コードのエラー」を区別する

Vercel は次を返します。
- プラン上限の超過（Hobby の 100 GB-hr）は HTTP 402。
- 関数コードのエラーは HTTP 500。
- 関数のタイムアウトは HTTP 504。

この区別は重要です。コードエラーの通知はオンコール担当を呼び出し、プラン上限超過の通知は請求 / グロースチームに送るべきです。

### Edge Functions と Serverless Functions

この 2 つは**別々のクォータ**です。Hobby のプロジェクトには次の枠があります。
- Serverless Functions（Node.js / Python / Go など）に 100 GB-hr/mo
- Edge Functions（V8 isolates）に 500,000 回/mo の呼び出し

Edge Functions は呼び出しあたりのコストが低い一方、コードサイズは 1MB が厳格な上限で、ランタイムモデルも異なります。リクエスト時のミドルウェア（認証、ルーティング、A/B テストの割り当て）には Edge Functions を、計算負荷の高い処理（画像処理、PDF 生成）には Serverless Functions を使います。

## この記事で扱わないこと

- Vercel の DDoS 防御（別の層です）。
- ビルドイメージのキャッシュ上限。
- ログ保持のクォータ。

これらは別のトピックです。Vercel のドキュメントを参照してください。

## 出典

- 制限の概要（関数 / Edge / 帯域幅 / ビルド / デプロイ）：<https://vercel.com/docs/concepts/limits/overview>
- REST API：<https://vercel.com/docs/rest-api>
- 料金：<https://vercel.com/pricing>
- Vercel Edge Functions のランタイム：<https://vercel.com/docs/functions/edge-functions>
- Serverless Functions：<https://vercel.com/docs/functions/serverless-functions>
