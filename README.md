# 로그폴리오 (Logfolio)

![Date](https://img.shields.io/badge/기간-2026.09_~_2026.11-6B7280?style=for-the-badge)

![로그폴리오 대표 이미지](docs/screenshots/hero.png)

**기억이 아니라, 매일 3줄 기록으로 쓰는 포트폴리오·이력서·자소서.**

지원할 때 기억을 쥐어짜지 마세요. AI는 내가 쌓은 기록에 있는 것만 씁니다.

바쁘게 활동하느라 놓치기 쉬운 경험을 매일 짧게 기록하고, 그 기록을 AI가 STAR 형식의 포트폴리오·이력서·자소서로 재구성해주는 서비스입니다. 

- 배포: https://logfolio-liart.vercel.app
- 로그인 없이 체험: 로그인 화면의 **"로그인 없이 체험하기"** 버튼 (샘플 기록이 미리 채워진 체험 계정으로 바로 입장)

## 서비스 화면

### 1. 기록
![기록](docs/screenshots/1-record.png)

### 2. AI 포트폴리오
![AI 포트폴리오](docs/screenshots/2-portfolio.png)

### 3. 채용공고 맞춤
![채용공고 맞춤](docs/screenshots/3-job-match.png)

### 4. 이력서 · 자소서
![이력서와 자소서](docs/screenshots/4-resume-cover.png)

### 5. 편집 · 공유
![편집과 공유](docs/screenshots/5-editor-share.png)

## 주요 기능

| 영역 | 기능 |
|---|---|
| 기록 | 캘린더 기반 3줄 기록, 기록 수정, 로그당 여러 분류 선택, 프로젝트별 소개 입력 |
| 습관 | 연속 기록 카드(스트릭·이번 주 기록 현황·최장 연속), 오늘 기록 전 끊김 경고 |
| GitHub | 저장소 커밋 불러오기 → 원하는 커밋만 골라 기록에 추가 (내 커밋만 필터, 중복 방지), 커밋 접두사(feat/fix/docs)로 분류 자동 지정, 저장소 사용 기술을 프로젝트 소개에 반영 |
| 포트폴리오 | 기록 → STAR/XYZ 포트폴리오 자동 생성, 여러 프로젝트 통합, 채용공고 맞춤 재구성 |
| 이력서·자소서 | 희망 직무 기반 이력서 변환, 글자 수 제한에 맞춘 자소서 답변 생성(자동 재축약) |
| 편집기 | 캔바식 슬라이드 편집 — 드래그 이동/크기 조절/텍스트 편집/테마/슬라이드 추가·삭제·순서 변경/실행취소 |
| 공유 | 공개 전환 시 로그인 없이 볼 수 있는 슬라이드 링크, PDF 내보내기 |
| 보관함 | 포트폴리오·이력서·자소서 종류별 탭, 삭제 |
| 계정 | 이메일 가입/로그인, 비밀번호 찾기, 로그인 없이 체험(익명 계정) |

### 신뢰성 설계

- 기록에 없는 사실·수치를 쓰지 않도록 모든 프롬프트에 공통 근거 규칙을 적용하고, 결과에 기록에 없는 %/배 수치가 있으면 재생성 후 제거
- 결과 아래에 "근거: 내 기록 N개 (기간)"을 표시하고, 항목마다 근거 날짜를 인용
- AI 호출 실패 시 조용히 숨기지 않고 **로컬 초안으로 대체하며 화면에 배너로 명시**
- 생성 결과는 자동 저장하지 않고 사용자가 검토 후 저장, 저장 전 이탈 시 경고
- 모든 데이터는 Supabase RLS로 사용자별 격리, 조회 쿼리에도 `user_id`를 명시

## 기술 스택

Next.js 16 (App Router) · TypeScript · Tailwind CSS v4 · shadcn/ui · Supabase (Postgres/Auth/RLS) · Google Gemini API · Vercel

## 시작하기

```bash
npm install
cp .env.example .env.local   # 아래 값 채워넣기
npm run dev
```

`.env.local`에 필요한 값:

```
NEXT_PUBLIC_SUPABASE_URL=       # Supabase 프로젝트 URL (경로 없이 base URL만)
NEXT_PUBLIC_SUPABASE_ANON_KEY=  # Supabase publishable key
GEMINI_API_KEY=                 # Google AI Studio에서 발급 (서버 전용)
GITHUB_TOKEN=                   # 선택, GitHub API rate limit 상향용
```

### DB 마이그레이션

Supabase SQL Editor에서 [`supabase/migrations`](supabase/migrations)의 파일을 번호 순서대로 실행합니다.

| 파일 | 내용 |
|---|---|
| `0001_init.sql` | profiles / projects / logs / portfolios + RLS |
| `0002_outputs.sql` | 이력서·자소서 저장용 `kind`, `meta` |
| `0003_project_description.sql` | 프로젝트 소개 |
| `0004_slide_layout.sql` | 슬라이드 편집기 레이아웃 저장 |

## 폴더 구조

```
src/
├── app/
│   ├── (auth)/            로그인·회원가입
│   ├── (app)/             세션 게이트 + 공통 헤더/프로젝트 바
│   │   ├── page.tsx       기록 (캘린더, GitHub 임포트, 프로젝트 소개)
│   │   ├── studio/        AI 스튜디오 (생성·통합·공고맞춤·이력서·자소서)
│   │   └── library/       보관함 + [id]/edit 슬라이드 편집기
│   ├── share/[id]/        공개 공유 페이지 (로그인 불필요)
│   └── api/               github/commits, portfolio/*, resume, cover-letter
├── components/            calendar, github, portfolio(+editor), project, share, onboarding …
├── hooks/                 use-projects, use-log-store, use-portfolio-editor …
└── lib/
    ├── ai/                프롬프트, Gemini 호출, 폴백 초안, sanitize
    ├── supabase/          server/client/middleware/mappers
    └── slideLayout.ts     편집기 레이아웃 모델
```
