# lsjun1 · MES / 스마트팩토리 개발

**희망 직무: 제조 MES·스마트팩토리 백엔드 개발**

설비에서 올라오는 기록이 생산실적과 품질 판단에 어떻게 쓰이는지에 관심이 있습니다. Java와 Spring Boot로 생산 데이터를 처리하고, React로 작업자가 기록을 확인하고 보정할 수 있는 화면을 만듭니다. 현장 데이터가 틀어질 수 있는 조건을 먼저 정하고, 그 조건을 테스트로 남기는 방식으로 개발합니다.

## 프로젝트 한눈에 보기

| 프로젝트 | 구분 | 내 역할 | 직무와의 연결 |
| --- | --- | --- | --- |
| [Trace MES](https://github.com/lsjun1/trace-mes) | **대표작** · 개인 프로젝트 | 설계·백엔드·프론트·테스트 전부 | 생산실적 집계, 보정 승인, LOT 추적 |
| [MES/POP 시뮬레이터](https://github.com/lsjun1/mes-pop-simulator) | 수업 과제 · 개인 | 전부 | 생산현황·장애·보정 화면, Trace MES의 출발점 |
| [내 경로 도로 위험 리포트](./Journey_Capstone/README.md) | 캡스톤디자인 · 4인 팀 | 모델·엔진 담당 | 잡음 있는 현장 데이터 정제, 근거와 한계를 남기는 검증 |
| [AI 경주 히스토리 트래블](./Dal_bbam/README.md) | 팀 프로젝트 | 프론트엔드(FE-B) 일부 | 상태 변경 시 데이터 정합성, PR과 테스트로 협업 |

## [Trace MES](https://github.com/lsjun1/trace-mes) · 개인 프로젝트

**통신이 끊긴 30분 동안 생산된 240개를 어느 시간대에 기록해야 할까요?**

가상 사출 공장의 생산실적 추적 시스템을 설계하고 구현했습니다. 누적 카운터를 받아 중복 신호를 걸러내고, 시간대 배분이 불확실할 때는 원본을 보존한 채 보정 요청과 승인을 기록합니다. MES/POP 과제에 있던 장애 검색과 해결 시각 기록을 가져와 재조사 이력과 동시 수정 충돌 방지까지 추가했습니다.

| 확인할 내용 | 구현 근거 |
| --- | --- |
| 수신 공백 전후에 총생산량 936개 유지 | [시나리오와 결과](https://github.com/lsjun1/trace-mes#readme) |
| 같은 설비의 동시 작업과 중복 집계 방지 | [서비스 계층](https://github.com/lsjun1/trace-mes/blob/main/backend/src/main/java/dev/tracemes/MesService.java) |
| 자기 승인 거부, 포장량 제한, LOT 역추적 | [통합 테스트](https://github.com/lsjun1/trace-mes/blob/main/backend/src/test/java/dev/tracemes/MesIntegrationTest.java) |
| 해결 후 재조사, 오래된 화면의 덮어쓰기 방지 | [현장 조사 티켓 기록](https://github.com/lsjun1/trace-mes/blob/main/docs/ticket-review.md) |

Java 17 · Spring Boot · PostgreSQL · React · TypeScript · 자동화 테스트 48개

## [MES/POP 생산현황 관리 시뮬레이터](https://github.com/lsjun1/mes-pop-simulator) · 수업 과제

C# WinForms로 자동차 전장·PCB 조립 라인의 생산현황, 시간대별 UPH, 장애, 실적 보정, 자재 Lot 추적을 9개 화면으로 만들었습니다. 모의 데이터와 수동 검증의 한계를 확인하고 Trace MES로 옮겨 갔습니다.

## [내 경로 도로 위험 리포트](./Journey_Capstone/README.md) · 캡스톤디자인 팀 프로젝트

공공데이터로 전국 도로 구간 156만 개의 사고 위험을 추정하고, 운전자가 달린 경로에 대한 리포트를 만드는 서비스입니다. **모델·엔진 담당**으로 데이터 파이프라인, 위험 모델, GPS 맵매칭과 엔진 버전 관리를 맡았습니다. 최근 사고가 없던 구간에서 다음 2년 사고를 기존 방식보다 더 많이 짚었습니다(상위 20% 포착 42.4% → 64.1%). 팀 저장소는 비공개라 담당 범위와 검증 결과만 정리했습니다.

## [AI 경주 히스토리 트래블](./Dal_bbam/README.md) · 팀 프로젝트

FE-B 담당으로 세 화면을 컴포넌트로 분리하고 커뮤니티 기능을 확장했습니다. 후기를 꿀팁으로 바꿀 때 기존 별점이 남지 않도록 요청 데이터를 구분하고 테스트했습니다.

[화면 구조 개선 PR #2](https://github.com/yunjae305/Dal_bbam/pull/2) · [커뮤니티와 테스트 PR #4](https://github.com/yunjae305/Dal_bbam/pull/4)

## 기술

**주력** Java 17 · Spring Boot · PostgreSQL · React · TypeScript
**경험** C# WinForms · Python(pandas, LightGBM) · Next.js · FastAPI 연동 · Git/GitHub PR 협업

팀 프로젝트에서는 제가 맡은 부분만 기여로 표시했습니다. 개인 프로젝트에는 AI 개발 도구(Codex, Claude Code)를 활용했고, 각 README에 사용 범위를 밝혔습니다.
