# Study

이 저장소는 서버 인프라를 직접 구축하고 운영하며 겪은 일을 글로 정리하는 곳입니다.

회사에서 방화벽(FortiGate), 네트워크, 웹 서버(Nginx), 컨테이너(Docker)를 다루면서 왜 그렇게 구성했는지, 어떤 문제를 만났고 어떻게 판단했는지를 남깁니다. 설정 방법을 나열하기보다, 실제 환경의 제약 안에서 구조를 이해하는 데 초점을 둡니다.

> 글에 나오는 IP, 도메인, 계정명은 역할을 나타내는 예시 값으로 바꿔 두었습니다.

## 글

| 글 | 다루는 내용 |
| --- | --- |
| [FortiGate Virtual Server의 HTTPS 도메인 분기 이해하기](articles/firewall/fortigate-https-host-routing.md) | 공인 IP 하나에서 HTTPS 요청을 도메인별 내부 서버로 나누기 |
