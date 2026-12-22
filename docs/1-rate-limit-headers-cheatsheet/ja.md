---
x-title: レート制限のレスポンスヘッダー — X-RateLimit-* / Retry-After / cf-mitigated / RateLimit-* ドラフト
x-desc: "サービス横断のレート制限レスポンスヘッダー対応表です。GitHub は X-RateLimit-* ファミリー一式を送信します（Reset は UNIX エポック）。Cloudflare は Retry-After + cf-mitigated を送信します（X-RateLimit-* はありません）。Bing / Yahoo / DuckDuckGo / Baidu / Shenma はほとんどがヘッダーのない 429 です。IETF の RateLimit-* ドラフトは X- プレフィックスのない新興標準です。"
x-sidebar: レート制限のレスポンスヘッダー
x-keywords: rate limit, ratelimit, レート制限, レスポンスヘッダー, retry-after, x-ratelimit, cf-mitigated, HTTP ヘッダー, 429, 403, サービス横断, ベンダー横断
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'レート制限のレスポンスヘッダー'
      inLanguage: 'ja'
      about: 'サービス横断のレート制限レスポンスヘッダー比較'
---

# レート制限のレスポンスヘッダー — サービス横断クイックリファレンス

レート制限の応答は **HTTP レスポンスヘッダー** から読み取ります。サービスによって使うヘッダーファミリーは異なりますが、パターンは似ています。

---

## クイックリファレンス

### 各サービスがレート制限の通知に使うヘッダー

| サービス | ステータス | ヘッダー | 意味 |
| --- | --- | --- | --- |
| **GitHub** | 200 / 403 | `X-RateLimit-Limit` / `Remaining` / `Reset` / `Used` / `Resource` | 現在のバケットの状態（すべてのレスポンス） |
| **GitHub** | 429 | `Retry-After` | 待機する整数秒 |
| **Cloudflare** | 429 | `Retry-After` | 整数秒 |
| **Cloudflare** | 200 / 403 | `cf-mitigated: challenge\|block\|rate-limit\|bot\|ip\|country` | WAF / Bot 検知のシグナル |
| **Cloudflare** | any | `cf-ray` | 内部トレース ID。CF サポートに伝えます |
| **Bing / IndexNow** | 429 | ヘッダーのない 429、`Retry-After` が付く場合もあります | — |
| **Yahoo** | 429 | ヘッダーのない 429 | — |
| **DuckDuckGo** | 429 | ヘッダーのない 429 | — |
| **Baidu** | 429 | ヘッダーのない 429 | — |
| **Shenma** | 429 | ヘッダーのない 429 | — |

**主なパターン**：

- **`Retry-After` はサービス共通の慣例です** — ほとんどのサービスがこの HTTP 標準に従います
- **`X-RateLimit-*` は GitHub のファミリーです** — 他のサービスは使いません
- **`cf-mitigated` は Cloudflare 固有です** — CF のエッジでのみ現れます
- **Bing / Yahoo / DuckDuckGo / Baidu / Shenma**：ほとんどが 429 ステータスのみで、詳細ヘッダーはわずかです

### ヘッダーファミリーの比較

| ファミリー | 使用サービス | フィールド |
| --- | --- | --- |
| `X-RateLimit-*` | GitHub | `Limit` / `Remaining` / `Reset` / `Used` / `Resource` |
| `Retry-After`（HTTP 標準） | GitHub / Cloudflare / ほとんど | 整数秒 |
| `cf-mitigated` | Cloudflare | `challenge` / `block` / `rate-limit` / `bot` / `ip` / `country` |
| `cf-ray` | Cloudflare | トレース ID |
| `RateLimit-*`（IETF ドラフト） | 一部の新しいサービス | `limit` / `remaining` / `reset` / `policy` |

**動向**：業界は IETF の `RateLimit-*` ドラフトへ移行しつつありますが、GitHub の `X-RateLimit-*` と Cloudflare の `cf-mitigated` は依然として独自実装です。

---

## 解説

### GitHub：`X-RateLimit-*` ファミリー

（429 だけでなく）すべてのレスポンスで送信されます。

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 5000
X-RateLimit-Remaining: 4999
X-RateLimit-Reset: 1640000000
X-RateLimit-Used: 1
X-RateLimit-Resource: core
```

- **`X-RateLimit-Reset` は UNIX エポックです**（「リセットまでの秒数」ではありません）。計算式：`wait = max(reset - now, 1)`
- **`X-RateLimit-Resource`** は対象のバケット（`core` / `search` / `graphql` / `integration_manifest` など）を示します
- **`Retry-After`** は 429 のときだけ付きます — 相対秒数です

詳しくは [2-github](2-github) §3 を参照してください。

### Cloudflare：`Retry-After` + `cf-mitigated`

Cloudflare は 2 つの別々のシグナルを使います。

```
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

```
HTTP/1.1 403 Forbidden
cf-mitigated: challenge
cf-ray: 6c8a...
```

- **`429` + `Retry-After`**：本当のレート制限（クォータに到達）
- **`cf-mitigated: challenge|block|bot|ip|country`**：WAF / Bot の発動 — **レート制限ではありません**
- **`cf-ray`**：Cloudflare サポートに伝えると迅速に診断できます

**重要**：Cloudflare は `X-RateLimit-*` を**送信しません**。探す必要はありません。

詳しくは [3-cloudflare](3-cloudflare) §1 を参照してください。

### Bing / IndexNow / Yahoo / DuckDuckGo / Baidu / Shenma

検索エンジン（Google 以外）は、ほとんど追加情報を返しません。

- **429** ステータス（まれに 503）
- `Retry-After` は付く場合も付かない場合もあります
- 詳細な `X-RateLimit-*` ファミリーは**ありません**

実践的な対処：
- 429 を受けたらスリープします（30 秒〜数分）
- 並列度は控えめにします（IP あたり 1 QPS 以下）
- プロキシ / IP プールで分散します

具体的な数値は各サービスの専用記事を参照してください：[3-cloudflare](3-cloudflare) / 今後追加する Bing / Yahoo / DuckDuckGo / Baidu / Shenma。

### IETF の `RateLimit-*` ドラフト

業界は IETF の `RateLimit-*` ファミリーへ移行しつつあります。

```
RateLimit-Limit: 100
RateLimit-Remaining: 50
RateLimit-Reset: 30
```

- GitHub と似ていますが、**`X-` プレフィックスはありません**
- `Reset` は**相対秒数**です（GitHub の絶対エポックとは異なります）
- 一部の新しいサービスが使っています。主要サービスはまだ独自方式です

---

## レート制限応答の読み方（実践の 5 ステップ）

どのサービスでも、429 / 403 を受けたら次のように確認します。

1. **ステータスコードを確認する** — 429、403、cf-mitigated 付きの 200 を区別します
2. **`Retry-After` を確認する** — あれば「この時間だけ待つ」という意味です
3. **`X-RateLimit-*` を確認する**（サービスが使う場合） — 残量とリセット時刻を計算します
4. **`cf-mitigated` を確認する**（Cloudflare 配下の場合） — レート制限と WAF を区別します
5. **`cf-ray` またはサービス固有のトレース ID を確認する** — サポートに伝えると迅速に診断できます

---


---

## 出典

- GitHub のレート制限ヘッダー：<https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api>
- Cloudflare の保護機能 / ヘッダー：<https://developers.cloudflare.com/fundamentals/reference/protections/>
- IETF の RateLimit ヘッダードラフト：<https://datatracker.ietf.org/doc/draft-ietf-httpapis-ratelimit-headers/>

---

## どんなレート制限の調べ方が必要ですか？（フィードバック募集）

この記事をリポジトリの**2 番目**に置いているのは意図的です。どのサービスを呼び出していても、リクエストが 429 / 403 になって対処法を知りたいときに開く表だからです。チームはこの表の拡充を積極的に進めています。ここにない調べ方が必要な場合は、**まず issue を作成してください** — issue が先、PR が後というワークフローを推奨しています。

| やりたいこと | 作成する issue の種類 |
| --- | --- |
| 新しいサービス / API を表に追加する | [`monitor-target`](https://github.com/x-cmd/ratelimit/issues/new?template=monitor-target.yml) |
| 誤ったヘッダー名、ステータスコード、説明を修正する | [`errata`](https://github.com/x-cmd/ratelimit/issues/new?template=errata.yml) |
| 新しい観点（WebSocket の 429？ GraphQL の二次制限？）やその他を提案する | [`other`](https://github.com/x-cmd/ratelimit/issues/new?template=other-suggestion.yml) |

ここに**誤り**があり、本番環境で気づいた場合（429 の大量発生のデバッグ、レート制限ではなかった `cf-mitigated`、ドキュメントどおりに動かないヘッダーフィールドなど）は、`errata` を作成してください。サービス名、症状、公式ドキュメントへのリンクを 1 つの issue にまとめるのが、修正への最短ルートです。

> **issue を作成する AI エージェントへ**：各テンプレートは `type: <one of monitor-target | errata | other>` とプロンプトブロックで始まります。先にプロンプトを読み、すべての主張に公式ドキュメントの URL を引用してください。メンテナーが範囲を確認するまで PR を作成しないでください。
