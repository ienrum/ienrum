## 채수혁 · Product / Full-Stack Engineer

비동기 상태가 꼬이거나 동시 요청이 겹치는 지점을 순수 상태 모델과 트랜잭션·큐로 분리해 테스트로 검증합니다.
웹·모바일 앱부터 Node.js 백엔드까지 직접 설계하고 스토어에 출시해 운영합니다.

- **Engineering Blog**: [ienrum.github.io](https://ienrum.github.io) · [Velog 아카이브 (30편)](https://velog.io/@ienrum/posts)
- **Featured Deep-Dive**: [비동기 통화 상태 꼬임과 매칭 취소 경합을 순수 상태머신(FSM)과 Effect Runner로 분리해 해결한 설계](https://ienrum.github.io/posts/callmachine-fsm-sse-race/)

### Selected Work

| 프로젝트 / 경력 | 스택 | 핵심 문제 해결 및 확인 링크 |
| --- | --- | --- |
| **하마랩 (K-Talk)**<br>인턴 2개월 후 정규직 전환 (`2026.03–10`)<br>*(SW마에스트로 17기 합격·정규직 전환으로 미참여)* | Flutter · Vue · TypeScript | 통화 상태 판단(`CallMachine.reduce`)과 SDK 호출(`CallEffectRunner`) 분리(단위 테스트 88건) 및 SSE 취소 경합 해결([설계 글](https://ienrum.github.io/posts/callmachine-fsm-sse-race/)). 전환 후 StoreKit 미완료 결제 복구, 종료 상태 단기 JWT 거절 경로(`ADR 0009`, 설계·경계 테스트 주도 · Kotlin AI 협업 검증), 21개 feature 의존성 테스트(`ADR 0022`) 적용 *(사내 비공개 저장소)* |
| **쿡박스 (CookBox)**<br>SNS 레시피→장보기 앱 (`2026`) | Expo RN · Supabase · Gemini JSON | 비로그인 7끼 식단·재료 추출·중복 제거·합산·가족 실시간 체크리스트 Google Play 배포. 빈 입력 환각 차단, 공유 진입 세션 복원 대기, 서버 무료 한도 일원화, 동시 체크 쓰기 직렬화(테스트 42건) · [Google Play](https://play.google.com/store/apps/details?id=kr.cookbox.app) · [소개](https://cookbox-kr.vercel.app/) |
| **Happy Flip · RN 앱 4종**<br>스토어 출시·운영 (`2025–2026`) | Unity(C#) · Expo RN | 직접 만든 물리 게임 `Happy Flip` Google Play `1,058+` 다운로드, RN 앱 4개 출시·정책·AdMob 업데이트 및 이벤트 로그·계측 구조 재설계 · [Happy Flip Play](https://play.google.com/store/apps/details?id=com.DumbleGame.HappyDumble) · [Mossbeat Play](https://play.google.com/store/apps/details?id=com.thirtyprojects.mossbeat) |
| **북키베어 (BookyBear)**<br>도서 API 비동기 큐 (`2025–2026`) | NestJS · BullMQ · Redis · k6 | 느린 외부 도서 API 병목을 `BullMQ(jobId: book-${isbn})` 큐로 분리 설계하고 AI 협업 구현의 코드 검토·부하 검증 주도. `2vCPU·2GB · 지연 180ms · k6 20명(6초)` 기준 **p95 `235.1ms→99.6ms`(57.6% 단축), 처리량 `99.8→249.2 req/s`(2.5배), 중복 잡 `1,129건` 차단** |
| **스터디 카피바라 (Study Cat)**<br>동시성 제어 백엔드 (`2026`) | NestJS · PostgreSQL · AWS | 회원 탈퇴와 학습 완료 동시 요청 시 계정 부활·교착 문제를 사용자별 PostgreSQL advisory 잠금 트랜잭션으로 차단(실DB 동시성 테스트 3건, `40P01` 0건). OpenAPI PR 검사·1분 주기 Lambda `/health` 감시 · [흐름 데모](https://study-cat-flow-demo.vercel.app/) |

### Open Source & Technical Writing

- **Engineering Blog ([ienrum.github.io](https://ienrum.github.io))**: [비동기 통화 상태 꼬임과 매칭 취소 경합을 순수 상태머신(FSM)과 Effect Runner로 분리해 해결한 설계](https://ienrum.github.io/posts/callmachine-fsm-sse-race/) (`2026.12`)
- **Velog Archive ([velog.io/@ienrum](https://velog.io/@ienrum/posts))**: NestJS Exception Filter, BookyBear CI/CD, TypeScript, MSW 등 기술 글 30편
- **TanStack Query PR [#7260](https://github.com/TanStack/query/pull/7260)** (`2024.04` 병합): `useQuery` `initialData` 자동완성 버그를 TypeScript 오버로드 선언 순서 교정으로 해결
- **Picky (Nodak-FE) [병합 PR 4건](https://github.com/nodak-v2/Nodak-FE/pulls?q=author%3Aienrum)**: `Next.js · MSW` 서버·브라우저 모킹 분리 등 협업 PR 병합

### Core Stack

- **Backend · Data**: Node.js (NestJS) · PostgreSQL (Advisory Lock · RLS) · Redis (BullMQ) · Supabase
- **Frontend · Mobile**: TypeScript · React (Next.js) · Vue · Flutter · React Native (Expo) · TanStack Query
- **Infra · Workflow**: AWS (EC2 · RDS · Lambda) · Docker · GitHub Actions · k6 · OpenSpec 명세 기반 위험도 리뷰
