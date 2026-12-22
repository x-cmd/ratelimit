---
x-title: Rate limits do GitHub — 5000/h por token + heurística secundária + 5 métodos de download
x-desc: "Os 5 rate limits do GitHub: REST autenticado 5000/h por token / Search 30/min / Actions 1000/h por repositório / GITHUB_TOKEN 1000/h por repositório / heurística secundária. 5 métodos alternativos de download quando você atinge o limite: Releases API / HTML / archive / raw / CDN (só a Releases API conta na cota da API)."
x-sidebar: Rate limits do GitHub
x-keywords: github, rate limit, ratelimit, cota de API, rest api, graphql, actions, rate limit secundário, x-ratelimit, pat, github app, releases api, codeload, raw.githubusercontent.com, jsdelivr
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits do GitHub'
      inLanguage: 'pt-BR'
      about: 'Rate limits da API do GitHub em REST, GraphQL, Search, Actions e secundários'
---

# Rate limits do GitHub — referência rápida (5 limites + 5 métodos de download)

---

## 1. Os 5 rate limits em resumo

| Limite | Autenticação | Teto | Janela |
| --- | --- | --- | --- |
| **REST primário** | PAT (Personal Access Token) / OAuth / GitHub App | 5000 requisições / token ou instalação | 1 h |
| **REST primário** | <code v-pre>${{ secrets.GITHUB_TOKEN }}</code> (token automático do Actions) | 1000 requisições / repo (compartilhadas por todas as execuções de workflow do repositório) | 1 h |
| **REST primário** | Nenhuma | 60 requisições / IP de origem | 1 h |
| **GraphQL** | PAT / OAuth / GitHub App (qualquer um) | 5000 pontos / token (baseado em custo) | 1 h |
| **Search** | PAT / OAuth / GitHub App (qualquer um) | 30 requisições / usuário | 1 min |
| **Actions API** | PAT / OAuth / GitHub App (qualquer um) | 1000 requisições / repo | 1 h |
| **Secundário** | — | Acionado por heurística | — |

**Legenda das unidades** (leia a parte `/ X` da coluna Teto):
- `token`: cada token = orçamento independente. 3 PATs = 3 buckets independentes de 5000/h. **PAT é o que você gera em GitHub → Settings → Developer settings → Personal access tokens → Generate new token** — a maioria dos scripts e chamadas curl usa isso.
- `installation`: cada instalação de GitHub App = orçamento independente. GitHub Apps são aplicativos de terceiros instalados em um repositório/organização (por exemplo, Dependabot, integrações de CI).
- `repo` (GITHUB_TOKEN): cada repositório = 1 orçamento, **compartilhado por todas as execuções de workflow dele** — um workflow descontrolado derruba os demais.
- `user`, `source IP`: buckets separados pelo identificador do cliente.
- REST, GraphQL, Search e Actions são 4 buckets separados (não competem entre si). O cabeçalho `X-RateLimit-Resource` informa qual deles é.

**Mecânica detalhada de cada limite**:

- **REST primário** — tokens PAT / OAuth / de usuário via GitHub App compartilham este bucket (GitHub Apps contam por instalação). A chave é o **token ou a instalação**, não a conta do GitHub — 3 PATs = 3 orçamentos independentes. GitHub Apps podem [solicitar cotas maiores](https://docs.github.com/en/apps/creating-github-apps/setting-up-a-github-app/about-choosing-a-github-app), mas 5000/h bastam para workflows típicos.
- **REST primário (token automático do Actions)** — <code v-pre>${{ secrets.GITHUB_TOKEN }}</code> é o token que o GitHub emite automaticamente para execuções de workflow. Ele *também* é autenticação REST primária, mas o bucket é por **repo**, com 1000/h, então todas as execuções de workflow do repositório disputam o mesmo pool. Veja na seção 5 a história do limite no CI e o exemplo de permissões.

- **GraphQL** — cada query custa de 1 a 10 pontos, dependendo do **campo de maior custo** da query:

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

  A query acima custa **10 pontos** (o custo do campo mais caro). Campos de conexão e de agregação custam mais que a simples leitura de campos.

  **Inspecione o custo**: adicione o campo `rateLimit { cost remaining resetAt }` à sua query.

  **Combine REST + GraphQL para distribuir a carga** — o `X-RateLimit-Resource` expõe `graphql` (5000 pontos/h) e `core` (5000 requisições/h) como **orçamentos separados**. Mesmo token, dois buckets diferentes — você não precisa escolher um só. Um padrão prático: use GraphQL para obter N campos relacionados de uma vez (menos idas e voltas e mais fácil de limitar o custo total) e use REST para consultas pontuais em que não vale a pena montar uma query GraphQL.

  **Agregações são muito mais baratas via GraphQL** — quando uma única tela precisa de contagem de estrelas, dados de release, número de contribuidores, linguagens e "PRs mesclados nos últimos 30d" tudo junto, isso é uma sequência de 5 chamadas REST (ou pior, 8 ou mais chamadas de busca REST quando você inclui janelas de tempo). Uma única query GraphQL busca os mesmos dados e é cobrada do bucket de 5000 pontos/h, em vez de misturar a busca de 30/min com o core de 5000/h. Caso concreto: o `x repo card` passou de **11 requisições HTTP por card, com gargalo na busca de 30/min (~180 cards/h)** para **3 requisições HTTP por card, com gargalo no graphql de 5000/h (~2500 cards/h)** — um ganho de **~14× em throughput**, apenas movendo as agregações de busca para um único `search(...)` no nível raiz do GraphQL, com alias ao lado de `repository(...)`. A história completa: [`x-bash/repo/.x-cmd/story/260824.x-repo-card-graphql-consolidation.md`](https://github.com/x-bash/repo/blob/main/.x-cmd/story/260824.x-repo-card-graphql-consolidation.md).

- **Search** — 30/min, bucket separado. A busca é muito mais cara que o REST primário (cada query refaz indexação + ranqueamento). A cota REST primária **NÃO** cobre `/search/*` — o bucket é separado.

- **Actions API** — 1000/h/repo. Todos os endpoints em `/repos/<o>/<r>/actions/*` compartilham esse limite. Integrações de dashboard que fazem polling intenso no Actions vão atingi-lo.

- **Secundário** — uma camada de detecção de abuso que fica acima da cota primária. Não há limiares publicados; o GitHub a aciona quando detecta:
  - **Tráfego em rajada** — uma enxurrada de requisições em uma janela curta, mesmo que sua cota primária ainda tenha bastante folga
  - **Acúmulo de concorrência** — requisições demais em andamento ao mesmo tempo
  - **Insistência repetida** — pedir o mesmo recurso várias vezes em poucos segundos

  A resposta é 429 + `Retry-After`, **indistinguível de um 429 primário**. Nenhum cabeçalho diz "este é o secundário"; você só descobre qual bucket disparou analisando depois o seu próprio padrão de tráfego.

---

## 2. Atingiu o limite? Tente downloads alternativos — 5 métodos

| Método | URL | Conta na cota da API? | Ideal para |
| --- | --- | --- | --- |
| **Releases API** | `api.github.com/...` | ✅ Sim (5000/h autenticado) | Listar releases, encontrar URLs de assets |
| **Scraping de HTML** | `github.com/.../releases/...` | ⚠️ Sim (limite de UI não documentado, ~centenas/h/IP) | Fallback pontual quando a API se esgota |
| **Tarball de archive** | `codeload.github.com/.../tar.gz/refs/...` ou `github.com/.../archive/.../tar.gz` | ❌ Não (Fastly CDN) | Snapshot do repositório inteiro em uma ref conhecida (≤100 MB) |
| **Conteúdo raw** | `raw.githubusercontent.com/...` | ❌ Não (Fastly CDN) | Baixar um único arquivo pelo caminho |
| **Espelho CDN jsDelivr** | `cdn.jsdelivr.net/gh/...` (também `cdn.statically.io/gh/...` / `gcore.jsdelivr.net/gh/...`) | ❌ Não (nível de CDN) | **Limite atingido / GitHub lento / fora do ar — primeira escolha** |

**Estratégia central**: 1 chamada de API para listar as releases (o único passo que conta na cota) e download via CDN ou raw. Gasta 1 requisição da cota da API, e os downloads são ilimitados.

**CDN de primeira escolha = jsDelivr** — não é só um espelho raw. Também oferece semver (`@1` / `@^1.2`), combinação de arquivos, pacotes npm, fallback multi-CDN (`gcore.jsdelivr.net`) e um free tier de ~50M requisições/mês. Todos os recursos no FAQ [`jsdelivr-github-capabilities`](#).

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

## 3. Principais cabeçalhos de resposta

| Cabeçalho | Significado | Quando |
| --- | --- | --- |
| `X-RateLimit-Limit` | Total do bucket atual | Toda resposta |
| `X-RateLimit-Remaining` | Restante | Toda resposta |
| `X-RateLimit-Reset` | **Timestamp UNIX epoch** (NÃO "faltam N segundos") | Toda resposta |
| `X-RateLimit-Used` | Usado | Toda resposta |
| `X-RateLimit-Resource` | Bucket atual (`core` / `search` / `graphql` etc.) | Toda resposta |
| `Retry-After` | Segundos inteiros | No 429 |

**Armadilha**: `X-RateLimit-Reset` é UNIX epoch (por exemplo, `1640000000`), não um valor relativo. Para calcular o tempo restante: `reset - now`. Já `Retry-After` É dado em segundos relativos (só no 429).

---

## 4. 429 / 403 — como responder

| Gatilho | HTTP | Cabeçalho principal | Solução |
| --- | --- | --- | --- |
| Cota primária atingida | 403 | `X-RateLimit-Remaining: 0` | Aguarde até `X-RateLimit-Reset` |
| Heurística secundária acionada | 429 | `Retry-After` | Respeite `Retry-After` + mude o padrão de acesso |
| Cota de busca atingida | 403 | `X-RateLimit-Resource: search` | Aguarde 1 min + busque menos |

**Observação**: os 429 primário e secundário são idênticos — pela resposta não dá para saber qual bucket disparou.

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

Pontos:

1. **Verifique antes o `X-RateLimit-Remaining`**. Se for 0, nem tente — aguarde até o reset.
2. **Respeite `Retry-After`**. Tanto o primário quanto o secundário o definem.
3. **Acompanhe localmente o orçamento de cada token**. O `X-RateLimit-Remaining` é a referência oficial, mas não gaste uma requisição só para lê-lo — guarde um contador local e vá decrementando.
4. **Evite rajadas**. Paralelismo ≤ 5-10, senão o secundário dispara.
5. **Use requisições condicionais**. `If-None-Match` / `If-Modified-Since` recebem 304 sem consumir cota.
6. **Use CDN sempre que possível**. Liste via API (1 chamada) e baixe via archive / raw / CDN (grátis).

---

## 5. GITHUB_TOKEN — o limite no CI

<code v-pre>${{ secrets.GITHUB_TOKEN }}</code> é o token fornecido automaticamente pelo GitHub Actions:

- Criado automaticamente a cada execução de workflow; destruído quando a execução termina.
- Ativado por padrão, sem necessidade de configuração.
- **Cota: 1000 requisições/h/repo** — compartilhada entre todos os endpoints da Actions API daquele repositório.

**Permissões declaradas** (não ajustam o rate limit, mas é um assunto vizinho — o alcance do token é exatamente o que você libera):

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

Desde 2023, o conjunto de permissões padrão é `contents: read` no nível do workflow — qualquer outra coisa você precisa habilitar explicitamente. O token nunca tem acesso de escrita a nada fora do que você listar em `permissions:`, mesmo que o branch padrão do repositório permita.

**Armadilha no CI**: N workflows rodando ao mesmo tempo no mesmo repositório compartilham o GITHUB_TOKEN. Eles dividem o **único orçamento de 1000/h/repo**. Um workflow descontrolado (polling intenso) derruba os demais.

Soluções:

- **Use um PAT** — o orçamento por token isola cada workflow.
- **Use um token de instalação de GitHub App** — isolamento por instalação.
- **Limite a concorrência + use requisições condicionais** — veja a seção 4 acima.

---


---

## Fontes — com base no blog do GitHub

- Rate limits secundários (o artigo de engenharia de referência — também aborda a cota primária, o Actions e como as camadas interagem): <https://github.blog/developer-skills/github/how-to-prevent-secondary-rate-limit-issues/>
