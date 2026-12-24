---
x-title: Aliyun OpenAPI レート制限 — デフォルト 100 QPS と Throttling エラーコード
x-desc: Aliyun OpenAPI のユーザー単位のデフォルト 100 QPS レート制限、製品固有のより低い上限（ECS/RAM/CDN）、RFC 6585 に準拠しないエラーコード `Throttling.User / Throttling.Api / Throttling.CloudBox`、クライアント実装の注意点を説明します。
x-sidebar: Aliyun レート制限
x-keywords: aliyun, ratelimit, レート制限, qps, openapi, throttling, エラーコード, ecs, ram, cdn
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Aliyun OpenAPI のレート制限'
      inLanguage: 'ja'
      about: 'Aliyun OpenAPI の製品ごとのレート制限とエラーコード'
---

# Aliyun OpenAPI のレート制限

Aliyun のレート制限は、Cloudflare や GitHub と 1 つの重要な点で異なります。**標準の RFC 6585 `Retry-After` ヘッダーがありません**。Aliyun は独自のエラーコード体系でどの階層のレート制限に達したかを区別するため、クライアントは階層ごとに処理するためにレスポンスボディを解析する必要があります。

## デフォルトのグローバル制限

| 項目 | 値 | 適用範囲 |
| --- | --- | --- |
| デフォルト QPS | **100** | ユーザーごと、API ごと |
| ウィンドウ | 1 秒 | スライディング |

ほとんどの OpenAPI エンドポイントはこのデフォルトに従います。ただし、**一部の API はより低い固有の上限を公開しています**。「100 QPS がどこでも適用される」と想定してはいけません。

## 製品固有の制限（CI による検証待ち）

| 製品 / API | デフォルト制限 | 備考 |
| --- | --- | --- |
| ECS `CreateInstance` | 60 / 分 | 作成系の操作は一般に低めです |
| ECS `RunCommand` | より低い | コマンド実行には追加の統制があります |
| RAM（ユーザー / グループ） | 場合による | RAM は通常、独自のクォータを持ちます |
| CDN のリフレッシュ / プリフェッチ | ドメインごとに 100 / 日 | 書き込み操作には 1 日の上限があります |

> ⚠️ 上の数値はすべて `verified: false` です。公開前に、CI スクレイパーで各製品の公式ドキュメントを取得して照合する必要があります。**連携を公開する前に、必ず最新の製品ページで確認してください。**

## エラーコード体系（RFC 6585 非準拠）

Aliyun OpenAPI は、レート制限に HTTP 429 を返しません。発動すると `HTTP 400` または `HTTP 403` を返し、レスポンスボディの `Code` フィールドで、どの階層に達したかを示します。

```json
{
  "RequestId": "...",
  "HostId": "...",
  "Code": "Throttling.User",
  "Message": "..."
}
```

`Code` の値は次の 3 つです。

| コード | 発動条件 |
| --- | --- |
| `Throttling.User` | ユーザー単位のレート制限に到達 |
| `Throttling.Api` | API 単位のグローバルレート制限に到達（他のテナントも上限まで使っています） |
| `Throttling.CloudBox` | インスタンス単位 / リージョン単位のレート制限に到達 |

**重要な落とし穴**：クライアントは HTTP ステータスだけでは再試行の可否を判断できません。ボディの `Code` フィールドを解析する必要があります。

## クライアント実装の注意点

```python
import time
import json
import requests

def call_aliyun(action, params, ak, sk):
    for attempt in range(5):
        response = requests.post(
            f"https://{params.pop('product')}.aliyuncs.com",
            params={"Action": action, **params}
        )
        body = response.json()
        code = body.get("Code", "")
        if not code.startswith("Throttling"):
            return body
        if code == "Throttling.User":
            time.sleep(1 + attempt)
        elif code == "Throttling.Api":
            time.sleep(5 + attempt * 2)
        elif code == "Throttling.CloudBox":
            time.sleep(60)
        else:
            raise RuntimeError(f"unexpected throttling: {code}")
    raise RuntimeError("rate limited after 5 tries")
```

注意点は 3 つです。

1. **`Code` フィールドで分岐する。** `Throttling.User`（ユーザーレベル）は 1 秒で回復します。`Throttling.Api`（API レベル）はより長くかかります。`Throttling.CloudBox`（リソースレベル）は数十秒かかることがあります。
2. **製品のデフォルトと実際の上限を区別する。** デフォルトは 100 QPS ですが、特定の製品（ECS の作成、RDS、SLB）には専用のより低い上限があります。製品ごとの実際の値を `data/aliyun.yaml` で管理してください。
3. **`Retry-After` に頼らない。** Aliyun はこれを出力しません。`Code` フィールドの解析が唯一の確実な方法です。

## Cloudflare / GitHub との主な違い

| 項目 | Cloudflare | GitHub | Aliyun |
| --- | --- | --- | --- |
| HTTP ステータスコード | 429 | 429 | 400 / 403 |
| エラーの詳細 | `Retry-After` ヘッダー | `X-RateLimit-*` ヘッダー | ボディの `Code` フィールド |
| 製品横断の統一クォータ | あり（1200/5min） | 一部（core 5000、search 30） | なし（製品ごと） |

## 参考リンク

- ECS API のレート制限：<https://help.aliyun.com/document_detail/25485.html>
- OpenAPI の一般的な制限：各製品の「使用制限」セクションを参照してください
- RAM API の制限：RAM の製品ドキュメントを参照してください

具体的な数値は、CI スクレイパーで `data/aliyun.yaml` に書き込む必要があります。

## 出典

- OpenAPI の一般的なレート制限ドキュメント：<https://help.aliyun.com/document_detail/146726.html>
- ECS API のレート制限：<https://help.aliyun.com/document_detail/25485.html>
- RAM API の制限：RAM の製品ドキュメント一覧を参照してください <https://help.aliyun.com/product/28625.html>
- CDN のリフレッシュ / プリフェッチの制限：<https://help.aliyun.com/document_detail/27256.html>
- エラーコードリファレンス（`Throttling.*`）：<https://help.aliyun.com/document_detail/315526.html>
