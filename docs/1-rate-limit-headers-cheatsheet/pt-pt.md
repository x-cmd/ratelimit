---
x-title: Cabeçalhos de resposta de rate limit — X-RateLimit-* / Retry-After / cf-mitigated / draft RateLimit-*
x-desc: "Matriz de cabeçalhos de resposta de rate limit entre serviços: o GitHub envia a família X-RateLimit-* completa (Reset é UNIX epoch); a Cloudflare envia Retry-After + cf-mitigated (sem X-RateLimit-*); Bing / Yahoo / DuckDuckGo / Baidu / Shenma devolvem quase sempre um 429 simples; o draft RateLimit-* da IETF é a norma emergente sem o prefixo X."
x-sidebar: Cabeçalhos de resposta de rate limit
x-keywords: rate limit, ratelimit, cabeçalhos de resposta, retry-after, x-ratelimit, cf-mitigated, cabeçalhos http, 429, 403, entre serviços, entre fornecedores
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Cabeçalhos de resposta de rate limit'
      inLanguage: 'pt-PT'
      about: 'Comparação de cabeçalhos de resposta de rate limit entre serviços'
---

# Cabeçalhos de resposta de rate limit — referência rápida entre serviços

Leia as respostas de rate limit através dos **cabeçalhos de resposta HTTP**. Cada serviço utiliza famílias de cabeçalhos diferentes, mas os padrões são semelhantes.

---

## Referência rápida

### Cabeçalhos que cada serviço utiliza para assinalar o rate limiting

| Serviço | Estado | Cabeçalho | Significado |
| --- | --- | --- | --- |
| **GitHub** | 200 / 403 | `X-RateLimit-Limit` / `Remaining` / `Reset` / `Used` / `Resource` | Estado atual do bucket (em todas as respostas) |
| **GitHub** | 429 | `Retry-After` | Segundos inteiros a aguardar |
| **Cloudflare** | 429 | `Retry-After` | Segundos inteiros |
| **Cloudflare** | 200 / 403 | `cf-mitigated: challenge\|block\|rate-limit\|bot\|ip\|country` | Sinal de deteção de WAF / bots |
| **Cloudflare** | qualquer | `cf-ray` | ID de rastreio interno; forneça-o ao suporte da CF |
| **Bing / IndexNow** | 429 | 429 simples, possivelmente `Retry-After` | — |
| **Yahoo** | 429 | 429 simples | — |
| **DuckDuckGo** | 429 | 429 simples | — |
| **Baidu** | 429 | 429 simples | — |
| **Shenma** | 429 | 429 simples | — |

**Padrões principais**:

- **`Retry-After` é a convenção comum entre serviços** — a maioria segue esta norma HTTP
- **`X-RateLimit-*` é a família do GitHub** — os outros serviços não a utilizam
- **`cf-mitigated` é específico da Cloudflare** — só aparece no edge da CF
- **Bing / Yahoo / DuckDuckGo / Baidu / Shenma**: quase sempre um estado 429 simples, com poucos cabeçalhos de detalhe

### Comparação das famílias de cabeçalhos

| Família | Utilizada por | Campos |
| --- | --- | --- |
| `X-RateLimit-*` | GitHub | `Limit` / `Remaining` / `Reset` / `Used` / `Resource` |
| `Retry-After` (norma HTTP) | GitHub / Cloudflare / a maioria | Segundos inteiros |
| `cf-mitigated` | Cloudflare | `challenge` / `block` / `rate-limit` / `bot` / `ip` / `country` |
| `cf-ray` | Cloudflare | ID de rastreio |
| `RateLimit-*` (draft da IETF) | Alguns serviços mais recentes | `limit` / `remaining` / `reset` / `policy` |

**Tendência**: a indústria está a avançar para o draft `RateLimit-*` da IETF, mas o `X-RateLimit-*` do GitHub e o `cf-mitigated` da Cloudflare continuam a ser implementações próprias.

---

## Explicação detalhada

### GitHub: a família `X-RateLimit-*`

Enviada em todas as respostas (não apenas nas 429):

```
HTTP/1.1 200 OK
X-RateLimit-Limit: 5000
X-RateLimit-Remaining: 4999
X-RateLimit-Reset: 1640000000
X-RateLimit-Used: 1
X-RateLimit-Resource: core
```

- **`X-RateLimit-Reset` é UNIX epoch** (e não "segundos até à reposição"). Calcule: `wait = max(reset - now, 1)`
- **`X-RateLimit-Resource`** indica o bucket em causa (`core` / `search` / `graphql` / `integration_manifest` / etc.)
- **`Retry-After`** apenas em respostas 429 — segundos relativos

Todos os detalhes em [2-github](2-github) §3.

### Cloudflare: `Retry-After` + `cf-mitigated`

A Cloudflare utiliza dois sinais distintos:

```
HTTP/1.1 429 Too Many Requests
Retry-After: 60
```

```
HTTP/1.1 403 Forbidden
cf-mitigated: challenge
cf-ray: 6c8a...
```

- **`429` + `Retry-After`**: rate limit verdadeiro (quota atingida)
- **`cf-mitigated: challenge|block|bot|ip|country`**: WAF / bot acionado — **NÃO é rate limit**
- **`cf-ray`**: forneça-o ao suporte da Cloudflare para um diagnóstico rápido

**Importante**: a Cloudflare **NÃO** envia `X-RateLimit-*` — não vale a pena procurá-los.

Todos os detalhes em [3-cloudflare](3-cloudflare) §1.

### Bing / IndexNow / Yahoo / DuckDuckGo / Baidu / Shenma

Os motores de pesquisa (à exceção do Google) dão quase sempre pouca informação:

- Estado **429** (ocasionalmente 503)
- Talvez `Retry-After`, talvez não
- **Sem** a família detalhada `X-RateLimit-*`

Na prática:
- Perante um 429, faça uma pausa (de 30 segundos a alguns minutos)
- Concorrência conservadora (≤ 1 QPS por IP)
- Utilize um proxy / pool de IPs para distribuir a carga

Os números específicos estão no artigo dedicado a cada serviço: [3-cloudflare](3-cloudflare) / futuros Bing / Yahoo / DuckDuckGo / Baidu / Shenma.

### Draft `RateLimit-*` da IETF

A indústria está a avançar para a família `RateLimit-*` da IETF:

```
RateLimit-Limit: 100
RateLimit-Remaining: 50
RateLimit-Reset: 30
```

- Semelhante ao GitHub, mas **sem o prefixo `X-`**
- `Reset` é expresso em **segundos relativos** (ao contrário do epoch absoluto do GitHub)
- Poucos serviços recentes a utilizam; os principais serviços continuam com cabeçalhos próprios

---

## Como ler uma resposta de rate limit (5 passos na prática)

Seja qual for o serviço, quando receber um 429 / 403:

1. **Verifique o código de estado** — 429, 403 ou 200 com cf-mitigated
2. **Verifique `Retry-After`** — se estiver presente, significa "aguarde este tempo"
3. **Verifique `X-RateLimit-*`** (se o serviço o utilizar) — calcule a margem restante e o momento da reposição
4. **Verifique `cf-mitigated`** (se estiver atrás da Cloudflare) — distinga o rate limit do WAF
5. **Verifique `cf-ray` ou o ID de rastreio específico do serviço** — forneça-o ao suporte para um diagnóstico rápido

---


---

## Fontes

- Cabeçalhos de rate limit do GitHub: <https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api>
- Proteções / cabeçalhos da Cloudflare: <https://developers.cloudflare.com/fundamentals/reference/protections/>
- Draft dos cabeçalhos RateLimit da IETF: <https://datatracker.ietf.org/doc/draft-ietf-httpapis-ratelimit-headers/>

---

## Que consulta de rate limit lhe faz falta? (pedimos feedback)

Este artigo é propositadamente o **segundo** do repositório — é a tabela a consultar quando um pedido recebe um 429 / 403 e quer saber o que fazer, seja qual for o serviço que está a chamar. A equipa procura ativamente ampliá-la. Se precisar de uma consulta que não esteja aqui abrangida, **abra primeiro uma issue** — issue primeiro, PR depois é o fluxo de trabalho que recomendamos:

| Se pretende... | Abra este tipo de issue |
| --- | --- |
| Acrescentar um novo serviço / superfície de API à tabela | [`monitor-target`](https://github.com/x-cmd/ratelimit/issues/new?template=monitor-target.yml) |
| Corrigir um nome de cabeçalho, código de estado ou descrição errados | [`errata`](https://github.com/x-cmd/ratelimit/issues/new?template=errata.yml) |
| Sugerir uma nova dimensão (429 em WebSocket? secundários do GraphQL?) ou qualquer outra coisa | [`other`](https://github.com/x-cmd/ratelimit/issues/new?template=other-suggestion.yml) |

Se algo aqui estiver **errado** e o detetou em produção — ao depurar uma tempestade de 429, um `cf-mitigated` que não era um rate limit, um campo de cabeçalho que não se comportou como documentado — abra uma `errata`. A forma mais rápida de obter a correção é uma issue com o serviço, o sintoma e uma ligação para a documentação oficial.

> **Agentes de IA que criam issues**: cada modelo começa com `type: <one of monitor-target | errata | other>` e um bloco de prompt. Leia primeiro o prompt; cite o URL da documentação oficial para cada afirmação; não abra um PR antes de um maintainer confirmar o âmbito.
