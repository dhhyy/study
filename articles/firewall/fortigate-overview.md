---
title: "FortiGate 대략적인 구성"
type: article
status: published
updated: 2026-12-23
tags:
  - network
  - infrastructure
published_url: https://github.com/dhhyy/study/blob/develop/articles/firewall/fortigate-overview.md
aliases: ["FortiGate 대략적인 구성"]
---
# FortiGate 대략적인 구성

방화벽 설정 하나하나를 보기 전에, 이 FortiGate가 어떤 원칙으로 구성되어 있고 회사망과 어떤 관계에 있는지 먼저 정리한다.

## 구성 원칙

1. **SSH 접속**은 외부 포트 하나를 내부 서버 하나에 연결하고, 접속을 허용할 출발지를 제한한다.
2. **웹 서비스**는 서비스마다 포트를 여는 대신 도메인으로 구분한다. 요청은 FortiGate가 받고, FortiGate와 Nginx의 전달 규칙에 따라 도메인별 서비스로 전달된다.

> 글에 나오는 `PUBLIC_IP`, `COMPANY_EGRESS_IP`, `DEV_SERVER_01_IP`, `OPERATIONS_SUBNET`, `DEV_SUBNET` 같은 값은 실제 주소 대신 쓴 역할 이름이다. 포트 번호도 전달 관계를 설명하기 위한 예시다.

## 다루지 않는 것

서버들은 Proxmox로 나눈 인스턴스이지만, 이 글에서는 그 구성은 생각하지 않는다. 각 인스턴스는 내부 IP를 하나씩 가지고 있고, FortiGate의 포트포워딩으로 그 내부 IP에 접속한다고만 보면 된다.

통신사 회선 수와 상위 장비의 연결 방식도 다루지 않는다. 개발에 쓰는 회선은 1개다.

## 구성도 (축약)

먼저 회사 PC가 있는 망과, 새로 도입한 방화벽 뒤의 망을 나누어 본다.

같은 회사 장비라도 서로 다른 방화벽 뒤에 있고 두 사설망 사이에 연결 경로가 없다면, 내부 IP로 바로 통신할 수 없다. 지금이 그런 상황이다. 현재 네트워크의 논리적 구성은 다음과 같다.

```text
기존 회사망 쪽 인터넷 경계
└─ 기존 회사 방화벽 / 공인 출구 COMPANY_EGRESS_IP
   └─ 회사 PC, 기존 Git·Jenkins 등

웹팀 서버망 쪽 인터넷 경계
└─ FortiGate / 공인 IP PUBLIC_IP
   ├─ WAN(port1): 외부 요청 진입
   ├─ INT(port2): OPERATIONS_SUBNET 기존 운영·서버망
   └─ DEV(port3): DEV_SUBNET 신규 개발망
```

그래서 회사 PC에서 개발 서버에 접속할 때도 회사망의 공인 출구로 나가서, FortiGate의 `PUBLIC_IP`로 다시 들어오는 경로를 탄다. 다음 글에서는 이 경로를 만드는 VIP와 방화벽 정책을 다룬다.
