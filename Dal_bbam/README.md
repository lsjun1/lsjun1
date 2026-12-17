# AI 경주 히스토리 트래블 · 커뮤니티 개발 기록

[팀 저장소 및 실행 안내](https://github.com/yunjae305/Dal_bbam#readme) · [화면 분리 PR #2](https://github.com/yunjae305/Dal_bbam/pull/2) · [커뮤니티 PR #4](https://github.com/yunjae305/Dal_bbam/pull/4)

2026년 7~8월 병합된 두 PR을 기준으로 정리한 **lsjun1의 FE-B 기여 기록**입니다. 팀은 경주 관광지를 탐색하고 여행 코스를 추천받는 모바일 웹 앱을 개발했습니다. 저는 기존 화면 구조를 정리하고 여행자가 후기를 찾고 공유하는 과정을 개선했습니다.

## 1. 기능별로 화면 분리

여러 화면이 들어 있던 `travel-mvp-app.tsx`에서 스탬프 투어, AI 코스, 여행 카트를 각각 컴포넌트로 분리했습니다. 기존 인증과 백엔드 API를 유지하면서 화면 단위로 UI 변경을 검토할 수 있게 했습니다. AI 코스에서 제 작업 범위는 화면 분리와 UI 통합입니다.

## 2. 글이 보이지 않는 이유에 따라 다른 동작 제공

[목록 구현](https://github.com/yunjae305/Dal_bbam/blob/8d80470c4ac668674c390cfd0e9d3bcc22b05406/src/frontend/components/travel/community-screen.tsx) · [사용자 흐름](https://github.com/yunjae305/Dal_bbam/blob/8d80470c4ac668674c390cfd0e9d3bcc22b05406/docs/ui-ux/community/user-flow.md) · [팀 검토용 화면 시안](https://github.com/yunjae305/Dal_bbam/blob/8d80470c4ac668674c390cfd0e9d3bcc22b05406/docs/ui-ux/community/images/community-list-concept.png)

| 상황 | 화면과 동작 |
| --- | --- |
| 데이터를 불러오는 중 | 카드 형태의 로딩 표시와 진행 안내를 노출합니다. |
| 검색 결과가 없음 | 다른 검색어를 안내하고 검색어·카테고리·북마크 조건을 한 번에 해제합니다. |
| 요청 실패 | 오류 안내와 재시도 버튼을 제공합니다. |

제목·본문·작성자 검색을 지원하고, [작성·수정 화면](https://github.com/yunjae305/Dal_bbam/blob/8d80470c4ac668674c390cfd0e9d3bcc22b05406/src/frontend/components/travel/community-post-editor.tsx)과 [상세 화면](https://github.com/yunjae305/Dal_bbam/blob/8d80470c4ac668674c390cfd0e9d3bcc22b05406/src/frontend/components/travel/community-detail-screen.tsx)을 추가했습니다.

## 3. 후기의 별점이 꿀팁에 남지 않도록 처리

별점 5점짜리 후기를 꿀팁으로 바꿀 때 입력창만 숨기면 저장된 별점이 남을 수 있습니다. 이 경우 기존 값을 지우겠다는 의도를 수정 요청에 담았습니다.

| 사용자 행동 | 편집기가 보내는 요청 | 검증 항목 |
| --- | --- | --- |
| 꿀팁 새로 작성 | POST 본문에서 `rating` 생략 | 해당 속성이 없는지 검사 |
| 기존 후기를 꿀팁으로 변경 | PATCH 본문에 `rating: null` 전달 | 카테고리 변경과 별점 초기화 확인 |

[편집기 테스트](https://github.com/yunjae305/Dal_bbam/blob/8d80470c4ac668674c390cfd0e9d3bcc22b05406/src/frontend/components/travel/community-post-editor.test.tsx#L43-L82)에서는 모의 요청 본문을 검사했습니다. [API 테스트](https://github.com/yunjae305/Dal_bbam/blob/8d80470c4ac668674c390cfd0e9d3bcc22b05406/src/app/api/community/%5Bid%5D/route.test.ts)에서는 꿀팁 전환 시 별점 초기화, 비로그인 수정 거부, 콘텐츠 검사 서비스 장애 시 수정 중단 등을 확인했습니다.

## 검증 범위와 다음 단계

PR #4에 기록한 결과는 타입 검사와 빌드 성공, 테스트 파일 20개에서 51개 테스트 통과입니다. 프로젝트 전체 테스트 실행 결과입니다. 당시 실제 Supabase 환경에서 전체 흐름을 연속 검증하지는 못했습니다.

다음 검증에서는 테스트 계정으로 후기 작성 → 상세 조회 → 꿀팁으로 수정 → 새로고침 후 별점 확인 → 북마크 → 삭제를 진행하고, 각 단계에서 화면과 저장값이 일치하는지 확인하겠습니다.
