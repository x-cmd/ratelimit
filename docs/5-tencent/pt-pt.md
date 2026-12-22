---
x-title: Rate limits da Cloud API 3.0 da Tencent Cloud — 20 QPS por predefinição e cabeçalhos X-RateLimit-*
x-desc: A predefinição de 20 QPS por utilizador da Cloud API 3.0 da Tencent Cloud; os cabeçalhos `X-RateLimit-Limit / Remaining / Window` (os mais próximos do draft `RateLimit-*` da IETF entre os fornecedores de cloud chineses); e `DescribeApiRateLimit` para consultar a quota por programação.
x-sidebar: Rate limits da Tencent Cloud
x-keywords: tencent, ratelimit, qps, cloud api 3.0, x-ratelimit-limit, x-ratelimit-remaining, describleapiratelimit
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits da Cloud API 3.0 da Tencent Cloud'
      inLanguage: 'pt-PT'
      about: 'Rate limits e cabeçalhos de resposta da Cloud API 3.0 da Tencent Cloud'
---

# Rate limits da Cloud API 3.0 da Tencent Cloud

A Cloud API 3.0 da Tencent Cloud segue a abordagem "20 QPS por predefinição + cabeçalhos `X-RateLimit-*` normalizados" — entre os fornecedores de cloud chineses, é **a mais próxima do draft `RateLimit-*` da IETF**. O código de cliente fica mais limpo do que com a Aliyun e a abordagem é mais normalizada do que a da Cloudflare.

## Limite global predefinido

| Campo | Valor | Âmbito |
| --- | --- | --- |
| QPS predefinido | **20** | por utilizador, por API |
| Janela | 1 segundo | deslizante |
| Agregado ao nível da conta | 1,000 QPS | todas as APIs combinadas (típico) |

20 QPS é mais restritivo do que os 100 QPS da Aliyun. **O pressuposto de partida deve ser 20**, e não valores otimistas como 100 ou 200.

## Limites específicos por produto (verificação de CI pendente)

| Produto | Limite predefinido | Notas |
| --- | --- | --- |
| CVM (Cloud Virtual Machine) | normalmente 50–100 QPS | varia consoante a instância / região |
| CDB (Cloud Database) | normalmente 50 QPS | mais baixo nas operações de escrita |
| COS (Object Storage) | mais elevado | caminho de SDK independente |
| CDN | varia consoante o endpoint | atualização / pré-carregamento com limites diários |
| VPC | normalmente 50 QPS | |

Os números específicos exigem que `data/tencent.yaml` seja cruzado com `DescribeApiRateLimit` para verificação.

## Cabeçalhos de resposta (os mais próximos do draft `RateLimit-*` da IETF)

Na maioria dos endpoints, a API da Tencent Cloud devolve:

```http
X-RateLimit-Limit: 20
X-RateLimit-Remaining: 18
X-RateLimit-Window: 1
Retry-After: 1
```

- `X-RateLimit-Limit` — teto da janela atual (20)
- `X-RateLimit-Remaining` — chamadas restantes na janela
- `X-RateLimit-Window` — duração da janela em segundos
- `Retry-After` — segundos de backoff, apenas em 429

A nomenclatura é quase idêntica a `RateLimit-Limit / Remaining / Reset` da RFC 9745, apenas com o prefixo `X-`.

## `DescribeApiRateLimit`: consultar a quota por programação

A Tencent Cloud disponibiliza `DescribeApiRateLimit` para **ler a configuração real de quotas da sua conta** para cada API. É útil para:

- Antes do lançamento: consultar todas as APIs que serão utilizadas e confirmar os limites reais (e não o pressuposto predefinido de 20)
- Monitorização: execuções periódicas de `DescribeApiRateLimit` para acompanhar as quotas ao nível da conta e da API

```sh
tccli cam DescribeApiRateLimit \
  --ApiName "DescribeInstances"
```

Exemplo de resposta:

```json
{
  "ApiName": "DescribeInstances",
  "MaxRequestNum": 20,
  "Strategy": "RegionLevel",
  "WindowSeconds": 1
}
```

## Notas de implementação no cliente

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

Três notas:

1. **`Retry-After` é um número inteiro de segundos**, não uma cadeia HTTP-date.
2. **A janela é de 1 segundo.** Um único pedido falhado + 1 segundo de espera é geralmente suficiente. O backoff exponencial é desnecessário na Tencent; basta esperar e repetir.
3. **Utilize `X-RateLimit-Remaining` para controlar o orçamento.** Não repita pedidos para sondar a quota — um pedido falhado gasta uma unidade de quota.

## Principais diferenças face à Aliyun / Cloudflare / GitHub

| Campo | Cloudflare | GitHub | Aliyun | Tencent |
| --- | --- | --- | --- | --- |
| QPS predefinido | 1200/5min | 5000/hr | 100/sec | **20/sec** |
| Estado HTTP | 429 | 429 | 400/403 | 429 |
| Detalhe do erro | `Retry-After` | `X-RateLimit-*` | campo `Code` | `X-RateLimit-*` |
| Formato dos cabeçalhos | próprio | draft completo | nenhum | **o mais próximo do draft** |

## Ligações de referência

- Documentação geral sobre os rate limits da API: <https://cloud.tencent.com/document/product/301/30495>
- `DescribeApiRateLimit`: <https://cloud.tencent.com/document/api/306/7234>

Os números específicos têm de ser escritos em `data/tencent.yaml` pelo scraper de CI.

## Fontes

- Documentação geral sobre os rate limits da Cloud API 3.0: <https://cloud.tencent.com/document/product/301/30495>
- Referência da API `DescribeApiRateLimit`: <https://cloud.tencent.com/document/api/306/7234>
- Rate limits por produto (procure na documentação da API de cada produto, em "API Call Limits" ou "Usage Limits" — a documentação da Tencent Cloud designa-os normalmente por 调用限制 / 使用限制):
  - CVM: <https://cloud.tencent.com/document/product/213>
  - CDB: <https://cloud.tencent.com/document/product/236>
  - COS: <https://cloud.tencent.com/document/product/436>
  - VPC: <https://cloud.tencent.com/document/product/215>
