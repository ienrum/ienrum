# 채수혁 (Suehyeok Chae)

**Mobile · Frontend · Full-Stack Engineer**  
TypeScript · React Native (Expo) · Flutter · React / Next.js · NestJS · PostgreSQL · OpenSpec AI Verification

- **Live App (Google Play)**: [Mossbeat - 연습 메트로놈](https://play.google.com/store/apps/details?id=com.thirtyprojects.mossbeat) · [Google Play 개발자 페이지](https://play.google.com/store/apps/developer?id=Bhuman)
- **Open Source**: [TanStack Query PR #7260 (Merged)](https://github.com/TanStack/query/pull/7260)
- **Team PRs (Next.js)**: [Picky (nodak-v2/Nodak-FE) Merged PRs](https://github.com/nodak-v2/Nodak-FE/pulls?q=author%3Aienrum)

---

## 1. 직접 출시한 앱과 수요·측정 실험

### [Mossbeat — 연습 메트로놈](https://play.google.com/store/apps/details?id=com.thirtyprojects.mossbeat) (`2026`, Expo React Native · Google Play 출시 중)
- 악기 연습용 메트로놈·연습 기록 앱을 기획부터 EAS 서명 빌드·Google Play 심사·출시까지 1인 운영.
- **수요·측정 실험 (Tempo · Carrylight · Loopmark 포함 총 4개 앱 출시)**: Google Play 심사 거부 대응 및 지역별 광고 동의(AdMob) 정책 처리. 소액 광고 집행(약 1.1만 원 → 노출 1,788회 · 링크 클릭 70회) 후 설치 귀속 한계를 확인해 광고를 중단하고 eCPM 역산 모델과 측정 구조를 재설계.

---

## 2. 실무 및 아키텍처·성능 검증 사례

### 하마랩 (Vue · Flutter 프론트엔드 개발 · 인턴 후 정규직, `2026.03–2026.10`)
- **결제 실패 재구매 차단 해결**: 서버 거부 결제와 iOS StoreKit 미완료 거래를 진행 중 구매에서 분리해 이중 충전을 방지하고, 충전·거래 완료·잔액 조회를 개별 재시도하도록 분리 후 회귀 테스트로 고정.
- **통화 FSM 아키텍처 · SSE 취소 정합성**: `CallMachine.reduce → CallCommand → CallEffectRunner` 순수 FSM으로 상태 판단과 외부 SDK 실행을 분리하고, SSE 연결 정리 대기를 분리해 매칭 취소 경합·지연 응답을 회귀 테스트로 검증.
- **Android 네이티브 통화 거절 (`ADR 0009`)**: 앱 종료 상태 수신 거절 누락을 막기 위해 10분 단기 JWT(`callId`·수신자 제한)와 전용 거절 경로를 설계(Kotlin 구현 AI 위임, 경계 계약·토큰·멱등성 테스트 직접 검토).
- **Feature-first 아키텍처 테스트 강제 (`ADR 0022`)**: 21개 feature 규모에서 `folder_convention`·`layer_direction`·`feature_dependency` 테스트 3종과 allowlist로 구조 일탈 자동 차단.
- **Vue 통계 화면 어댑터 분리**: 조회·변환·표시가 결합된 레거시 화면에서 기존 Element Plus를 유지한 어댑터 분리 구조를 설계·검증.

### 스터디 카피바라 (`2026`, NestJS · PostgreSQL · AWS · Flutter)
- **탈퇴·동시 요청 경합 방지**: 사용자별 PostgreSQL advisory lock 단일 트랜잭션으로 데이터 파기 순서 고정(실제 DB 경합 테스트 3건, 교착 `40P01` 없음).
- **OpenAPI PR 차단 CI & 외부 장애 감시**: NestJS DTO 기반 OpenAPI 계약·클라이언트 자동 생성 불일치 시 PR 병합 차단, Terraform 서울 리전 AWS Lambda 1분 `/health` 감시·SNS 알람 구성.

### 북키베어 (`2025–2026`, NestJS · BullMQ · Redis · k6)
- 외부 도서 API 동기 대기 병목을 BullMQ 워커로 분리하고 `jobId: book-${isbn}`으로 중복 차단(AI 구현 설계·검토).
- **부하 검증**: `2vCPU · 2GB` · 외부 지연 `180ms` 환경 `k6` 동시 20명(6초) 기준 **p95 `235.1ms → 99.6ms` (57.6% 단축), 처리량 `99.8 → 249.2 req/s` (2.5배), 중복 `1,129건` 차단**.

---

## 3. 공개 오픈소스 · 팀 프로젝트 기여

| 프로젝트 | 기여 내용 | 공개 링크 |
|---|---|---|
| **TanStack Query** | `useQuery` `initialData` 자동완성 오류 TypeScript 오버로드 순서 수정·병합 (`2024.04`) | [PR #7260](https://github.com/TanStack/query/pull/7260) |
| **Picky (Next.js)** | Next.js 서버/브라우저 MSW 분리·Storybook 예제(`#14`, `#19`), 게시글·댓글 API 연동·편집 상태(`#84`, `#140`) | [PR #14](https://github.com/nodak-v2/Nodak-FE/pull/14) · [PR #84](https://github.com/nodak-v2/Nodak-FE/pull/84) · [전체 PR](https://github.com/nodak-v2/Nodak-FE/pulls?q=author%3Aienrum) |

---

## 4. AI 코딩 도구 검증 원칙
- **OpenSpec 명세 선행**: 구현 전 `proposal · design · tasks`로 요구사항과 예외 경계를 고정한 뒤 Claude Code·Codex에 작업 위임.
- **위험도별 리뷰 & 자동 검증**: 결제·트랜잭션·상태 전이는 `중요도 × 수정 난이도` 기준으로 직접 검토하고, 아키텍처·회귀·OpenAPI 계약 CI로 배포 품질을 기계적으로 검증.
