---
title: "방화벽 운영 경험"
type: article
status: published
updated: 2026-12-23
tags:
  - network
  - infrastructure
published_url: https://github.com/dhhyy/study/blob/develop/articles/firewall/README.md
aliases: ["방화벽 운영 경험"]
---
# 방화벽 운영 경험

새 프로젝트의 서버를 구축하면서 기존 회사망과 분리된 서버망을 만들고, 그 앞에 FortiGate를 도입했다. 이 디렉토리는 이 방화벽을 운영, 관리하면서 정리가 필요하다고 느낀 것들을 모아놓은 것이다. 

기본 운영 규칙은 하나다. 외부 요청은 FortiGate에서 받아 필요한 서비스로 전달하고, 관리 접속에는 허용된 출발지에서만 접근할 수 있도록 정책을 둔다.

```text
                   Internet
                      │
               WAN (PUBLIC_IP)
                      │
             ┌─────────────────┐
             │  FortiGate 120G │
             │ Routing / NAT   │
             │ Firewall Policy │
             └────┬───────┬────┘
                  │       │
          INT (port2)   DEV (port3)
                  │       │
   OPERATIONS_GATEWAY   DEV_GATEWAY
                  │       │
   OPERATIONS_SUBNET   DEV_SUBNET
                  │       │
           기존 서버망   신규 개발망
```

> 그림의 IP는 역할 이름으로 바꿔 두었다.

새로 구축된 방화벽 뒤에는 외부로 오픈된 실제 운영 서비스 하나, 그 서비스를 개발하기 위한 개발 인스턴스 하나, 이렇게 구성이 되어 있다. 

(개발 인스턴스에는 인프라 관련 모니터링 서버가 별도로 존재한다. mqtt는 아직 별도의 서버로 분리하기 전이며, 컨테이너로 운영된다)

즉, 기존 회사망과는 분리가 되는 구성이다. 즉! 회사 pc에서 해당 서버에 접속을 할 때도, 엄밀히 이야기하면 새로 구축된 방화벽을 타고 접속을 하는 것이므로(회사망과 서버망은 서로 다른 방화벽 뒤에 있다), 공인 IP를 통해 접속을 하게 되는 것이 되며, 밖으로 한 번 나갔다가 들어오는 셈이다.

보통 이런 경우 회사망과 새로운 서비스 망을 직접 연결하는 vpn 구성을 많이 사용을 하는데, 모종의 이유로 그렇게 하지 않고, 앞으로 당분간 이 불편한 구성을 유지해야 할 것 같다. 또한 이 환경에서는 사설망이 아니므로, 공인 아이피를 사용해야하므로, 개발에 필요한 서비스들을 하나 하나 VIP를 통해 구성을 해줘야하며, 이용자는 공인 아이피와 포트 조합으로 접속을 해야한다. 

불편하긴 하지만 직접 방화벽을 만져보고, 보안 패치도 해보고, 업데이트도 해보고, https 처리도 해보고, virtual server도 운영해보고 하면서 많은 것들을 배웠기 때문에, 하나 하나 글로 남겨보려고 한다.

## 글

1. [FortiGate 대략적인 구성](fortigate-overview.md)
2. [FortiGate VIP 구성과 방화벽 정책](fortigate-vip-policy.md)
