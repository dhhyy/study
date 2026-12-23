---
title: "FortiGate VIP 구성과 방화벽 정책"
type: article
status: published
updated: 2026-12-23
tags:
  - network
  - infrastructure
published_url: https://github.com/dhhyy/study/blob/develop/articles/firewall/fortigate-vip-policy.md
aliases: ["FortiGate VIP 구성과 방화벽 정책"]
---
# FortiGate VIP 구성과 방화벽 정책

새 서버망이 생기면서 접속 방법을 정리할 필요가 생겼다. 방화벽을 계속 만지는 사람에게는 당연한 내용이지만, 서비스 개발에 집중하는 개발자에게는 헷갈리기 쉽다. 게다가 인프라가 Docker로 되어 있어서 컨테이너의 내부 포트와 외부 포트 개념까지 겹치면 더 이해하기 어렵다. 그래서 SSH 접속을 예로 VIP와 방화벽 정책을 정리해 둔다.

## FortiGate VIP 구성

FortiGate의 VIP(Virtual IP)는 외부에서 받은 주소를 내부 주소로 연결하는 설정이다. 그중 포트포워딩을 사용하는 VIP는 외부 IP·프로토콜·포트를 내부 IP·포트에 대응시킨다. 외부 포트와 내부 서비스 포트가 같을 필요는 없다.

| 외부에서 접속할 주소          | 내부 전달 대상                  | 용도           |
| -------------------- | ------------------------- | ------------ |
| `PUBLIC_IP:2223/TCP` | `DEV_SERVER_01_IP:22/TCP` | 개발 서버 1의 SSH |
| `PUBLIC_IP:2224/TCP` | `DEV_SERVER_02_IP:22/TCP` | 개발 서버 2의 SSH |

회사 PC에서 개발 서버 2에 SSH로 접속하면 요청은 이렇게 흘러간다.

```text
회사 PC
  → 회사망의 인터넷 출구
  → FortiGate WAN: PUBLIC_IP:2224/TCP
  → 포트포워딩 VIP
  → DEV 서버: DEV_SERVER_02_IP:22/TCP
```

여기에 Docker가 들어가면, 서버 포트에서 컨테이너 포트로 한 번 더 전달되는 단계가 생긴다.

## 방화벽 정책 등록

VIP가 전달 대상을 정했다면, 방화벽 정책은 어떤 출발지의 요청을 어느 인터페이스로 통과시킬지 결정한다. VIP를 만들었다고 접근까지 허용되는 것은 아니다. 이 글에서 다루는 일반적인 VIP 정책 구성에서는 해당 VIP를 방화벽 정책의 목적지로 연결한다.

회사에서만 개발 서버의 관리 접속을 허용하려면, 회사망의 공인 출구인 `COMPANY_EGRESS_IP`를 허용 출발지로 제한하는 조건도 함께 반영해야 한다. 이 제한은 회사망과 서버망 사이에 사설 경로를 만드는 설정이 아니라, WAN으로 들어오는 요청 중 통과시킬 출발지를 정하는 설정이다.

| 확인 항목            | 이 예시에서 살펴볼 내용                               |
| ---------------- | ------------------------------------------- |
| 진입 인터페이스         | 회사 PC의 요청이 WAN(port1)으로 들어오는가               |
| 목적지 인터페이스        | 실제 서버가 연결된 DEV(port3)로 전달되는가                |
| Source           | 회사 공인 출구 등 허용할 출발지로 제한되어 있는가                |
| Destination      | 대상 서버의 SSH 포트포워딩 VIP를 참조하는가                 |
| Service / Action | VIP의 변환 설정에 맞는 프로토콜·포트가 허용되는가               |
| 내부 서비스와 응답 경로    | 서버에서 SSH를 수신하고, 응답이 FortiGate를 거쳐 돌아갈 수 있는가 |

기존 정책이 `WAN → INT(port2)`용인데 새 서버는 DEV에 있다면, 내부 IP만 추가하는 것으로 충분하지 않을 수 있다. 주소 객체, VIP의 외부 인터페이스와 정책의 진입·목적지 인터페이스를 함께 확인해야 한다.
