# 박정민 · Backend Developer

**결제·정산과 커머스 백엔드를 개발합니다.**

PG사에서 글로벌 간편결제 연동과 정산·환불을 개발했고, 현재는 해외 구매대행 서비스의 결제·리워드와 AI 채팅 백엔드를 개발하고 있습니다.

## 수행 프로젝트

| 프로젝트 | 담당 업무 |
| --- | --- |
| **Koncierge 해외 구매대행 플랫폼** · 디브릭스랩스 | 결제 세션·리워드 원장, 국가별 가격 산정·부분 환불, AI 채팅 백엔드 설계·개발 |
| **글로벌 간편결제 연동 및 정산·환불** · 아이엘케이코리아 | WeChat Pay·Alipay+ Open API 및 EMVCo QR 연동, 가맹점 오픈, 정산·환불 배치 개발 |

## 기술 블로그

| 글 | 다룬 내용 |
| --- | --- |
| [사진 업로드 API: UX 설계 판단에서 성능 최적화까지](https://velog.io/@pjm6401/냉비서-프로젝트-성능개선1) | 업로드 흐름 개선 · k6·Grafana로 응답 시간 **19초 → 0.2초** 확인 |
| [Refresh Token 디바이스 세션 관리 재설계](https://velog.io/@pjm6401/냉비서-프로젝트-Refresh-Token-재설계) | 기기별 세션 분리와 토큰 재사용 탐지 |
| [Spring Batch ItemReader No Offset 커스터마이징](https://velog.io/@pjm6401/Spring-Batch-커스텀-ItemReader) | 마지막 ID 기준으로 조회 · 50만 건을 페이지당 1만 건씩 조회한 테스트에서 **읽기 시간 약 80% 단축** |
| [Spring MVC vs WebFlux: 커널 레벨 동시성 분석](https://velog.io/@pjm6401/Spring-MVC-vs-WebFlux-동시성-처리) | epoll과 논블로킹 I/O를 중심으로 요청 처리 방식 비교 |

## 기술 스택

**Backend**

![Java](https://img.shields.io/badge/Java_17-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![Spring Batch](https://img.shields.io/badge/Spring_Batch-6DB33F?style=flat-square&logo=spring&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square&logo=springsecurity&logoColor=white)
![JPA](https://img.shields.io/badge/JPA/Hibernate-59666C?style=flat-square&logo=hibernate&logoColor=white)
![QueryDSL](https://img.shields.io/badge/QueryDSL-0095D5?style=flat-square)
![MyBatis](https://img.shields.io/badge/MyBatis-000000?style=flat-square)

**Database**

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)

**Infra & CI/CD**

![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)
![k3s](https://img.shields.io/badge/k3s-FFC61C?style=flat-square&logo=k3s&logoColor=black)

**Monitoring**

![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat-square&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white)
![Elastic Stack](https://img.shields.io/badge/ELK_Stack-005571?style=flat-square&logo=elastic&logoColor=white)
![k6](https://img.shields.io/badge/k6-7D64FF?style=flat-square&logo=k6&logoColor=white)
