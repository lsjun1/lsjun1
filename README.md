# lsjun1 · MES / 스마트팩토리 개발

설비에서 올라오는 기록이 생산실적과 품질 판단에 어떻게 쓰이는지에 관심이 있습니다. Java와 Spring Boot로 생산 데이터를 처리하고, React로 작업자가 기록을 확인하고 보정할 수 있는 화면을 만듭니다.

## [Trace MES](https://github.com/lsjun1/trace-mes) · 개인 프로젝트

**통신이 끊긴 30분 동안 생산된 240개를 어느 시간대에 기록해야 할까요?**

가상 사출 공장의 생산실적 추적 시스템을 설계하고 구현했습니다. 누적 카운터를 받아 중복 신호를 걸러내고, 시간대 배분이 불확실할 때는 원본을 보존한 채 보정 요청과 승인을 기록합니다.

| 확인할 내용 | 구현 근거 |
| --- | --- |
| 수신 공백 전후에 총생산량 936개 유지 | [시나리오와 결과](https://github.com/lsjun1/trace-mes#readme) |
| 같은 설비의 동시 작업과 중복 집계 방지 | [서비스 계층](https://github.com/lsjun1/trace-mes/blob/main/backend/src/main/java/dev/tracemes/MesService.java) |
| 자기 승인 거부, 포장량 제한, LOT 역추적 | [통합 테스트](https://github.com/lsjun1/trace-mes/blob/main/backend/src/test/java/dev/tracemes/MesIntegrationTest.java) |

Java 17 · Spring Boot · PostgreSQL · React · TypeScript

## [AI 경주 히스토리 트래블](./Dal_bbam/README.md) · 팀 프로젝트

FE-B 담당으로 세 화면을 컴포넌트로 분리하고 커뮤니티 기능을 확장했습니다. 후기를 꿀팁으로 바꿀 때 기존 별점이 남지 않도록 요청 데이터를 구분하고 테스트했습니다.

[화면 구조 개선 PR #2](https://github.com/yunjae305/Dal_bbam/pull/2) · [커뮤니티와 테스트 PR #4](https://github.com/yunjae305/Dal_bbam/pull/4)
