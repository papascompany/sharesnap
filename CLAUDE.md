# CLAUDE.md — ShareSnap 프로젝트 마스터 지시 파일

@AGENTS.md

> 반드시 STATUS.md를 먼저 읽고 현재 진행 상황을 파악한 후 작업을 시작하세요.

## 프로젝트 개요

- **서비스명**: ShareSnap (사진 공유 & 포토북 서비스)
- **설명**: 여행/모임 참여자들이 사진을 공유방에 업로드하고, 포토북 자동편집 → PDF 생성 → 주문까지 연결되는 E2E 플랫폼
- **기술스택**: Next.js 16 (App Router, Turbopack, proxy 컨벤션) + TypeScript + React 19 + Supabase + Tailwind CSS v4 + shadcn/ui (sonner)
- **편집기**: 자사 Storige(editor.papascompany.co.kr)를 iframe `/embed` + postMessage v1로 임베드 — 자체 Fabric 편집기 폐기(fabric 미설치). 경위는 `MEMORY.md` ADR-011
- **배포**: Vercel + Supabase / 모바일: PWA → Android TWA(Play Store) → iOS Capacitor(App Store) — `docs/mobile-deployment.md` 참조
- **운영 좌표**: Vercel `sharesnap-three.vercel.app`(GitHub `papascompany/sharesnap`) · Supabase `rtnfltwmnizkjrrgjudk` — Vercel 은 GitHub `papascompany/sharesnap` 과 연결돼 있어 **main push 가 곧 Production 배포**다(2026-11-21 971dbec 등 vercel[bot] Production 배포 기록). push·`vercel --prod` 는 오너 지시가 있을 때만. env 변경 후 반드시 재배포해야 반영(NEXT_PUBLIC은 빌드 인라인) (`MEMORY.md` ADR-012, 셋업 절차 `docs/production-setup.md`)
- **인증**: 카카오 로그인 (Supabase Auth OAuth) + Magic Link (카카오 인앱 브라우저에서는 카카오 로그인만 노출)
- **형태**: PWA (모바일 홈 화면 설치 지원, safe-area/viewport-fit=cover 대응)
- **디자인**: "추억을 모아 빛나게" — 선셋 코랄 + 앰버, 시네마 다크모드, Pretendard — `docs/design-system.md`가 단일 소스
- **참여 UX**: 카톡 링크 → 비로그인 미리보기 → 카카오 1탭 참여 퍼널 — `docs/ux-flows.md`가 단일 소스

## 세션 시작 프로토콜

```
1. cat STATUS.md                    ← 현재 Phase, 진행률, 마지막 작업 확인
2. cat MEMORY.md                    ← 누적된 의사결정/이슈 기록 확인
3. STATUS.md의 [NEXT_ACTION] 확인   ← 바로 이어서 할 작업 파악
4. 작업 수행
5. 작업 완료 후 STATUS.md 업데이트  ← 진행률, 완료 항목, 다음 작업 기록
6. 중요 결정/이슈 발생 시 MEMORY.md 업데이트
```

## 절대 규칙 (위반 시 빌드 실패)

### 1. Storige 편집기 데이터
- **주의**: Storige는 Fabric 5.5.2 + 커스텀속성 — fabric_data 직저장 금지, storige_session_id 참조 모델. dpiConverter 300dpi 좌표계와 혼용 금지 (`MEMORY.md` ADR-011)

### 2. 모듈 구조 준수
```
src/modules/{모듈명}/
  ├── components/     # React 컴포넌트 (PascalCase)
  ├── hooks/          # 커스텀 훅 (useXxx.ts)
  ├── services/       # API 호출 + 비즈니스 로직 (xxxService.ts)
  ├── utils/          # 유틸리티 함수
  └── types.ts        # TypeScript 타입/인터페이스
```

### 3. DPI 변환 — 단일 소스 사용
```typescript
// 자체 300dpi 변환이 필요할 때만 src/modules/editor/utils/dpiConverter.ts 사용 — Storige canvasData(autoLayout.ts, 150dpi 표시 해상도)에는 쓰지 않는다(규칙 1)
// A4=2480×3508px, A5=1748×2480px, 210×210=2480×2480px (300dpi)
```

### 4. Supabase 규칙
- Storage 버킷: `photos`, `thumbnails`, `resources`, `pdfs`
- Realtime Channel 네이밍: `room:{roomId}`

### 5. 코딩 규칙
- 함수형 컴포넌트 + React Hooks only
- 비즈니스 로직은 services/ 레이어에 분리 (컴포넌트에 직접 작성 금지)
- 에러 핸들링: try-catch + toast 알림 필수
- 한국어 주석 사용
- `'use client'` 디렉티브 — 클라이언트 컴포넌트에 반드시 명시

### 6. 커밋 규칙
```
feat(module): 기능 추가 설명
fix(module): 버그 수정 설명
refactor(module): 리팩토링 설명
style(module): 스타일 변경
test(module): 테스트 추가
chore: 설정/도구 변경
```

### 7. 파일 작성 후 검증
```bash
# 매 태스크 완료 후 반드시 실행
npx tsc --noEmit          # 타입 검사
npm run lint              # 린트 검사
npm run build             # 빌드 검사
```

## Phase 구조

Phase별 모듈·태스크·완료 조건은 `ORCHESTRATION.md`, 현재 위치는 `STATUS.md`의 `CURRENT_PHASE`가 정본이다(Phase 4 편집기는 ADR-011로 Storige 연동으로 대체됐다).

## 참조 문서

- `STATUS.md` — 현재 진행 상황 (매 세션 필독)
- `MEMORY.md` — 누적 기억 (의사결정, 이슈, 패턴)
- `ORCHESTRATION.md` — Phase별 상세 태스크, 완료 조건, 자동화 파이프라인
- `docs/dev-plan.md` — 전체 개발 스펙 (DB 스키마, API, 모듈 아키텍처)
- `docs/kakao-api-report.md` — 카카오 API 연동 분석 보고서
- `docs/ux-flows.md` — 카카오톡 참여·공유 퍼널 설계 (초대→참여→재방문 루프) ⭐ Phase 3+
- `docs/design-system.md` — 디자인 토큰/타이포/모션/화면별 스펙 (시각 결정의 단일 소스) ⭐ Phase 3+
- `docs/mobile-deployment.md` — PWA/Android TWA/iOS Capacitor 배포 전략 ⭐ Phase 3+
- `docs/integration-inventory.md` — 외부 연동 인벤토리 · `docs/service-flow-audit.md` — 서비스 플로우 감사 · `docs/refund-runbook.md` — 결제 취소·환불 절차
- `docs/storige-templateset-registration.md`·`docs/storige-integration-assessment.md` — Storige 템플릿셋·연동 평가

> 같은 파일에 대해 문서 간 지침이 충돌하면: 시각/접근성은 `design-system.md`, 인프라/메타는 `mobile-deployment.md`, 퍼널/플로우는 `ux-flows.md`가 우선.
