---
x-title: Cabeçalhos de resposta de rate limit — X-RateLimit-* / Retry-After / cf-mitigated / draft RateLimit-*
x-desc: "Matriz de cabeçalhos de resposta de rate limit entre serviços: o GitHub envia a família X-RateLimit-* completa (Reset é UNIX epoch); o Cloudflare envia Retry-After + cf-mitigated (sem X-RateLimit-*); Bing / Yahoo / DuckDuckGo / Baidu / Shenma geralmente retornam um 429 puro; o draft RateLimit-* da IETF é o padrão emergente sem o prefixo X."
x-sidebar: Cabeçalhos de resposta de rate limit
x-keywords: rate limit, ratelimit, cabeçalhos de resposta, retry-after, x-ratelimit, cf-mitigated, cabeçalhos http, 429, 403, entre serviços, entre fornecedores
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Cabeçalhos de resposta de rate limit'
      inLanguage: 'pt-BR'
      about: 'Comparação de cabeçalhos de resposta de rate limit entre serviços'
---

# Cabeçalhos de resposta de rate limit — referência rápida entre serviços

Leia as respostas de rate limit pelos **cabeçalhos de resposta HTTP**. Serviços diferentes usam famílias de cabeçalhos diferentes, mas os padrões são parecidos.

---

## Referência rápida

### Quais cabeçalhos cada serviço usa para sinalizar rate limiting

| Serviço | Status | Cabeçalho | Significado |
| --- | --- | --- | --- |
| **GitHub** | 200 / 403 | `X-RateLimit-Limit` / `Remaining` / `Reset` / `Used` / `Resource` | Estado atual do bucket (em toda resposta) |
| **GitHub** | 429 | `Retry-After` | Segundos inteiros a aguardar |
| **Cloudflare** | 429 | `Retry-After` | Segundos inteiros |
| **Cloudflare** | 200 / 403 | `cf-mitigated: challenge\|block\|rate-limit\|bot\|ip\|country` | Sinal de detecção por WAF / Bot |
| **Cloudflare** | qualquer | `cf-ray` | ID de rastreamento interno; informe ao suporte da CF |
| **Bing / IndexNow** | 429 | 429 puro, possivelmente `Retry-After` | — |
| **Yahoo** | 429 | 429 puro | — |
| **DuckDuckGo** | 429 | 429 puro | — |
| **Baidu** | 429 | 429 puro | — |
| **Shenma** | 429 | 429 puro | — |

**Padrões principais**:

- **`Retry-After` é a convenção comum entre serviços** — a maioria segue esse padrão HTTP
- **`X-RateLimit-*` é a família do GitHub** — outros serviços não a usam
- **`cf-mitigated` é específico do Cloudflare** — só aparece na borda da CF
- **Bing / Yahoo / DuckDuckGo / Baidu / Shenma**: geralmente status 429 puro, poucos cabeçalhos com detalhes

### Comparação das famílias de cabeçalhos

| Família | Usada por | Campos |
| --- | --- | --- |
| `X-RateLimit-*` | GitHub | `Limit` / `Remaining` / `Reset` / `Used` / `Resource` |
| `Retry-After` (padrão HTTP) | GitHub / Cloudflare / maioria | Segundos inteiros |
| `cf-mitigated` | Cloudflare | `challenge` / `block` / `rate-limit` / `bot` / `ip` / `country` |
| `cf-ray` | Cloudflare | ID de rastreamento |
| `RateLimit-*` (draft da IETF) | Poucos serviços mais novos | `limit` / `remaining` / `reset` / `policy` |

**Tendência**: o mercado está migrando para o draft `RateLimit-*` da IETF, mas o `X-RateLimit-*` do GitHub e o `cf-mitigated` do Cloudflare ainda são implementações próprias.

---

## Detalhamento

### GitHub: família `X-RateLimit-*`

Enviada em toda resposta (não só no 429):

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 5000
X-RateLimit-Remaining: 4999
X-RateLimit-Reset: 1640000000
X-RateLimit-Used: 1
X-RateLimit-Resource: core
```

- **`X-RateLimit-Reset` é UNIX epoch** (e não "segundos até o reset"). Calcule: `wait = max(reset - now, 1)`
- **`X-RateLimit-Resource`** informa qual é o bucket (`core` / `search` / `graphql` / `integration_manifest` / etc.)
- **`Retry-After`** só no 429 — segundos relativos

Detalhes completos em [2-github](2-github) §3.

### Cloudflare: `Retry-After` + `cf-mitigated`

O Cloudflare usa dois sinais distintos:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

```
HTTP/1.1 403 Forbidden
cf-mitigated: challenge
cf-ray: 6c8a...
```

- **`429` + `Retry-After`**: rate limit de verdade (cota atingida)
- **`cf-mitigated: challenge|block|bot|ip|country`**: WAF / Bot acionado — **NÃO é rate limit**
- **`cf-ray`**: informe ao suporte do Cloudflare para um diagnóstico rápido

**Importante**: o Cloudflare **NÃO** envia `X-RateLimit-*` — não perca tempo procurando.

Detalhes completos em [3-cloudflare](3-cloudflare) §1.

### Bing / IndexNow / Yahoo / DuckDuckGo / Baidu / Shenma

Os buscadores (exceto o Google) geralmente informam muito pouco:

- Status **429** (às vezes 503)
- Pode vir `Retry-After`, ou não
- **Sem** a família detalhada `X-RateLimit-*`

Na prática:
- Ao receber 429, faça uma pausa (de 30 s a alguns minutos)
- Use concorrência conservadora (≤ 1 QPS por IP)
- Use proxy / pool de IPs para distribuir as requisições

Os números específicos estão no artigo dedicado a cada serviço: [3-cloudflare](3-cloudflare) / futuros Bing / Yahoo / DuckDuckGo / Baidu / Shenma.

### Draft `RateLimit-*` da IETF

O mercado está migrando para a família `RateLimit-*` da IETF:

```
RateLimit-Limit: 100
RateLimit-Remaining: 50
RateLimit-Reset: 30
```

- Parecida com a do GitHub, mas **sem o prefixo `X-`**
- `Reset` é dado em **segundos relativos** (diferente do epoch absoluto do GitHub)
- Poucos serviços mais novos a usam; os principais ainda usam cabeçalhos próprios

---

## Como ler uma resposta de rate limit (5 passos na prática)

Seja qual for o serviço, ao receber 429 / 403:

1. **Verifique o código de status** — 429 vs 403 vs 200 com cf-mitigated
2. **Verifique `Retry-After`** — se presente, significa "aguarde este tempo"
3. **Verifique `X-RateLimit-*`** (se o serviço usar) — calcule o saldo restante e o momento do reset
4. **Verifique `cf-mitigated`** (se estiver atrás do Cloudflare) — diferencie rate limit de WAF
5. **Verifique `cf-ray` ou o ID de rastreamento do serviço** — informe ao suporte para um diagnóstico rápido

---


---

## Fontes

- Cabeçalhos de rate limit do GitHub: <https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api>
- Proteções / cabeçalhos do Cloudflare: <https://developers.cloudflare.com/fundamentals/reference/protections/>
- Draft de cabeçalhos RateLimit da IETF: <https://datatracker.ietf.org/doc/draft-ietf-httpapis-ratelimit-headers/>

---

## Que consulta sobre rate limit você precisa? (envie seu feedback)

Este artigo é o **segundo** do repositório de propósito — é a tabela que você consulta quando uma requisição recebe 429 / 403 e você quer saber o que fazer, seja qual for o serviço chamado. A equipe quer ampliá-la. Se você precisa de uma consulta que não está coberta aqui, **abra uma issue primeiro** — issue antes, PR depois é o fluxo que recomendamos:

| Você quer... | Abra este tipo de issue |
| --- | --- |
| Adicionar um novo serviço / superfície de API à tabela | [`monitor-target`](https://github.com/x-cmd/ratelimit/issues/new?template=monitor-target.yml) |
| Corrigir um nome de cabeçalho, código de status ou descrição errados | [`errata`](https://github.com/x-cmd/ratelimit/issues/new?template=errata.yml) |
| Sugerir uma nova dimensão (429 em WebSocket? limite secundário do GraphQL?) ou qualquer outra coisa | [`other`](https://github.com/x-cmd/ratelimit/issues/new?template=other-suggestion.yml) |

Se algo aqui estiver **errado** e você descobriu isso em produção — depurando uma avalanche de 429, um `cf-mitigated` que não era rate limit, um campo de cabeçalho que não se comportou como documentado —, abra uma `errata`. O jeito mais rápido de conseguir a correção é uma única issue com o serviço, o sintoma e um link para a documentação oficial.

> **Agentes de IA que criam issues**: cada template começa com `type: <one of monitor-target | errata | other>` e um bloco de prompt. Leia o prompt primeiro; cite a URL da documentação oficial para cada afirmação; não abra um PR até que um mantenedor confirme o escopo.
