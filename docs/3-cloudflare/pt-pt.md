---
x-title: Rate limits da Cloudflare — 1200/5min/token + matriz estado × cf-mitigated
x-desc: "Rate limits da Cloudflare: REST API 1200/5min por token + limites HTTP por produto (Workers/KV/R2/D1). Como ler o par (código de estado, cabeçalho cf-mitigated): 429 + Retry-After = rate limit; 403 + cf-mitigated = bloqueio por WAF / bot."
x-sidebar: Rate limits da Cloudflare
x-keywords: cloudflare, rate limit, ratelimit, qps, quota de API, workers, free tier, cf-mitigated, retry-after, 429, 403
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits da Cloudflare'
      inLanguage: 'pt-PT'
      about: 'Rate limits da API e por produto da Cloudflare'
---

# Rate limits da Cloudflare — referência rápida (código de estado + cf-mitigated)

---

## 1. Quota da REST API

| Plano | Quota |
| --- | --- |
| Free | 1200 req / 5 min / token de API |
| Pro | 1200 req / 5 min / token de API |
| Business | 1200 req / 5 min / token de API |
| Enterprise | Personalizada |

**A unidade é o token de API, não a conta Cloudflare**:

- O **token de API** é o que se cria em [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens) — a maioria dos scripts e chamadas curl utiliza-o. Cada token pode ter um âmbito definido (por exemplo, "este só lê DNS, aquele escreve em Workers"), ser revogado individualmente e ser só de leitura.
- Um token = uma quota independente. Dois tokens = duas reservas de quota.
- Atribua um token próprio a cada job de CI — um job descontrolado não deita abaixo os restantes.
- A Global API Key (legada, integrações anteriores a 2024) é uma única chave partilhada — é por isso que as CI legadas recebem 429.

Fonte: [developers.cloudflare.com/fundamentals/api/reference/limits/](https://developers.cloudflare.com/fundamentals/api/reference/limits/)

---

## 2. Limites HTTP por produto (separados da quota da REST API)

| Produto | Free | Pro | Business |
| --- | --- | --- | --- |
| Pedidos HTTP / zone / dia | 100K | 10M / mês | 100M / mês |
| Pedidos Workers / dia | 100K | 1M / mês | 20M / mês |
| Pedidos Pages | Ilimitados (limite de largura de banda) | Ilimitados (limite de largura de banda) | Ilimitados (limite de largura de banda) |
| Leituras KV / dia | 100K | 10M | 100M |
| Escritas KV / dia | 1K | 1M | 10M |
| Eliminações KV / dia | 1K | 1M | 10M |
| Operações R2 / mês | 10M (Class A) | 50M | Personalizado |
| Leituras D1 / dia | 5M | 5B linhas / mês | Personalizado |

Workers / KV / R2 / D1 têm contadores por produto — **separados** da quota da REST API. Gastar Workers não afeta a quota da API. No Enterprise, tudo é personalizado — contacte a equipa comercial.

Fontes: [Workers](https://developers.cloudflare.com/workers/platform/limits/) · [KV](https://developers.cloudflare.com/kv/platform/limits/) · [R2](https://developers.cloudflare.com/r2/platform/limits/) · [D1](https://developers.cloudflare.com/d1/platform/limits/)

---

## 3. Principais cabeçalhos de resposta

| Cabeçalho | Significado | Quando |
| --- | --- | --- |
| `Retry-After` | Segundos inteiros; aguarde este tempo antes de repetir | Em respostas 429 |
| `cf-mitigated` | Consulte a Secção 5 | Vários cenários de WAF / quota |
| `cf-ray` | ID de rastreio interno da CF; indique-o ao contactar o suporte da CF | Em qualquer erro |
| `cf-cache-status` | Cache hit / miss | Em qualquer resposta |

A Cloudflare **NÃO** emite `X-RateLimit-*` / `X-RateLimit-Reset` como o GitHub. **429 + `Retry-After` é o único sinal fiável de rate limit**.

Comparação entre serviços em [1-rate-limit-headers-cheatsheet](1-rate-limit-headers-cheatsheet) §1.

---

## 4. Tratamento no cliente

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

Pontos a reter:

1. **`429`: respeite rigorosamente `Retry-After`** — não repita o pedido antes desse momento.
2. **Qualquer `cf-mitigated`: não repita automaticamente** — o WAF funciona por correspondência de padrões; o mesmo padrão = o mesmo bloqueio.
3. **`429`: backoff exponencial com jitter** — para evitar o efeito de avalanche (thundering herd).
4. **Isolamento da CI com vários tokens** — cada token é uma reserva de quota independente.
5. **Monitorize a proporção de `cf-mitigated`** — um pico significa que o padrão do cliente ou a reputação do IP mudou, não que há um problema de quota.

---

## 5. estado × cf-mitigated — como ler uma resposta

| Estado HTTP | `cf-mitigated` | Significado | Solução |
| --- | --- | --- | --- |
| `429` | (nenhum) | **Quota da REST API** (1200/5min/token) | Abrandar + `Retry-After` |
| `429` | `rate-limit` | **Regra de rate limit ao nível da zone** | Abrandar + `Retry-After` |
| `403` | `challenge` | **Desafio do WAF** | Resolver / mudar o padrão |
| `403` | `block` | **Bloqueio direto do WAF** | Mudar a cadência + UA / IP |
| `403` | `bot` | **Bot Management acionado** | Igual a `block` |
| `403` | `ip` | **Regra baseada no IP** | Rodar o IP |
| `403` | `country` | **Regra baseada no país** | Rodar o IP |
| `200` | `challenge` | **Página de desafio JS** (HTML) | Executar o JS num browser headless |

**O que significa cada resposta**:

- **`429` + (nenhum)** — quota real da REST API atingida. Solução detalhada na Secção 4.
- **`429` + `rate-limit`** — regra de rate limit ao nível da zone, não a quota da conta.
- **`403` + `challenge`** — desafio do WAF (CAPTCHA / JS). Resolva-o ou mude o padrão do cliente.
- **`403` + `block`** — bloqueio direto do WAF, sem via de recuperação. É necessário mudar o padrão ou o IP.
- **`403` + `bot`** — Bot Management (o produto anti-bot da Cloudflare, mais agressivo do que o WAF) acionado (requer Enterprise / Super Bot Fight Mode).
- **`403` + `ip` / `country`** — regra de IP / país acionada. Rode o IP / a saída de rede.
- **`200` + `challenge`** — página de desafio JS do Bot Management (HTML com JS incorporado). Os browsers headless conseguem executá-lo; o `curl` / `requests` não.

**Porque é que a Cloudflare o bloqueia**: a Cloudflare não embirra consigo. **A Cloudflare está a proteger os seus clientes (os sites que utilizam a Cloudflare) contra tráfego suspeito.** Os donos dos sites pagam precisamente para que estes sirvam "apenas humanos reais". O WAF / Bot Management protege esse valor. O bloqueio ao cliente que faz a chamada ocorre porque o seu padrão acionou a camada de proteção que a Cloudflare configurou para os donos dos sites. Uma vez percebido isto, "abrandar + mudar o UA + mudar o IP" não é um truque para contornar o sistema — é o comportamento que a Cloudflare concebeu o sistema para incentivar.

**Causas** (heurísticas; a CF não publica os limiares exatos):

- **User-Agent** — `python-requests/2.31.0`, `curl/8.4.0`, etc. são sinais evidentes. Os browsers reais enviam `Mozilla/5.0 ...`.
- **Cadência** — intervalos perfeitos de 1 segundo, sem o jitter típico de um humano.
- **QPS por IP** — QPS elevado e sustentado contra o mesmo endpoint.
- **Impressões digitais de browsers headless** — plugins em falta, tipos de letra em falta, canvas / WebGL anómalos.
- **Reputação do IP** — IPs de centros de dados, nós de saída Tor, proxies residenciais com mau historial.

**`challenge` vs `block`**:

- **`challenge`** — a Cloudflare apresenta um CAPTCHA ou um desafio JS. **Resolvê-lo permite geralmente continuar.**
- **`block`** — a Cloudflare bloqueia diretamente, sem via de recuperação. **É obrigatório mudar o padrão do cliente ou o IP.**

**Páginas de desafio JS**: a Cloudflare devolve `200 OK` com HTML de aspeto normal, mas que contém um desafio JS incorporado. O cliente tem de executar o JS para calcular um cookie (`cf_clearance`) que permite a passagem dos pedidos seguintes. Os browsers headless (puppeteer / playwright) conseguem executá-lo — têm um motor JS integrado. O `curl` / `requests` não conseguem por predefinição — não têm motor JS. Utilize o `cloudscraper` / `undetected-chromedriver`, ou desista.

---
