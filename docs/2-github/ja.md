---
x-title: GitHub レート制限 — token あたり 5000/hr + 二次ヒューリスティック + 5 つのダウンロード方法
x-desc: "GitHub の 5 つのレート制限：認証付き REST は token あたり 5000/hr / Search は 30/min / Actions はリポジトリあたり 1000/hr / GITHUB_TOKEN はリポジトリあたり 1000/hr / 二次ヒューリスティック。制限に達したときの 5 つの代替ダウンロード方法：Releases API / HTML / archive / raw / CDN（API クォータを消費するのは Releases API のみ）。"
x-sidebar: GitHub レート制限
x-keywords: github, rate limit, ratelimit, レート制限, API クォータ, rest api, graphql, actions, 二次レート制限, x-ratelimit, pat, github app, releases api, codeload, raw.githubusercontent.com, jsdelivr
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'GitHub のレート制限'
      inLanguage: 'ja'
      about: 'REST、GraphQL、Search、Actions、二次制限にわたる GitHub API のレート制限'
---

# GitHub のレート制限 — クイックリファレンス（5 つの制限 + 5 つのダウンロード方法）

---

## 1. 5 つのレート制限の一覧

| 制限 | 認証 | 上限 | ウィンドウ |
| --- | --- | --- | --- |
| **プライマリ REST** | PAT（Personal Access Token）/ OAuth / GitHub App | 5000 req / token or installation | 1 時間 |
| **プライマリ REST** | <code v-pre>${{ secrets.GITHUB_TOKEN }}</code>（Actions の自動 token） | 1000 req / repo（リポジトリ内のすべてのワークフロー実行で共有） | 1 時間 |
| **プライマリ REST** | なし | 60 req / source IP | 1 時間 |
| **GraphQL** | PAT / OAuth / GitHub App（いずれか 1 つ） | 5000 points / token（コストベース） | 1 時間 |
| **Search** | PAT / OAuth / GitHub App（いずれか 1 つ） | 30 req / user | 1 分 |
| **Actions API** | PAT / OAuth / GitHub App（いずれか 1 つ） | 1000 req / repo | 1 時間 |
| **二次制限** | — | ヒューリスティックで発動 | — |

**単位の読み方**（上限列の `/ X` の部分）：
- `token`：token ごとに独立した枠があります。PAT が 3 つなら、独立した 5000/hr のバケットが 3 つになります。**PAT は GitHub → Settings → Developer settings → Personal access tokens → Generate new token で生成するものです** — ほとんどのスクリプトや curl 呼び出しはこれを使います。
- `installation`：GitHub App のインストールごとに独立した枠があります。GitHub App は、リポジトリや組織にインストールするサードパーティアプリです（Dependabot や CI 連携など）。
- `repo`（GITHUB_TOKEN）：リポジトリごとに 1 つの枠で、**そのリポジトリのすべてのワークフロー実行が共有します** — 1 つのワークフローが暴走すると、他も使えなくなります。
- `user`、`source IP`：クライアントの識別子でバケットが分かれます。
- REST、GraphQL、Search、Actions は 4 つの別々のバケットです（競合しません）。どれかは `X-RateLimit-Resource` ヘッダーで分かります。

**各制限の詳しい仕組み**：

- **プライマリ REST** — PAT / OAuth / GitHub App のユーザー token はすべてこのバケットを共有します（GitHub App はインストール単位で数えます）。区分の単位は GitHub アカウントではなく **token またはインストール** です。PAT が 3 つあれば、独立した枠が 3 つになります。GitHub App は[より高いクォータを申請](https://docs.github.com/en/apps/creating-github-apps/setting-up-a-github-app/about-choosing-a-github-app)できますが、一般的なワークフローなら 5000/hr で十分です。
- **プライマリ REST（Actions の自動 token）** — <code v-pre>${{ secrets.GITHUB_TOKEN }}</code> は、GitHub がワークフロー実行向けに自動発行する token です。これもプライマリ REST の認証ですが、バケットは**リポジトリ**単位で 1000/hr です。そのため、リポジトリ内のすべてのワークフロー実行が同じ枠を奪い合います。CI で突き当たる壁の話と権限の例は、セクション 5 を参照してください。

- **GraphQL** — 各クエリは、クエリ内の**最もコストの高いフィールド**に応じて 1〜10 points を消費します。

  ```graphql
  query {
    repository(name: "x-cmd", owner: "x-cmd") {
      issues(first: 10) {       # 1 point
        nodes {
          comments(first: 100)  # 10 points (max)
        }
      }
    }
  }
  ```

  上のクエリのコストは **10 points** です（フィールドの最大コスト）。コネクションフィールドや集計フィールドは、単純なフィールド読み取りより高コストです。

  **コストの確認**：クエリに `rateLimit { cost remaining resetAt }` フィールドを追加します。

  **REST と GraphQL を併用して負荷を分散する** — `X-RateLimit-Resource` で分かるように、`graphql`（5000 points/hr）と `core`（5000 req/hr）は**別々の枠**です。同じ token でもバケットは 2 つあるので、どちらか一方を選ぶ必要はありません。実践的なパターンは、N 個の関連フィールドを一度に集めるときは GraphQL（往復回数が少なく、総コストの上限も見積もりやすい）、GraphQL クエリを組むほどではない単発の参照には REST を使うことです。

  **集計系の機能は GraphQL のほうが圧倒的に安く済みます** — 1 つの画面に star 数、リリース情報、コントリビューター数、言語、「直近 30 日にマージされた PR」がまとめて必要な場合、REST では 5 回の呼び出しになります（期間条件を加えると、さらに悪いことに 8 回以上の REST 検索呼び出しになります）。GraphQL なら 1 クエリで同じデータを取得でき、30/min の Search と 5000/h の core を混在させる代わりに、5000 points/hr のバケットから消費します。具体例として、`x repo card` は**カード 1 枚あたり 11 回の HTTP リクエストで、30/min の Search がボトルネック（約 180 cards/hr）**だったものが、**カード 1 枚あたり 3 回の HTTP リクエストで、5000/h の graphql がボトルネック（約 2500 cards/hr）**になりました。検索の集計を `repository(...)` と並べた単一の GraphQL ルートレベル `search(...)` エイリアスに移すだけで、**スループットは約 14 倍**に向上しました。詳しい経緯：[`x-bash/repo/.x-cmd/story/260824.x-repo-card-graphql-consolidation.md`](https://github.com/x-bash/repo/blob/main/.x-cmd/story/260824.x-repo-card-graphql-consolidation.md)。

- **Search** — 30/min で、別バケットです。検索は REST のプライマリよりはるかに高コストです（クエリのたびにインデックス処理とランキングをやり直します）。REST のプライマリクォータは `/search/*` を**カバーしません** — 別バケットです。

- **Actions API** — 1000/hr/repo です。`/repos/<o>/<r>/actions/*` 配下のすべてのエンドポイントがこれを共有します。Actions を頻繁にポーリングするダッシュボード連携は、この上限に達します。

- **二次制限** — プライマリクォータの上に重ねられた不正利用検知の層です。しきい値は公開されていません。GitHub は次の状況を検知すると発動します。
  - **バーストトラフィック** — プライマリクォータに十分な余裕があっても、短時間に大量のリクエストを送った場合
  - **同時実行の滞留** — 同時に処理中のリクエストが多すぎる場合
  - **連打** — 数秒の間に同じリソースを何度も要求した場合

  応答は 429 + `Retry-After` で、**プライマリの 429 と区別できません**。「二次制限です」と示すヘッダーはありません。どのバケットが発動したかは、後から自分のトラフィックパターンを調べるしかありません。

---

## 2. 制限に達したら代替ダウンロードを試す — 5 つの方法

| 方法 | URL | API クォータを消費するか | 適した用途 |
| --- | --- | --- | --- |
| **Releases API** | `api.github.com/...` | ✅ はい（認証時 5000/hr） | リリース一覧、アセット URL の取得 |
| **HTML スクレイピング** | `github.com/.../releases/...` | ⚠️ はい（非公開の UI 制限、IP あたり毎時数百程度） | API を使い切ったときの一時的な代替手段 |
| **アーカイブ tarball** | `codeload.github.com/.../tar.gz/refs/...` or `github.com/.../archive/.../tar.gz` | ❌ いいえ（Fastly CDN） | 特定の ref のリポジトリ全体スナップショット（100 MB 以下） |
| **raw コンテンツ** | `raw.githubusercontent.com/...` | ❌ いいえ（Fastly CDN） | パス指定で単一ファイルを取得 |
| **jsDelivr CDN ミラー** | `cdn.jsdelivr.net/gh/...`（`cdn.statically.io/gh/...` / `gcore.jsdelivr.net/gh/...` も利用可） | ❌ いいえ（CDN レベル） | **制限に達した / GitHub が遅い・停止しているときの第一候補** |

**基本戦略**：リリース一覧の取得に API を 1 回呼び（クォータを消費するのはこのステップだけです）、ダウンロードは CDN か raw を使います。API クォータの消費は 1 リクエストで、ダウンロードは無制限です。

**第一候補の CDN は jsDelivr** です。単なる raw のミラーではありません。semver（`@1` / `@^1.2`）、ファイル結合、npm パッケージ、マルチ CDN フォールバック（`gcore.jsdelivr.net`）にも対応し、無料枠は月約 50M リクエストです。全機能は FAQ の [`jsdelivr-github-capabilities`](#) を参照してください。

```sh
# Step 1: list releases (1 API call)
curl -H "Authorization: Bearer $TOKEN" \
     'https://api.github.com/repos/x-cmd/x-cmd/releases?per_page=100'

# Step 2: download (CDN, no API cost)
curl -L -o release.tar.gz \
     https://github.com/x-cmd/x-cmd/archive/refs/tags/v1.0.0.tar.gz

# Step 3: single file (CDN, no API cost)
curl -L -o README.md \
     https://raw.githubusercontent.com/x-cmd/x-cmd/v1.0.0/README.md
```

---

## 3. 主なレスポンスヘッダー

| ヘッダー | 意味 | 付くタイミング |
| --- | --- | --- |
| `X-RateLimit-Limit` | 現在のバケットの総量 | すべてのレスポンス |
| `X-RateLimit-Remaining` | 残量 | すべてのレスポンス |
| `X-RateLimit-Reset` | **UNIX エポックのタイムスタンプ**（「残り N 秒」ではありません） | すべてのレスポンス |
| `X-RateLimit-Used` | 使用量 | すべてのレスポンス |
| `X-RateLimit-Resource` | 現在のバケット（`core` / `search` / `graphql` など） | すべてのレスポンス |
| `Retry-After` | 整数秒 | 429 のとき |

**落とし穴**：`X-RateLimit-Reset` は相対値ではなく UNIX エポックです（例：`1640000000`）。残り時間は `reset - now` で計算します。`Retry-After` は相対秒数です（429 のときのみ）。

---

## 4. 429 / 403 への対応方法

| 原因 | HTTP | 主なヘッダー | 対処 |
| --- | --- | --- | --- |
| プライマリクォータに到達 | 403 | `X-RateLimit-Remaining: 0` | `X-RateLimit-Reset` までスリープ |
| 二次ヒューリスティックが発動 | 429 | `Retry-After` | `Retry-After` に従い、アクセスパターンを変える |
| Search のクォータに到達 | 403 | `X-RateLimit-Resource: search` | 1 分スリープし、検索を減らす |

**注意**：プライマリと二次制限の 429 は見た目が同じで、どちらのバケットが発動したかは応答から判別できません。

```python
import time
import requests

def call_github(url, headers, max_retries=5):
    for attempt in range(max_retries):
        r = requests.get(url, headers=headers)
        if r.status_code == 200:
            return r
        if r.status_code == 429:
            # Primary or secondary — both honor Retry-After
            time.sleep(int(r.headers.get("Retry-After", "60")))
            continue
        if r.status_code == 403:
            if r.headers.get("X-RateLimit-Remaining") == "0":
                # Primary quota reached — sleep until reset
                wait = max(int(r.headers["X-RateLimit-Reset"]) - time.time(), 1)
                time.sleep(min(wait, 3600))
                continue
        r.raise_for_status()
    raise RateLimitExceeded()
```

ポイント：

1. **事前に `X-RateLimit-Remaining` を確認する**。0 なら送信せず、リセットまでスリープします。
2. **`Retry-After` に従う**。プライマリと二次制限の両方が設定します。
3. **token ごとの残量をローカルで管理する**。`X-RateLimit-Remaining` が正確な値ですが、それを読むためにリクエストを消費せず、ローカルのカウンターを保持して減らします。
4. **バーストを避ける**。並列は 5〜10 以下にします。超えると二次制限が発動します。
5. **条件付きリクエストを使う**。`If-None-Match` / `If-Modified-Since` で 304 が返れば、クォータを消費しません。
6. **できる限り CDN を使う**。一覧は API で取得し（1 回）、ダウンロードは archive / raw / CDN を使います（無料）。

---

## 5. GITHUB_TOKEN — CI で突き当たる壁

<code v-pre>${{ secrets.GITHUB_TOKEN }}</code> は、GitHub Actions が自動で用意する token です。

- ワークフロー実行ごとに自動作成され、実行が終わると破棄されます。
- デフォルトで有効で、設定は不要です。
- **クォータ：1000 req/hr/repo** — そのリポジトリのすべての Actions API エンドポイントで共有します。

**権限の宣言**（レート制限の設定ではありませんが関連します。token がアクセスできる範囲は、許可リストに指定した内容そのものです）：

```yaml
# .github/workflows/ci.yml
name: ci
on: [push, pull_request]

permissions:
  contents: read        # checkout the repo
  issues: write         # open / comment on issues
  pull-requests: write  # comment / label PRs
  checks: write         # write check runs

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: |
          curl -H "Authorization: Bearer ${{ secrets.GITHUB_TOKEN }}" \
               https://api.github.com/repos/${{ github.repository }}/issues
```

2023 年以降、ワークフローレベルのデフォルト権限は `contents: read` です。それ以外は明示的に有効化する必要があります。リポジトリのデフォルトブランチが許可していても、`permissions:` に列挙していない対象への書き込み権限が token に付くことはありません。

**CI の落とし穴**：同じリポジトリで N 個のワークフローを並行実行すると、すべてが GITHUB_TOKEN を共有します。つまり **1000/hr/repo の枠は 1 つだけ**です。1 つのワークフローが暴走（激しいポーリング）すると、他も使えなくなります。

対策：

- **代わりに PAT を使う** — token ごとの枠で各ワークフローを分離できます。
- **GitHub App のインストール token を使う** — インストール単位で分離できます。
- **並列度の制限 + 条件付きリクエスト** — 上のセクション 4 を参照してください。

---


---

## 出典 — GitHub ブログに基づく

- 二次レート制限（エンジニアリング面の定番解説で、プライマリクォータ、Actions、各層の相互作用も扱っています）：<https://github.blog/developer-skills/github/how-to-prevent-secondary-rate-limit-issues/>
