---
x-title: Tencent Cloud API 3.0 レート制限 — デフォルト 20 QPS と X-RateLimit-* ヘッダー
x-desc: Tencent Cloud API 3.0 のユーザー単位のデフォルト 20 QPS、`X-RateLimit-Limit / Remaining / Window` ヘッダー（中国のクラウド事業者の中で IETF の `RateLimit-*` ドラフトに最も近い形式）、クォータをプログラムから参照する `DescribeApiRateLimit` を説明します。
x-sidebar: Tencent Cloud レート制限
x-keywords: tencent, ratelimit, レート制限, qps, cloud api 3.0, x-ratelimit-limit, x-ratelimit-remaining, describleapiratelimit
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Tencent Cloud API 3.0 のレート制限'
      inLanguage: 'ja'
      about: 'Tencent Cloud API 3.0 のレート制限とレスポンスヘッダー'
---

# Tencent Cloud API 3.0 のレート制限

Tencent Cloud の Cloud API 3.0 は、「デフォルト 20 QPS + 標準的な `X-RateLimit-*` ヘッダー」という方式です。中国のクラウド事業者の中では、**IETF の `RateLimit-*` ドラフトに最も近い**形式です。Aliyun よりクライアントコードが簡潔で、Cloudflare より標準化されています。

## デフォルトのグローバル制限

| 項目 | 値 | 適用範囲 |
| --- | --- | --- |
| デフォルト QPS | **20** | ユーザーごと、API ごと |
| ウィンドウ | 1 秒 | スライディング |
| アカウント全体の合計 | 1,000 QPS | 全 API の合算（標準的な値） |

20 QPS は、Aliyun の 100 QPS より厳しい値です。100 や 200 のような楽観的な値ではなく、**デフォルトは 20 と想定してください**。

## 製品固有の制限（CI による検証待ち）

| 製品 | デフォルト制限 | 備考 |
| --- | --- | --- |
| CVM（Cloud Virtual Machine） | 通常 50〜100 QPS | インスタンス / リージョンにより異なります |
| CDB（Cloud Database） | 通常 50 QPS | 書き込み操作はより低めです |
| COS（Object Storage） | より高い | 独立した SDK 経路です |
| CDN | エンドポイントにより異なる | リフレッシュ / プリフェッチには 1 日の上限があります |
| VPC | 通常 50 QPS | |

具体的な数値は、`data/tencent.yaml` と `DescribeApiRateLimit` を突き合わせて検証する必要があります。

## レスポンスヘッダー（IETF の `RateLimit-*` ドラフトに最も近い）

Tencent Cloud API は、ほとんどのエンドポイントで次を返します。

```http
X-RateLimit-Limit: 20
X-RateLimit-Remaining: 18
X-RateLimit-Window: 1
Retry-After: 1
```

- `X-RateLimit-Limit` — 現在のウィンドウの上限（20）
- `X-RateLimit-Remaining` — ウィンドウ内の残り呼び出し回数
- `X-RateLimit-Window` — ウィンドウの長さ（秒）
- `Retry-After` — バックオフする秒数（429 のときのみ）

命名は RFC 9745 の `RateLimit-Limit / Remaining / Reset` とほぼ同じで、`X-` プレフィックスが付くだけです。

## `DescribeApiRateLimit`：クォータをプログラムから参照する

Tencent Cloud は、API ごとの**アカウントの実際のクォータ設定を読み取る** `DescribeApiRateLimit` を提供しています。次の用途に便利です。

- 公開前：利用するすべての API を照会し、実際の上限を確認する（デフォルトの 20 と想定しない）
- 監視：`DescribeApiRateLimit` を定期的に実行し、アカウントレベルと API レベルのクォータを追跡する

```sh
tccli cam DescribeApiRateLimit \
  --ApiName "DescribeInstances"
```

レスポンス例：

```json
{
  "ApiName": "DescribeInstances",
  "MaxRequestNum": 20,
  "Strategy": "RegionLevel",
  "WindowSeconds": 1
}
```

## クライアント実装の注意点

```python
import time
import requests

def call_tencent(url, headers, max_retries=5):
    for attempt in range(max_retries):
        response = requests.get(url, headers=headers)
        if response.status_code != 429:
            return response
        retry_after = int(response.headers.get("Retry-After", "1"))
        # Tencent Cloud's Retry-After is integer seconds
        time.sleep(retry_after)
    raise RateLimitExceeded()
```

注意点は 3 つです。

1. **`Retry-After` は整数秒です**。HTTP-date 文字列ではありません。
2. **ウィンドウは 1 秒です。** 通常は、リクエストが 1 回失敗したら 1 秒スリープすれば十分です。Tencent では指数バックオフは不要で、単純な sleep + 再試行で動作します。
3. **残量の管理には `X-RateLimit-Remaining` を使います。** クォータを探るために再試行を繰り返さないでください。失敗したリクエストもクォータを 1 消費します。

## Aliyun / Cloudflare / GitHub との主な違い

| 項目 | Cloudflare | GitHub | Aliyun | Tencent |
| --- | --- | --- | --- | --- |
| デフォルト QPS | 1200/5min | 5000/hr | 100/sec | **20/sec** |
| HTTP ステータス | 429 | 429 | 400/403 | 429 |
| エラーの詳細 | `Retry-After` | `X-RateLimit-*` | `Code` フィールド | `X-RateLimit-*` |
| ヘッダー形式 | 独自 | ドラフトに完全準拠 | なし | **ドラフトに最も近い** |

## 参考リンク

- API レート制限の一般ドキュメント：<https://cloud.tencent.com/document/product/301/30495>
- `DescribeApiRateLimit`：<https://cloud.tencent.com/document/api/306/7234>

具体的な数値は、CI スクレイパーで `data/tencent.yaml` に書き込む必要があります。

## 出典

- Cloud API 3.0 の一般的なレート制限ドキュメント：<https://cloud.tencent.com/document/product/301/30495>
- `DescribeApiRateLimit` API リファレンス：<https://cloud.tencent.com/document/api/306/7234>
- 製品ごとのレート制限（各製品の API ドキュメントの「API Call Limits」または「Usage Limits」を参照してください。Tencent Cloud のドキュメントでは通常、调用限制 / 使用限制 という見出しです）：
  - CVM：<https://cloud.tencent.com/document/product/213>
  - CDB：<https://cloud.tencent.com/document/product/236>
  - COS：<https://cloud.tencent.com/document/product/436>
  - VPC：<https://cloud.tencent.com/document/product/215>
