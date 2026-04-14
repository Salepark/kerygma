# Kerygma MVP 착수 실행안 (에디터 + AI 패널 + 저장/공유)

## 1) 무엇부터 시작할까: 2주 스프린트 0 목표

가장 먼저 **"목회자가 실제로 설교문을 끝까지 작성·저장·재개"** 할 수 있어야 합니다.
따라서 MVP 1순위는 아래 3가지입니다.

1. **문서 작성 에디터** (제목/본문/메타데이터)
2. **저장/불러오기 + 공개범위** (비공개/교회공유/공개)
3. **AI 우측 패널 최소 기능** (선택 문단 기반: 논거 보완 + 관련 구절 제안)

> 원칙: "탐색/커뮤니티"보다 "작성 완료율"을 먼저 검증한다.

---

## 2) MVP 성공 지표 (초기)

- 설교문 초안 생성 후 24시간 내 재접속 편집률
- 문서 1건 이상 저장한 사용자 비율
- AI 제안 기능 1회 이상 사용 비율
- 공개범위 설정까지 완료한 문서 비율

추천 북극성 지표(NSM):

- **주간 "완료된 설교문" 수** (작성 시작→저장→상태 설정 완료)

---

## 3) 제품 범위 확정 (MVP In / Out)

### In Scope

- 이메일/소셜 로그인(간단)
- 문서 CRUD
- 에디터(헤딩/본문/목록/인용/성경구절 삽입)
- 문서 메타데이터(설교일, 교회명, 본문, 주제 태그)
- 공개 범위 3단계
- 자동저장(10~20초 간격)
- AI 패널 2개 액션
  - 선택 문단 신학 논거 보완 제안
  - 관련 성경 구절 추천

### Out of Scope (Phase 2 이후)

- 팔로우/피드
- 응답글(Response Essay)
- 본문 비교 뷰
- DOI, 정식 인용 시스템
- 고급 추천 알고리즘

---

## 4) 권장 기술 아키텍처 (MVP 현실안)

- **Frontend/Backend 통합:** Next.js 14 App Router
- **DB:** PostgreSQL (+ Prisma)
- **Cache/Autosave:** Redis (Upstash 가능)
- **Storage:** S3 호환 (첨부 필요시)
- **Auth:** NextAuth 또는 Supabase Auth
- **Editor:** TipTap
- **AI Gateway:** 서버 라우트(`/api/ai/*`)로 호출 통제

왜 이 구성이 좋은가?

- 팀 규모가 작을 때 배포/운영 복잡도를 낮춤
- 추후 API 분리(마이크로서비스)도 가능한 구조
- Vercel + managed DB로 초기 속도 확보

---

## 5) 데이터 모델 초안

### users
- id (uuid)
- email
- name
- denomination (선택)
- created_at

### documents
- id (uuid)
- author_id (fk users)
- title
- body_json (TipTap JSON)
- body_markdown (검색/내보내기용)
- visibility (`private` | `church` | `public`)
- status (`draft` | `published`)
- sermon_date (date)
- church_name
- bible_reference (예: "롬 8:28")
- created_at / updated_at

### tags
- id
- type (`bible_book` | `theology_topic` | `church_calendar`)
- name

### document_tags
- document_id
- tag_id

### ai_requests (감사/품질/비용 추적)
- id
- user_id
- document_id
- action_type
- prompt_tokens
- response_tokens
- latency_ms
- created_at

---

## 6) API 엔드포인트 초안

- `POST /api/documents` 문서 생성
- `GET /api/documents/:id` 문서 조회
- `PATCH /api/documents/:id` 문서 수정(자동저장 포함)
- `POST /api/documents/:id/publish` 상태/공개범위 반영
- `POST /api/ai/theology-enhance` 선택 문단 논거 보완
- `POST /api/ai/related-verses` 관련 성경 구절 제안

보안/안전 기본:

- AI 요청당 길이 제한
- 사용자별 rate limit
- 로깅 시 본문 원문 마스킹 옵션

---

## 7) 화면 설계: 최소 4개로 시작

1. `/write/[id]` 에디터 화면
   - 좌: 본문 작성
   - 우: AI 패널
2. `/dashboard` 내 문서 목록
3. `/sermon/[id]` 공개 상세 페이지
4. `/settings/profile` 프로필 최소 설정

---

## 8) 8주 개발 일정 (실행 가능 버전)

### 1~2주차: 기반 구축
- Next.js 프로젝트 세팅
- Auth + DB 스키마 + Prisma 마이그레이션
- 문서 CRUD API
- 대시보드 기본 목록

### 3~4주차: 에디터 완성
- TipTap 통합
- 자동저장/복구
- 성경구절 단축입력(예: `@롬8:28`)
- 메타데이터 폼

### 5~6주차: AI 패널 MVP
- 문단 선택→프롬프트 전송
- 논거 보완/관련 구절 2개 액션
- 응답 삽입 UX(치환/아래 추가)

### 7주차: 공개/권한
- 공개범위 정책 적용
- 공개 페이지 렌더링
- 기본 SEO 메타

### 8주차: 품질/배포
- 에러 로깅/모니터링
- 사용성 테스트(목회자 5~10명)
- Vercel 프로덕션 배포

---

## 9) AI 품질 가드레일 (목회 플랫폼 필수)

- "신학적 단정" 금지: 근거 출처와 함께 제안하도록 강제
- 교단별 관점 차이 안내 문구 포함
- 환각 방지: 성경 장절 검증 실패 시 "확인 필요" 표기
- 표절 예방: 외부 문장 직접 복사 대신 요약/출처 제시 모드 기본값

프롬프트 정책 핵심:

- "최종 설교문 대필"이 아니라 "작성 보조" 역할을 명시
- 모델 응답에 `근거 구절`, `해석 관점`, `주의할 반론` 3요소 요구

---

## 10) 바로 실행할 개발 태스크 (우선순위 순)

1. `문서 스키마 + CRUD API` 구현
2. `에디터 화면 + 자동저장` 구현
3. `공개범위 필드 + 권한 미들웨어` 구현
4. `AI 패널 2개 액션` 연결
5. `공개 상세 페이지` 구현

이 5개가 끝나면, 실제 사용자 인터뷰를 통해 Phase 2(탐색/커뮤니티) 우선순위를 재정렬합니다.

---

## 11) 리스크와 대응

- **리스크:** AI 답변 신뢰도 부족
  - **대응:** 출처·불확실성 표기, 사용자 피드백 버튼
- **리스크:** 표절 우려
  - **대응:** 문장 유사도 검사(출시 후 베타), 인용 입력 유도
- **리스크:** 초기 콘텐츠 부족
  - **대응:** "절기별 템플릿"과 "본문별 시작 템플릿" 제공

---

## 12) 다음 액션 제안

원하시면 다음 단계로 바로 이어서 제공할 수 있습니다.

1. **Prisma 스키마 파일 초안**
2. **Next.js App Router 폴더 구조**
3. **AI 패널 프롬프트 템플릿(한국어 신학 글쓰기용)**
4. **MVP 화면 와이어프레임 텍스트 명세**
