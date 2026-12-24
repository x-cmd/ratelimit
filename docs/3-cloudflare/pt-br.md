---
x-title: Rate limits do Cloudflare — 1200/5min/token + matriz status × cf-mitigated
x-desc: "Rate limits do Cloudflare: REST API com 1200/5min por token + tetos HTTP por produto (Workers/KV/R2/D1). Como ler o par (código de status, cabeçalho cf-mitigated): 429 + Retry-After = rate limit; 403 + cf-mitigated = bloqueio por WAF / Bot."
x-sidebar: Rate limits do Cloudflare
x-keywords: cloudflare, rate limit, ratelimit, qps, cota de API, workers, free tier, cf-mitigated, retry-after, 429, 403
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits do Cloudflare'
      inLanguage: 'pt-BR'
      about: 'Rate limits da API e por produto do Cloudflare'
---

# Rate limits do Cloudflare — referência rápida (código de status + cf-mitigated)

---

## 1. Cota da REST API

| Plano | Cota |
| --- | --- |
| Free | 1200 requisições / 5 min / API token |
| Pro | 1200 requisições / 5 min / API token |
| Business | 1200 requisições / 5 min / API token |
| Enterprise | Personalizada |

**A unidade é o API token, não a conta do Cloudflare**:

- **API token** é o que você cria em [dash.cloudflare.com/profile/api-tokens](https://dash.cloudflare.com/profile/api-tokens) — a maioria dos scripts e chamadas curl usa isso. Cada token pode ter escopo (por exemplo, "este só lê DNS, aquele grava em Workers"), ser revogado individualmente e ser somente leitura.
- Um token = uma cota independente. Dois tokens = dois pools de cota.
- Dê um token próprio a cada job de CI — um job descontrolado não derruba todos os outros.
- A Global API Key (legada, de integrações anteriores a 2024) é uma única chave compartilhada — por isso o CI legado recebe 429.

Fonte: [developers.cloudflare.com/fundamentals/api/reference/limits/](https://developers.cloudflare.com/fundamentals/api/reference/limits/)

---

## 2. Tetos HTTP por produto (separados da cota da REST API)

| Produto | Free | Pro | Business |
| --- | --- | --- | --- |
| Requisições HTTP / zona / dia | 100K | 10M / mês | 100M / mês |
| Requisições Workers / dia | 100K | 1M / mês | 20M / mês |
| Requisições Pages | Ilimitadas (teto de banda) | Ilimitadas (teto de banda) | Ilimitadas (teto de banda) |
| Leituras KV / dia | 100K | 10M | 100M |
| Gravações KV / dia | 1K | 1M | 10M |
| Exclusões KV / dia | 1K | 1M | 10M |
| Operações R2 / mês | 10M (Classe A) | 50M | Personalizado |
| Leituras D1 / dia | 5M | 5B linhas / mês | Personalizado |

Workers / KV / R2 / D1 têm contadores por produto — **separados** da cota da REST API. Consumir Workers não afeta a cota da API. No Enterprise tudo é personalizado — fale com o time de vendas.

Fontes: [Workers](https://developers.cloudflare.com/workers/platform/limits/) · [KV](https://developers.cloudflare.com/kv/platform/limits/) · [R2](https://developers.cloudflare.com/r2/platform/limits/) · [D1](https://developers.cloudflare.com/d1/platform/limits/)

---

## 3. Principais cabeçalhos de resposta

| Cabeçalho | Significado | Quando |
| --- | --- | --- |
| `Retry-After` | Segundos inteiros; aguarde esse tempo antes de tentar de novo | No 429 |
| `cf-mitigated` | Veja a seção 5 | Vários cenários de WAF / cota |
| `cf-ray` | ID de rastreamento interno da CF; informe-o ao contatar o suporte | Em qualquer erro |
| `cf-cache-status` | Cache hit / miss | Em qualquer resposta |

O Cloudflare **NÃO** emite `X-RateLimit-*` / `X-RateLimit-Reset` como o GitHub. **429 + `Retry-After` é o único sinal confiável de rate limit**.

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

Pontos:

1. **`429`: respeite rigorosamente o `Retry-After`** — não tente de novo antes desse tempo.
2. **Qualquer `cf-mitigated`: não repita automaticamente** — o WAF trabalha por reconhecimento de padrões; mesmo padrão = mesmo bloqueio.
3. **`429`: backoff exponencial com jitter** — para evitar o efeito manada (thundering herd).
4. **Isolamento no CI com vários tokens** — cada token é um pool de cota independente.
5. **Monitore a proporção de `cf-mitigated`** — um pico significa que o padrão do cliente ou a reputação do IP mudou, não que há um problema de cota.

---

## 5. status × cf-mitigated — como ler uma resposta

| Status HTTP | `cf-mitigated` | Significado | Solução |
| --- | --- | --- | --- |
| `429` | (nenhum) | **Cota da REST API** (1200/5min/token) | Reduza o ritmo + `Retry-After` |
| `429` | `rate-limit` | **Regra de rate limit no nível da zona** | Reduza o ritmo + `Retry-After` |
| `403` | `challenge` | **Desafio do WAF** | Resolva / mude o padrão |
| `403` | `block` | **Bloqueio direto do WAF** | Mude a cadência + UA / IP |
| `403` | `bot` | **Bot Management acionado** | Igual a `block` |
| `403` | `ip` | **Regra baseada em IP** | Troque de IP |
| `403` | `country` | **Regra baseada em país** | Troque de IP |
| `200` | `challenge` | **Página de desafio JS** (HTML) | Execute o JS em um navegador headless |

**O que cada resposta significa**:

- **`429` + (nenhum)** — cota da REST API realmente atingida. A solução detalhada está na seção 4.
- **`429` + `rate-limit`** — regra de rate limit no nível da zona, não é a cota da conta.
- **`403` + `challenge`** — desafio do WAF (CAPTCHA / JS). Resolva-o ou mude o padrão do cliente.
- **`403` + `block`** — bloqueio direto do WAF, sem caminho de recuperação. É preciso mudar o padrão ou o IP.
- **`403` + `bot`** — o Bot Management (produto anti-bot do Cloudflare, mais agressivo que o WAF) foi acionado (requer Enterprise / Super Bot Fight Mode).
- **`403` + `ip` / `country`** — regra de IP / país acionada. Troque de IP / saída de rede.
- **`200` + `challenge`** — página de desafio JS do Bot Management (HTML com JS embutido). Navegadores headless conseguem executá-lo; `curl` / `requests` não.

**Por que o Cloudflare bloqueia você**: o Cloudflare não está implicando com você. **Ele está protegendo seus clientes (sites que usam o Cloudflare) contra tráfego suspeito.** Os donos dos sites pagam justamente para que eles atendam "apenas humanos de verdade". O WAF / Bot Management protege esse valor. Você (o cliente que faz as chamadas) é bloqueado porque o padrão do seu cliente acionou a camada de proteção que o Cloudflare montou para os donos dos sites. Entendendo isso, "reduzir o ritmo + mudar o UA + mudar o IP" não é uma gambiarra — é o comportamento que o Cloudflare projetou o sistema para incentivar.

**Gatilhos** (heurísticas; a CF não publica limiares exatos):

- **User-Agent** — `python-requests/2.31.0`, `curl/8.4.0` etc. são sinais escancarados. Navegadores de verdade enviam `Mozilla/5.0 ...`.
- **Cadência** — intervalos perfeitos de 1 segundo, sem a variação típica de um humano.
- **QPS por IP** — QPS alto e sustentado no mesmo endpoint.
- **Fingerprints de navegador headless** — plugins ausentes, fontes ausentes, canvas / WebGL anômalos.
- **Reputação do IP** — IPs de datacenter, nós de saída Tor, proxies residenciais com histórico ruim.

**`challenge` vs `block`**:

- **`challenge`** — o Cloudflare apresenta um CAPTCHA ou desafio JS. **Resolvê-lo geralmente permite continuar.**
- **`block`** — o Cloudflare bloqueia diretamente, sem caminho de recuperação. **Você precisa mudar o padrão do cliente ou o IP.**

**Páginas de desafio JS**: o Cloudflare retorna `200 OK` com um HTML que parece normal, mas contém um desafio em JS embutido. O cliente precisa executar o JS para calcular um cookie (`cf_clearance`) que libera as requisições seguintes. Navegadores headless (puppeteer / playwright) conseguem executá-lo, pois têm um motor JS embutido. `curl` / `requests` não conseguem por padrão — não têm motor JS. Use `cloudscraper` / `undetected-chromedriver` ou desista.

---
