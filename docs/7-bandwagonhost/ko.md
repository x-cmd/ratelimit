---
x-title: BandwagonHost rate limit — VPS 포트, 대역폭, 연결 수 제한
x-desc: "BandwagonHost VPS에서 rate limit에 해당하는 제약을 정리합니다. 기본 차단되는 아웃바운드 25번 포트(SMTP), 월간 대역폭 상한, 네트워크 포트 속도, 동시 연결 수의 소프트 제한, 공개 API rate limit 표의 부재를 다룹니다."
x-sidebar: BandwagonHost rate limit
x-keywords: bandwagonhost, vps, 25번 포트, smtp 대역폭, 연결 수 제한, it7 networks
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'BandwagonHost rate limit'
      inLanguage: 'ko'
      about: 'BandwagonHost의 VPS 수준 rate limit에 해당하는 제약'
---

# BandwagonHost rate limit — VPS 포트, 대역폭, 연결 수 제한

BandwagonHost(현재 IT7 Networks 소속)는 API 서비스가 아니라 **VPS 호스팅 업체**입니다. Cloudflare / GitHub / Vercel에 적용되는 "rate limit"이라는 틀은 여기에 완전히 들어맞지 않습니다. 대신 워크로드가 한계에 가까워지면 rate limit처럼 *체감되는* 연결 수준의 제약과 아웃바운드 트래픽 제약이 있습니다.

## 아웃바운드 25번 포트(SMTP) — 가장 중요한 제약

| 대상 | 제한 | 비고 |
| --- | --- | --- |
| 아웃바운드 TCP/25 (SMTP) | **기본 차단** | BandwagonHost TOS에 따라 모든 VPS 플랜에 적용 |

BandwagonHost VPS 인스턴스에서 "메일 서버가 이메일을 보내지 못하는" 문제를 겪는 가장 흔한 원인이 SMTP 송신 차단입니다. 이 차단은 IP 대역이 스팸 발송원으로 악용되는 것을 막기 위한 조치입니다.

**해결 방법:**

1. **지원팀에 차단 해제를 요청합니다.** 사용 목적(대량 메일이 아니라, 알려진 애플리케이션의 트랜잭션 이메일)을 설명해야 합니다. BandwagonHost는 고객별로 검토한 뒤 차단을 해제합니다. 가장 깔끔한 방법입니다.

2. **트랜잭션 이메일 서비스를 사용합니다.** SendGrid, Mailgun, Postmark, Amazon SES는 모두 SMTP 엔드포인트를 제공하며, VPS는 587번 포트(또는 TLS를 사용하는 465번 포트)로 접속합니다. 이 포트들은 차단되지 **않습니다**. 수신자에게 실제로 전달하는 일은 서비스 업체가 처리합니다.

3. **API 기반 서비스를 사용합니다.** Mailgun / Postmark / SendGrid / SES는 모두 SMTP를 전혀 사용하지 않는 HTTP API를 제공합니다. VPS가 HTTPS 호출을 보내면 서비스 업체가 이메일을 전달합니다.

아웃바운드 SMTP 직접 연결이 꼭 필요하다면 **차단 해제를 요청**하십시오. 사용자 지정 포트나 Gmail을 경유하는 SMTP 릴레이로 차단을 우회하려는 방식은 불안정하며 TOS 측면에서도 위험합니다.

## 대역폭 상한

| 플랜 등급 | 월간 아웃바운드 트래픽 | 네트워크 포트 |
| --- | --- | --- |
| 입문형 VPS (1 GB RAM, 20 GB SSD) | 1 TB / 월 | 1 Gbps |
| 중급 VPS (2 GB RAM, 40 GB SSD) | 2 TB / 월 | 1 Gbps |
| 특수 / 대형 플랜 | 플랜마다 다름 | 10 Gbps (일부) |

이 값들은 **소프트 상한**입니다. 한도에 가까워지면 BandwagonHost가 알려 주며, 대형 플랜에서는 초과 요금을 부과할 수 있습니다. 강제 속도 제한(hard throttling)은 일반적이지 않습니다.

BandwagonHost VPS에서 많은 트래픽을 처리한다면(외부 공개 서비스, 대용량 파일 호스팅) 월간 전송량을 모니터링하고 상한을 고려해 계획을 세우십시오.

## 동시 연결 수

| 대상 | 제한 | 비고 |
| --- | --- | --- |
| VPS당 동시 TCP 연결 수 | 다름, 소프트 상한 | 플랜에 따라 다르며 공개된 고정 수치 없음 |

BandwagonHost는 플랜별 연결 수 상한을 공개하지 않습니다. 실제로 병목이 되는 요소는 대개 다음과 같습니다.

- VPS의 RAM(연결마다 일정량의 커널 상태를 사용합니다).
- 공유 포트 속도(1 Gbps = HTTP/1.1 keepalive 기준 초당 동시 요청 약 10k).

워크로드가 연결 병목에 부딪히면 특정 상한을 올려 주기를 기대하기보다 **VPS 플랜을 업그레이드**하십시오.

## 제어판 API

VPS 인스턴스를 관리하는 BandwagonHost 클라이언트 영역에는 자체 내부 API rate limit이 있지만, **문서화되어 있지 않으며** **자동화 용도로는 권장되지 않습니다**. TOS에는 클라이언트 영역에 대한 자동화된 접근을 수동으로 검토한다고 명시되어 있습니다.

BandwagonHost VPS 인스턴스를 프로그래밍 방식으로 관리하려면, 사용 중인 플랜에서 지원하는 경우 **SolusVM API**(제어판 백엔드)를 사용하거나, **SSH와 구성 관리 도구**(Ansible, SaltStack, 일반 bash)로 VPS 안에서 직접 작업하십시오.

## BandwagonHost rate limit에서 다루지 않는 항목

이 문서는 다음 항목을 다루지 않습니다.

- DDoS 방어(BandwagonHost TOS에 따라 악용 신고는 사안별로 처리됩니다).
- 인바운드 트래픽(상한 없음. 호스팅 업체에서는 일반적입니다).
- CPU / RAM 제한(rate limit이 아니라 VPS 플랜 사양입니다).
- 스토리지 I/O 제한(플랜에 따라 다릅니다).

이는 별개의 사안이므로 자세한 내용은 BandwagonHost의 TOS와 플랜 비교를 확인하십시오.

## 출처

- 서비스 약관(25번 포트 차단, 대역폭 상한, TOS 집행):
  <https://bandwagonhost.com/terms.php>
- 플랜 및 요금(등급별 대역폭 상한, 포트 속도):
  <https://bandwagonhost.com/cart.php>
- 네트워크 및 데이터센터 정보:
  <https://bandwagonhost.com/>
- SolusVM API(제어판 백엔드) — 서드파티 문서:
  <https://docs.solusvm.com/>
- IT7 Networks(모회사):
  <https://www.it7.net/>

**검증 상태**: CI 스크레이퍼 대기 중입니다. 25번 포트 차단과 대역폭 상한은 TOS를 근거로 하며, 플랜별 수치는 실제 장바구니 페이지와 대조해 확인해야 합니다.
