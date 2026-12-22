# 수준별 학습자료 변환기 — GPT의 어머니, 트랜스포머

2026 인공지능 활용 선도교사 후속전문연수(4차시: 인공지능 API를 활용한 AI 기능 구현) 샘플 웹 앱입니다.  
하나의 원문 학습자료를 **기초·보통·심화** 3가지 수준으로 제공하고, 어느 수준에서나 켤 수 있는 **언어 지원** 옵션과, **집중 모드**, **본문 중간 활동 및 형성평가**, **Cloudflare Workers AI(Gemma 4) 기반 소크라테스식 힌트(학생 질문 포함)** 기능을 지원합니다.

## 주요 기능

- **수준별 학습자료 읽기**: 기초 · 보통 · 심화 수준 전환, 글자 크기 조절(보통·크게·아주 크게), 브라우저 음성 읽어 주기(TTS)
- **언어 지원 옵션**: 어느 수준에서나 켜는 옵션. 밑줄 친 핵심 낱말 클릭 시 쉬운 뜻·모국어 뜻(베트남어·중국어) 말풍선 및 발음 듣기
- **집중 모드**: 전체 화면 전환, 집중 시간 측정, 다른 탭 이동·화면 이탈 감지 알림
- **학습 활동 및 형성평가**: 본문 중간 활동(하나 고르기·골라 넣기·빈칸 채우기·중요 단어 찾기) 및 형성평가 자동 채점
- **소크라테스식 AI 힌트 (`POST /api/feedback`)**:
  - 서술형 문항에서 학생이 궁금한 점을 직접 입력하거나 바로 힌트 요청(최대 3단계: 되묻기 → 낱말 단서 → 본문 위치 안내)
  - 정답 직접 요구 시 정답을 알려 주지 않고 스스로 생각해 보도록 되묻기
  - 기본: **Cloudflare Workers AI**(OpenAI 호환 chat/completions, `@cf/google/gemma-4-26b-a4b-it`). 대안: **Gemini API**(만 18세 이상만 사용 가능, 약관 확인 필요)

## 폴더 구조

```text
.
├─ index.html              # 학생 화면(수준 선택 · 읽기 · 집중 모드 · 형성평가)
├─ css/style.css           # 스타일시트
├─ js/
│  ├─ app.js               # 화면 전환 · 마크다운 로드
│  ├─ reader-tools.js      # 글자 크기 · 읽어 주기 · 언어 지원 낱말 말풍선
│  ├─ focus.js             # 집중 모드(전체 화면 · 이탈 감지 · 타이머)
│  └─ activities.js        # 본문 활동 · 형성평가 · AI 힌트 요청 UI
├─ materials/              # 수준별 학습자료(기초·보통·심화.md)·낱말풀이.json 및 activities.json
├─ api/feedback.js         # 서버 함수 — Cloudflare Workers AI 소크라테스식 힌트(Gemini는 대안)
├─ dev-server.mjs          # 로컬 개발 서버(Node.js 20+, 외부 패키지 없음)
├─ package.json
└─ .env.example            # 환경변수 템플릿
```

## 로컬 실행 방법

Node.js 20 이상이 필요합니다(외부 npm 패키지 설치 불필요).

1. `.env.example`을 복사해 `.env.local` 파일을 만들고 Cloudflare 대시보드에서 확인한 Account ID와 발급한 Workers AI API 토큰을 입력합니다(진짜 값은 대화·저장소에 올리지 않음).
   ```env
   CLOUDFLARE_ACCOUNT_ID=여기에_Account_ID_입력
   CLOUDFLARE_API_TOKEN=여기에_API_토큰_입력
   CF_MODEL=@cf/google/gemma-4-26b-a4b-it
   ```
   대안으로 Gemini API를 쓰려면 `GEMINI_API_KEY`(와 선택 `GEMINI_MODEL`·`GEMINI_THINKING_LEVEL`)를 넣음. Cloudflare 값이 둘 다 있으면 Cloudflare를 우선 사용함.
2. 로컬 개발 서버를 실행합니다.
   ```bash
   npm run dev
   ```
3. 브라우저에서 `http://127.0.0.1:5173` 으로 접속합니다.

## 배포

- **4차시는 내 컴퓨터(로컬)에서 `npm run dev`로 실행·테스트하는 데까지**입니다. 배포는 하지 않습니다.
- 배포는 5차시에서 합니다. 화면·서버 함수는 **Vercel**에, 학생 기록 저장(DB)은 **Supabase**에 둡니다 → `../5차시_Supabase연동`
- 5차시에 배포할 때 환경변수(`CLOUDFLARE_ACCOUNT_ID`·`CLOUDFLARE_API_TOKEN`·`CF_MODEL` 등)는 Vercel 환경변수에 등록합니다. `.env.local`은 GitHub에 올리지 않습니다.

## 보안 및 개인정보 원칙

- `.env.local` 등 비밀값이 포함된 파일은 `.gitignore`로 제외하며 절대 저장소에 커밋하지 않습니다.
- Cloudflare API 토큰(`CLOUDFLARE_API_TOKEN`)과 Gemini API 키는 서버 함수(`api/feedback.js`)의 환경변수로만 읽으며 브라우저에 전달하지 않습니다.
- 학생 답안·질문·본문은 서버 로그에 남기지 않으며 AI 서비스에 학습·보관 목적으로 따로 저장하지 않습니다(Gemini 대안 호출 시에는 `store: false` 적용). 서비스별 약관·연령·국외 이전 조건은 수업 전 공식 문서로 확인합니다.
