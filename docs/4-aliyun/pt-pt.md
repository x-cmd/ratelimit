---
x-title: Rate limits da OpenAPI da Aliyun — 100 QPS por predefinição e os códigos de erro Throttling
x-desc: O rate limit predefinido de 100 QPS por utilizador da OpenAPI da Aliyun; limites mais baixos específicos de alguns produtos (ECS/RAM/CDN); os códigos de erro alheios à RFC 6585 `Throttling.User / Throttling.Api / Throttling.CloudBox`; notas de implementação no cliente.
x-sidebar: Rate limits da Aliyun
x-keywords: aliyun, ratelimit, qps, openapi, throttling, código de erro, ecs, ram, cdn
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits da OpenAPI da Aliyun'
      inLanguage: 'pt-PT'
      about: 'Rate limits por produto e códigos de erro da OpenAPI da Aliyun'
---

# Rate limits da OpenAPI da Aliyun

O rate limiting da Aliyun difere do da Cloudflare e do GitHub num ponto essencial: **não há o cabeçalho `Retry-After` normalizado pela RFC 6585**. A Aliyun utiliza um esquema próprio de códigos de erro para distinguir o nível de rate limit atingido, e os clientes têm de analisar o corpo da resposta para tratar cada nível.

## Limite global predefinido

| Campo | Valor | Âmbito |
| --- | --- | --- |
| QPS predefinido | **100** | por utilizador, por API |
| Janela | 1 segundo | deslizante |

A maioria dos endpoints da OpenAPI segue esta predefinição. Mas **algumas APIs publicam um limite específico mais baixo** — não se pode assumir que "100 QPS se aplicam universalmente".

## Limites específicos por produto (verificação de CI pendente)

| Produto / API | Limite predefinido | Notas |
| --- | --- | --- |
| ECS `CreateInstance` | 60 / minuto | As operações de criação têm normalmente limites mais baixos |
| ECS `RunCommand` | mais baixo | A execução de comandos tem controlos adicionais |
| RAM (utilizadores / grupos) | variável | O RAM tem normalmente a sua própria quota |
| Atualização / pré-carregamento da CDN | 100 / dia por domínio | As operações de escrita têm limites diários |

> ⚠️ Os números acima estão todos marcados como `verified: false` — o scraper de CI tem de obter a documentação oficial de cada produto e fazer a verificação cruzada antes da publicação. **Confirme sempre na página do produto em vigor antes de lançar uma integração.**

## Esquema de códigos de erro (não segue a RFC 6585)

A OpenAPI da Aliyun NÃO devolve HTTP 429 para o rate limiting. Quando o limite é acionado, devolve `HTTP 400` ou `HTTP 403`, com o campo `Code` no corpo da resposta a indicar o nível atingido:

```json
{
  "RequestId": "...",
  "HostId": "...",
  "Code": "Throttling.User",
  "Message": "..."
}
```

Os três valores de `Code`:

| Code | Causa |
| --- | --- |
| `Throttling.User` | Rate limit por utilizador atingido |
| `Throttling.Api` | Rate limit global da API atingido (outros tenants também estão a chegar ao máximo) |
| `Throttling.CloudBox` | Rate limit por instância / por região atingido |

**Principal armadilha**: os clientes não podem decidir se devem repetir o pedido apenas com base no estado HTTP — é necessário analisar o campo `Code` do corpo.

## Notas de implementação no cliente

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

Três aspetos a ter em atenção:

1. **Ramifique com base no campo `Code`.** `Throttling.User` (nível do utilizador) recupera em 1 segundo; `Throttling.Api` (nível da API) precisa de mais tempo; `Throttling.CloudBox` (nível do recurso) pode precisar de dezenas de segundos.
2. **Distinga a predefinição do produto do limite real.** 100 QPS é a predefinição, mas alguns produtos (criação no ECS, RDS, SLB) têm limites próprios mais baixos. Mantenha os valores reais por produto em `data/aliyun.yaml`.
3. **Não conte com `Retry-After`.** A Aliyun não o emite; analisar o campo `Code` é a única via fiável.

## Principais diferenças face à Cloudflare / GitHub

| Campo | Cloudflare | GitHub | Aliyun |
| --- | --- | --- | --- |
| Código de estado HTTP | 429 | 429 | 400 / 403 |
| Detalhe do erro | cabeçalho `Retry-After` | cabeçalhos `X-RateLimit-*` | campo `Code` no corpo |
| Quota uniforme entre produtos? | sim (1200/5min) | parcial (core 5000, search 30) | não (por produto) |

## Ligações de referência

- Rate limits da API do ECS: <https://help.aliyun.com/document_detail/25485.html>
- Limites gerais da OpenAPI: consulte a secção "Limites de utilização" de cada produto
- Limites da API do RAM: consulte a documentação do produto RAM

Os números específicos têm de ser escritos em `data/aliyun.yaml` pelo scraper de CI.

## Fontes

- Documentação geral sobre os rate limits da OpenAPI: <https://help.aliyun.com/document_detail/146726.html>
- Rate limits da API do ECS: <https://help.aliyun.com/document_detail/25485.html>
- Limites da API do RAM: consulte o índice da documentação do produto RAM <https://help.aliyun.com/product/28625.html>
- Limites de atualização / pré-carregamento da CDN: <https://help.aliyun.com/document_detail/27256.html>
- Referência dos códigos de erro (`Throttling.*`): <https://help.aliyun.com/document_detail/315526.html>
