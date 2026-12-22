---
x-title: Cloudflare レート制限 — token あたり 1200/5min + ステータス × cf-mitigated 対応表
x-desc: Cloudflare のレート制限：REST API は token あたり 1200/5min + 製品ごとの HTTP 上限（Workers/KV/R2/D1）。（ステータスコード, cf-mitigated ヘッダー）の組み合わせの読み方：429 + Retry-After = レート制限、403 + cf-mitigated = WAF / Bot によるブロック。
x-sidebar: Cloudflare レート制限
x-keywords: cloudflare, rate limit, ratelimit, レート制限, qps, API クォータ, workers, free tier, cf-mitigated, retry-after, 429, 403
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Cloudflare のレート制限'
      inLanguage: 'ja'
      about: 'Cloudflare の API と製品ごとのレート制限'
---

# Cloudflare のレート制限 — クイックリファレンス（ステータスコード + cf-mitigated）

---

## 1. REST API クォータ

| プラン | クォータ |
| --- | --- |
| Free | 1200 req / 5 min / API token |
| Pro | 1200 req / 5 min / API token |
| Business | 1200 req / 5 min / API token |
| Enterprise | カスタム |

**単位は Cloudflare アカウントではなく API token です**：

- **API token** は [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens) で作成するもので、ほとんどのスクリプトや curl 呼び出しはこれを使います。token ごとにスコープを設定でき（例：「これは DNS の読み取りのみ、あれは Workers の書き込み」）、個別に失効させることも、読み取り専用にすることもできます。
- 1 つの token につき独立したクォータが 1 つあります。token が 2 つならクォータプールも 2 つです。
- CI ジョブごとに専用の token を割り当ててください。暴走したジョブが全体を止めることがなくなります。
- Global API Key（2024 年より前の連携で使われるレガシー方式）は 1 つの共有キーです。古い CI が 429 になるのはこのためです。

出典：[developers.cloudflare.com/fundamentals/api/reference/limits/](https://developers.cloudflare.com/fundamentals/api/reference/limits/)

---

## 2. 製品ごとの HTTP 上限（REST API クォータとは別）

| 製品 | Free | Pro | Business |
| --- | --- | --- | --- |
| HTTP リクエスト / zone / 日 | 100K | 10M / mo | 100M / mo |
| Workers リクエスト / 日 | 100K | 1M / mo | 20M / mo |
| Pages リクエスト | 無制限（帯域幅の上限あり） | 無制限（帯域幅の上限あり） | 無制限（帯域幅の上限あり） |
| KV 読み取り / 日 | 100K | 10M | 100M |
| KV 書き込み / 日 | 1K | 1M | 10M |
| KV 削除 / 日 | 1K | 1M | 10M |
| R2 操作 / 月 | 10M (Class A) | 50M | カスタム |
| D1 読み取り / 日 | 5M | 5B rows / mo | カスタム |

Workers / KV / R2 / D1 は製品ごとのカウンターで、REST API クォータとは**別**です。Workers を使い切っても API クォータには影響しません。Enterprise はすべてカスタムなので、営業に相談してください。

出典：[Workers](https://developers.cloudflare.com/workers/platform/limits/) · [KV](https://developers.cloudflare.com/kv/platform/limits/) · [R2](https://developers.cloudflare.com/r2/platform/limits/) · [D1](https://developers.cloudflare.com/d1/platform/limits/)

---

## 3. 主なレスポンスヘッダー

| ヘッダー | 意味 | 付くタイミング |
| --- | --- | --- |
| `Retry-After` | 整数秒。再試行までこの時間だけ待ちます | 429 のとき |
| `cf-mitigated` | セクション 5 を参照 | 各種の WAF / クォータの状況 |
| `cf-ray` | CF の内部トレース ID。CF サポートへの問い合わせ時に伝えます | 任意のエラー時 |
| `cf-cache-status` | キャッシュのヒット / ミス | すべてのレスポンス |

Cloudflare は、GitHub のような `X-RateLimit-*` / `X-RateLimit-Reset` を**出力しません**。**信頼できるレート制限のシグナルは 429 + `Retry-After` だけです**。

サービス横断の比較は [1-rate-limit-headers-cheatsheet](1-rate-limit-headers-cheatsheet) §1 を参照してください。

---

## 4. クライアント側の処理

```python
import time
import random

def call_cloudflare(url, token, max_retries=5):
    for attempt in range(max_retries):
        r = requests.get(url, headers={"Authorization": f"Bearer {token}"})

        if r.status_code == 429:
            # Rate limit — honor Retry-After, back off
            wait = int(r.headers.get("Retry-After", "60"))
            time.sleep(wait + random.uniform(0, 5))
            continue

        if "cf-mitigated" in r.headers:
            # WAF / Bot — don't auto-retry; change pattern or IP
            raise AbuseDetected(r.headers["cf-mitigated"])

        return r

    raise RateLimitExceeded()
```

ポイント：

1. **`429`：`Retry-After` を厳守する** — その時間より前に再試行しないでください。
2. **`cf-mitigated` が付く場合は自動再試行しない** — WAF はパターンマッチングなので、同じパターンは同じくブロックされます。
3. **`429`：ジッター付きの指数バックオフを使う** — サンダリングハードを避けるためです。
4. **複数 token で CI を分離する** — 各 token は独立したクォータプールです。
5. **`cf-mitigated` の割合を監視する** — 急増は、クォータの問題ではなく、クライアントのパターンか IP レピュテーションの変化を意味します。

---

## 5. status × cf-mitigated — レスポンスの読み方

| HTTP ステータス | `cf-mitigated` | 意味 | 対処 |
| --- | --- | --- | --- |
| `429` | （なし） | **REST API クォータ**（1200/5min/token） | 速度を落とす + `Retry-After` |
| `429` | `rate-limit` | **zone レベルのレート制限ルール** | 速度を落とす + `Retry-After` |
| `403` | `challenge` | **WAF のチャレンジ** | 解く / パターンを変える |
| `403` | `block` | **WAF の直接ブロック** | 間隔 + UA / IP を変える |
| `403` | `bot` | **Bot Management が発動** | `block` と同じ |
| `403` | `ip` | **IP ベースのルール** | IP を切り替える |
| `403` | `country` | **国ベースのルール** | IP を切り替える |
| `200` | `challenge` | **JS チャレンジページ**（HTML） | ヘッドレスブラウザで JS を実行 |

**各レスポンスの意味**：

- **`429` +（なし）** — 本当に REST API クォータに到達しています。詳しい対処はセクション 4 を参照してください。
- **`429` + `rate-limit`** — アカウントのクォータではなく、zone レベルのレート制限ルールです。
- **`403` + `challenge`** — WAF のチャレンジ（CAPTCHA / JS）です。解くか、クライアントのパターンを変えます。
- **`403` + `block`** — WAF の直接ブロックで、回復手段はありません。パターンか IP を変える必要があります。
- **`403` + `bot`** — Bot Management（Cloudflare のボット対策製品で、WAF より厳格です）が発動しています（Enterprise または Super Bot Fight Mode が必要です）。
- **`403` + `ip` / `country`** — IP / 国のルールが発動しています。IP や出口を切り替えてください。
- **`200` + `challenge`** — Bot Management の JS チャレンジページ（JS を埋め込んだ HTML）です。ヘッドレスブラウザは実行できますが、`curl` / `requests` はできません。

**Cloudflare がブロックする理由**：Cloudflare はあなたを狙い撃ちしているわけではありません。**Cloudflare は、顧客（Cloudflare を利用する Web サイト）を不審なトラフィックから守っています。** サイトの顧客は、まさに「本物の人間だけ」にサイトを提供するために料金を払っています。WAF / Bot Management はその価値を守るものです。あなた（呼び出し側クライアント）がブロックされるのは、クライアントのパターンが、Cloudflare がサイト顧客のために設置した保護層に引っかかったためです。これを理解すると、「速度を落とす + UA を変える + IP を変える」は回避策ではなく、Cloudflare がそうするように促す設計だと分かります。

**発動条件**（ヒューリスティックです。CF は正確なしきい値を公開していません）：

- **User-Agent** — `python-requests/2.31.0` や `curl/8.4.0` などは、そのまま自動化のシグナルになります。実際のブラウザは `Mozilla/5.0 ...` を送ります。
- **リクエスト間隔** — 人間らしい揺らぎのない、正確な 1 秒間隔。
- **IP あたりの QPS** — 同じエンドポイントへの高い QPS の継続。
- **ヘッドレスブラウザのフィンガープリント** — プラグインやフォントの欠落、不自然な canvas / WebGL。
- **IP レピュテーション** — データセンターの IP、Tor の出口、悪い履歴のあるレジデンシャルプロキシ。

**`challenge` と `block` の違い**：

- **`challenge`** — Cloudflare が CAPTCHA や JS チャレンジを出します。**通常は解けば続行できます。**
- **`block`** — Cloudflare が直接ブロックし、回復手段はありません。**クライアントのパターンか IP を変える必要があります。**

**JS チャレンジページ**：Cloudflare は、一見普通で JS チャレンジが埋め込まれた HTML を `200 OK` で返します。クライアントはその JS を実行して Cookie（`cf_clearance`）を計算する必要があり、この Cookie があれば以降のリクエストが通ります。ヘッドレスブラウザ（puppeteer / playwright）は JS エンジンを内蔵しているため実行できます。`curl` / `requests` には JS エンジンがないため、そのままでは実行できません。`cloudscraper` / `undetected-chromedriver` を使うか、諦めてください。

---
