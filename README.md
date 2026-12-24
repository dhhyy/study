# Study

이 저장소는 서버 인프라를 직접 구축하고 운영하며 겪은 일을 글로 정리하는 곳입니다.

회사에서 방화벽(FortiGate), 네트워크, 웹 서버(Nginx), 컨테이너(Docker)를 다루면서 왜 그렇게 구성했는지, 어떤 문제를 만났고 어떻게 판단했는지를 남깁니다. 설정 방법을 나열하기보다, 실제 환경의 제약 안에서 구조를 이해하는 데 초점을 둡니다.

> 글에 나오는 IP, 도메인, 계정명은 역할을 나타내는 예시 값으로 바꿔 두었습니다.

## 방화벽 관리

[README](articles/firewall/README.md)

- [FortiGate 대략적인 구성](articles/firewall/fortigate-overview.md) — 구성 원칙과 회사망·서버망 구성도
- [FortiGate VIP 구성과 방화벽 정책](articles/firewall/fortigate-vip-policy.md) — SSH 포트포워딩 VIP와 방화벽 정책 등록

## Mosquitto 운영

[README](articles/mosquitto/README.md)

## VM 관리

[README](articles/vm/README.md)

## Terraform

[README](articles/terraform/README.md)

## 운영 도구 제작

[README](articles/ops-tools/README.md)

## Docker

[README](articles/docker/README.md)
