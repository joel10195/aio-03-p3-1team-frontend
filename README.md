<p align="center">
  <img src="docs/assets/readme-banner.svg" alt="줍줍 AI — 대화로 찾는 나에게 맞는 지원 혜택" width="100%" />
</p>

# 줍줍 AI 프론트엔드

정부24·기업마당 공고를 대화로 찾고, 추천 이유와 추가 확인 조건을 안내하는 React·Vite 프론트엔드입니다. 로그인·상담·공고 조회·사용자 조건과 저장 상태는 백엔드 API에 연결합니다.

[서비스 바로가기](https://jupjup-ai.duckdns.org) · [사용 화면과 입력 예시](docs/screenshots/README.md) · [문서 안내](docs/README.md) · [전체 제출본](https://github.com/encore-ai-campus/aio-03-p3-team1)

## 주요 기능

| 기능 | 동작 |
| --- | --- |
| 로그인·회원가입 | 백엔드 인증 API를 사용해 로그인 상태를 관리합니다. |
| AI 맞춤상담 | 필요한 조건을 질문하고, 이전 공고의 후속 질문을 이어갑니다. |
| 추천 결과 | 기본 조건이 맞는 공고와 추가 확인 후보, 추천 이유와 전체 건수를 보여줍니다. |
| 전체 공고 탐색 | 상담에서 확인한 조건으로 탐색 화면을 열고 필터·정렬·페이지를 바꿉니다. |
| 내 조건 관리 | 나이·지역·활동 상태 등 확인한 조건을 저장하고 다시 불러옵니다. |
| 혜택·신청 준비 | 관심 공고, 신청 준비 일정, 서류 체크 상태를 관리합니다. |
| 오류 안내 | 요청 실패·화면 로딩 오류를 안내하고 재시도 기능을 제공합니다. |

## 실제 사용 화면

2026-12-17 배포 서비스에서 실행한 예시입니다.

> 29살 서울 관악구 구직자예요. 취업 훈련 지원을 찾고 있어요.

촬영 당시 전체 52건을 추천 10건·추가 확인 후보 42건으로 구분하고 6개 공고를 먼저 표시했습니다.

<p align="center">
  <img src="docs/screenshots/consultation-results.png" alt="추천 10건과 추가 확인 후보 42건을 구분한 실제 상담 화면" width="680" />
</p>

‘모두 보기’에서는 상담 조건과 전체 52건을 유지하고 첫 페이지에 20개 공고를 표시했습니다.

![상담 조건을 적용한 실제 혜택 탐색 화면](docs/screenshots/benefits-explore.png)

후속 질문 예시:

> 첫 번째 공고는 어떻게 신청하나요?

앞서 추천한 한국폴리텍대학 직업훈련 공고를 이어서 설명하고 공고 원문 링크를 안내했습니다. 홈·전체 건수·후속 질문 화면은 [사용 화면 안내](docs/screenshots/README.md)에 있습니다.

최종 신청 자격과 신청 방법은 각 기관의 공고 원문에서 확인합니다. 검증 범위는 [배포·복구 보고서](https://github.com/joel10195/aio-03-p3-1team-backend/blob/main/docs/02-deployment-and-recovery.md#9-검증-범위와-한계)에 정리했습니다.

## 실행

Node.js 22.12 이상에서 실행합니다.

```powershell
npm ci
if (-not (Test-Path -LiteralPath '.env')) { Copy-Item .env.example .env }
npm run dev
```

레포 루트의 `.env`에 백엔드 주소를 설정합니다.

```dotenv
VITE_API_BASE_URL=http://localhost:8000
```

로그인·회원가입도 이 주소의 백엔드 API로 요청합니다. 프론트에는 Supabase·OpenAI 비밀키를 넣지 않습니다. 주소를 비우면 로그인 없이 예시 데이터로 동작하는 데모 모드가 됩니다. 예시 응답은 `src/features/consultation/consultationDemo.js`에서 관리합니다.

## 테스트·빌드

```sh
npm test
npm run build
npm run preview
```

제출 당시 Node 테스트 11개와 이미지 빌드·배포가 통과했습니다. [실행 기록](https://github.com/joel10195/aio-03-p3-1team-backend/blob/main/docs/evidence/cicd/ci-and-service-checks.json)을 보관했습니다.

## 배포

`Dockerfile`이 React를 빌드하고 Nginx가 정적 파일을 제공합니다. `/api` 요청은 Caddy가 같은 주소에서 백엔드로 보냅니다. Docker 빌드에서는 `VITE_API_BASE_URL=/`를 사용합니다.

기존 `.github/workflows/deploy.yml`은 운영 저장소 main 변경 시 테스트·이미지 빌드·배포·상태 확인·알림을 실행합니다. 전체 구성은 [백엔드 배포 안내](https://github.com/joel10195/aio-03-p3-1team-backend/blob/main/README.md#배포-aws-ec2)를 참고하세요. 이번 문서 추가 작업에서는 Docker·Nginx·Actions 설정을 변경하지 않았습니다.

## 폴더 구조

```text
src/
  app/                  라우팅·공통 상태·레이아웃·스타일
  features/
    auth/               로그인·회원가입·인증 상태
    landing/            홈·서비스 소개·공통 헤더와 푸터
    benefits/           공고 탐색·카드·상세·페이지 조회
    consultation/       대화 화면·상태·후속 질문·데모 응답
    profile/            내 조건·맞춤 추천
    planning/           저장 혜택·일정·서류 체크
  shared/               API 클라이언트·세션·공통 UI
  main.jsx              앱 시작점
docs/                   실제 화면과 사용 예시
```

백엔드 API 호출은 `src/shared/apiClient.js`와 `src/shared/backend.js`, 화면별 경로는 `src/app/routes.js`에서 관리합니다.
