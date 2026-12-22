---
x-title: Rate limits do BandwagonHost — porta do VPS, largura de banda e limites de ligações
x-desc: "Os equivalentes a rate limits ao nível do VPS no BandwagonHost: porta 25 de saída (SMTP) bloqueada por predefinição, limites mensais de largura de banda, velocidade da porta de rede, limites flexíveis de ligações concorrentes e a ausência de uma tabela pública de rate limits da API."
x-sidebar: Rate limits do BandwagonHost
x-keywords: bandwagonhost, vps, porta 25, largura de banda smtp, limite de ligações, it7 networks
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits do BandwagonHost'
      inLanguage: 'pt-PT'
      about: 'Equivalentes a rate limits ao nível do VPS no BandwagonHost'
---

# Rate limits do BandwagonHost — porta do VPS, largura de banda e limites de ligações

O BandwagonHost (atualmente parte da IT7 Networks) é um **fornecedor de alojamento VPS**, não um serviço de API. O conceito de "rate limit" que se aplica à Cloudflare / GitHub / Vercel não se adequa totalmente aqui — em vez disso, existem restrições ao nível das ligações e do tráfego de saída que *de facto* se comportam como rate limits se a carga de trabalho os puser à prova.

## Porta 25 de saída (SMTP) — a restrição principal

| Âmbito | Limite | Notas |
| --- | --- | --- |
| TCP/25 de saída (SMTP) | **bloqueada por predefinição** | Todos os planos VPS, segundo os termos de serviço do BandwagonHost |

A saída SMTP é o motivo mais frequente para se deparar com "o servidor de correio não consegue enviar e-mails" em instâncias VPS do BandwagonHost. O bloqueio existe para impedir que o espaço de endereços IP seja utilizado como fonte de spam.

**Alternativas:**

1. **Pedir o desbloqueio ao suporte.** Justifique o caso de utilização (e-mail transacional de uma aplicação conhecida, não envios em massa). O BandwagonHost analisa e desbloqueia cliente a cliente. É a via mais limpa.

2. **Utilizar um fornecedor de e-mail transacional.** SendGrid, Mailgun, Postmark, Amazon SES — todos disponibilizam endpoints SMTP aos quais o VPS se liga na porta 587 (ou 465 com TLS), que **não** está bloqueada. O fornecedor trata depois da entrega efetiva aos destinatários.

3. **Utilizar um fornecedor baseado em API.** Mailgun / Postmark / SendGrid / SES têm todos APIs HTTP que não utilizam SMTP. O VPS faz uma chamada HTTPS e o fornecedor entrega o e-mail.

Se precisar mesmo de SMTP de saída direto, **peça o desbloqueio** — tentar contornar o bloqueio com portas personalizadas ou SMTP relay através do Gmail é frágil, também face aos termos de serviço.

## Limites de largura de banda

| Nível do plano | Tráfego mensal de saída | Porta de rede |
| --- | --- | --- |
| VPS de entrada (1 GB RAM, 20 GB SSD) | 1 TB / mês | 1 Gbps |
| VPS intermédio (2 GB RAM, 40 GB SSD) | 2 TB / mês | 1 Gbps |
| Planos especiais / maiores | variável | 10 Gbps (alguns) |

São **limites flexíveis** — o BandwagonHost avisa quando o consumo se aproxima do limite e pode cobrar o excedente nos planos maiores. Não é habitual haver limitação rígida.

Se servir um volume significativo de tráfego a partir de um VPS do BandwagonHost (serviço público, alojamento de ficheiros grandes), monitorize a transferência mensal e planeie em função do limite.

## Ligações concorrentes

| Âmbito | Limite | Notas |
| --- | --- | --- |
| Ligações TCP concorrentes por VPS | variável, limite flexível | Depende do plano; não há um número fixo publicado |

O BandwagonHost não publica um limite de ligações por plano. Na prática, o estrangulamento costuma ser:

- A RAM do VPS (cada ligação consome algum estado no kernel).
- A velocidade da porta partilhada (1 Gbps = ~10k pedidos concorrentes/sec com HTTP/1.1 keepalive).

Se a carga de trabalho atingir um estrangulamento nas ligações, **mude para um plano VPS superior** em vez de esperar que aumentem um limite específico.

## API do painel de controlo

A área de cliente do BandwagonHost (onde se gerem as instâncias VPS) tem os seus próprios rate limits de API interna, mas estes **não estão documentados** e a sua utilização **é desaconselhada para automatização**. Os termos de serviço indicam explicitamente que o acesso automatizado à área de cliente é analisado manualmente.

Para gerir instâncias VPS do BandwagonHost por programação, **utilize a API do SolusVM** (o backend do painel de controlo), se estiver disponível no seu plano, ou **utilize SSH e ferramentas de gestão de configuração** (Ansible, SaltStack, bash simples) para executar o trabalho localmente no próprio VPS.

## O que os rate limits do BandwagonHost NÃO incluem

Este artigo não abrange:

- Proteção DDoS (os termos de serviço do BandwagonHost preveem o tratamento caso a caso das denúncias de abuso).
- Tráfego de entrada (sem limite; é normal num fornecedor de alojamento).
- Limites de CPU / RAM (são especificações do plano VPS, não rate limits).
- Limites de I/O de armazenamento (dependem do plano).

São questões distintas; consulte os termos de serviço e a comparação de planos do BandwagonHost para mais detalhes.

## Fontes

- Termos de serviço (bloqueio da porta 25, limites de largura de banda, aplicação dos termos): <https://bandwagonhost.com/terms.php>
- Planos e preços (limites de largura de banda por nível, velocidade da porta): <https://bandwagonhost.com/cart.php>
- Informações sobre a rede e os centros de dados: <https://bandwagonhost.com/>
- API do SolusVM (backend do painel de controlo) — documentação de terceiros: <https://docs.solusvm.com/>
- IT7 Networks (empresa-mãe): <https://www.it7.net/>

**Estado da verificação**: a aguardar o scraper de CI. O bloqueio da porta 25 e os limites de largura de banda derivam dos termos de serviço; os números por plano têm de ser cruzados com a página de encomenda em vigor.
