# 부산커리어

부산에서 일자리를 찾는 청년이 채용공고와 청년정책을 찾고 모의면접까지 준비할 수 있게 돕는 AI 취업 멘토링 서비스입니다. 2026 PNU X AWS AI 마에스트로 해커톤에서 7팀이 만들었습니다. 해커톤이 끝나 지금은 서비스를 운영하지 않습니다.

채팅으로 원하는 조건을 말하거나 이력서를 올리면 AI 멘토가 실제 공고와 정책을 찾아 줍니다. 마음에 드는 공고가 있으면 그 공고에 맞춘 모의면접으로 이어집니다. 부산에 남으라고 권하는 대신 부산에도 맞는 기회가 있는지 보여 주고 선택은 사용자에게 맡깁니다.

## 주요 기능

| 기능 | 내용 |
|---|---|
| AI 채팅 | 직무, 지역, 연봉, 경력 조건이나 이력서로 공고와 정책을 함께 찾습니다. 찾은 공고로 모의면접을 제안합니다. |
| 채용 공고 | 로그인 없이 공기업과 사기업, 지역, 경력, 고용 형태로 나눠 봅니다. 로그인하면 프로필에 맞춘 공고를 추천받고 저장할 수 있습니다. |
| 청년 지원 정책 | 거주지, 나이, 구직 상태로 신청 자격을 확인해 보여 줍니다. |
| AI 모의면접 | 직무, 자기소개서, 채용공고에 맞춰 질문과 꼬리질문을 만듭니다. 음성이나 글로 답하면 내용, 전달력, 태도를 채점한 리포트를 줍니다. 카메라는 동의한 경우에만 씁니다. |
| 이력서 확인 | 이력서에서 뽑은 역량을 원문 근거와 함께 보여 주고 사용자가 확인하거나 고칩니다. |

직무 적합도 분석, 자기소개서 첨삭, 학습 경로는 화면 없이 백엔드 API로만 제공합니다.

## AI를 쓰는 원칙

- **계산은 코드가 합니다.** 지원 자격 판정, 점수, 금액, 날짜, 정렬은 규칙 코드로 처리합니다. AI는 문서 분석, 설명, 질문 생성, 답변 평가를 맡습니다.
- **근거를 대조합니다.** AI가 인용한 문장이 원문에 없으면 근거로 저장하지 않습니다. 확인되지 않은 내용은 "확인 필요"로 표시합니다.
- **합격을 예측하지 않습니다.** 적합도와 면접 점수는 합격 확률이 아닙니다.
- **개인정보를 적게 받습니다.** 이름과 연락처를 입력받지 않고 얼굴 이미지를 저장하지 않습니다.

## 구조

```mermaid
flowchart LR
    U[사용자] --> CF[CloudFront]
    CF -->|화면| WEB[S3<br/>Next.js 정적 파일]
    CF -->|"/api/*"| GW[API Gateway<br/>Cognito JWT 검사]
    GW --> API[Lambda team07-api]
    API -->|비동기 자기 호출| API
    API --> DB[(DynamoDB)]
    API --> S3[(S3 문서와 원본 데이터)]
    API --> VEC[(S3 Vectors<br/>Knowledge Bases)]
    API --> LLM[Bedrock<br/>Claude, Cohere Embed]
    API --> AI[Transcribe, Polly<br/>Rekognition, Textract]
    SCH[EventBridge Scheduler] -->|정기 수집| API
    API -->|수집할 때만| PUB[공공 데이터<br/>잡알리오, 온통청년 등]
```

- 백엔드와 AI 코드는 Lambda 함수 하나에 함께 배포합니다. 오래 걸리는 작업은 `202`로 접수하고 화면이 상태를 조회합니다.
- 채팅 Agent는 Strands Agents로 만들었습니다. 공고 검색, 정책 검색, 조건 저장, 면접 준비 같은 도구 6개를 골라 씁니다.
- 공고와 정책은 정해진 시각에 미리 모아 둡니다. 사용자가 검색할 때는 저장된 데이터만 읽습니다. 수집 출처와 일정은 [정기 수집 문서](ai/busan-opportunity/BATCH.md)에 있습니다.

| 영역 | 기술 |
|---|---|
| 프론트엔드 | Next.js 16, React 19, TypeScript, Tailwind CSS 4, Three.js |
| 백엔드 | Python 3.13, AWS Lambda(arm64), API Gateway HTTP API, Pydantic 2 |
| AI | Amazon Bedrock(Claude Haiku 5.5, Claude Sonnet 5.5, Cohere Embed v4, Titan Text Embeddings V2), Strands Agents |
| 데이터 | DynamoDB, S3, S3 Vectors |
| 인증과 배포 | Cognito, CloudFront, GitHub Actions(OIDC) |

## 폴더

| 경로 | 내용 |
|---|---|
| [`frontend/`](frontend/) | 화면 |
| [`backend/`](backend/) | API 라우터, 로그인, 프로필, 자격 판정, 파트별 API 연결 |
| [`ai/supervisor/`](ai/supervisor/) | 채팅 Agent |
| [`ai/busan-opportunity/`](ai/busan-opportunity/) | 공고와 정책의 수집, 추천, 비교 |
| [`ai/interview/`](ai/interview/) | 모의면접 질문, 음성, 카메라, 채점 |
| [`ai/mentoring/`](ai/mentoring/) | 이력서 분석, 적합도, 첨삭, 학습 경로 |
| [`contracts/`](contracts/) | 파트끼리 주고받는 데이터의 스키마와 예시 |
| [`infra/`](infra/) | AWS 자원 생성과 배포 스크립트 |
| [`docs/`](docs/) | 기획, 명세, 규칙 문서 |

## 로컬에서 실행하기

Node.js 24와 [uv](https://docs.astral.sh/uv/)가 필요합니다. Python 3.13은 uv가 내려받습니다.

### 화면

```bash
cd frontend
npm ci
npm run dev
```

`http://localhost:3000`을 열면 홈 화면이 나옵니다. 로그인, 채팅, 공고처럼 데이터가 필요한 기능을 쓰려면 아래 [배포](#배포) 절차로 AWS에 백엔드를 만든 뒤 API 주소를 `frontend/.env.local`에 넣고 다시 실행합니다.

```bash
NEXT_PUBLIC_API_BASE=https://<API Gateway 주소>
```

### 백엔드

백엔드는 AWS Lambda에서 돌아가며 로컬 서버는 따로 없습니다. 대신 Lambda가 부르는 `backend/app.py`의 `lambda_handler`를 직접 실행합니다. 다음은 저장소 루트에서 상태 확인 API를 부르는 명령입니다.

```bash
cd backend
uv run --no-project --python 3.13 --with boto3 python -c 'from app import lambda_handler; print(lambda_handler({"rawPath": "/api/v1/health"}, None))'
```

`statusCode`가 `200`이면 정상입니다. 공고, 채팅, 멘토링 API는 `ai/` 패키지를 함께 묶어 배포해야 동작하므로 이 방법으로 부르면 `501`이 나옵니다. 전체 기능을 쓰려면 AWS에 배포해야 합니다.

### 테스트

테스트는 AWS와 공공 API를 부르지 않습니다. 다음은 `backend` 폴더에서 API 라우터를 검사하는 명령입니다.

```bash
uv run --no-project --python 3.13 --with boto3 python test_app.py
```

나머지 백엔드와 AI 테스트 명령은 [CI 설정](.github/workflows/ci.yml)에, 화면 검사 명령은 [화면 문서](frontend/README.md)에 있습니다.

## 배포

배포에 쓰던 AWS 자원은 정리했습니다. 다시 배포하려면 아래 순서로 자원을 만든 뒤 GitHub Actions의 `Deploy`와 `Frontend Deploy`를 직접 실행합니다.

<details>
<summary>AWS 자원을 처음 만드는 순서</summary>

`aws login`을 먼저 해야 하며 실제 AWS 계정을 바꾸는 스크립트입니다. 자세한 전제 조건은 각 스크립트의 맨 위 주석에 있습니다.

| 순서 | 스크립트 | 만드는 것 |
|---|---|---|
| 1 | `infra/setup-role.sh` | Lambda와 Scheduler 실행 역할 |
| 2 | `infra/setup-data.sh` | DynamoDB 테이블과 S3 버킷 |
| 3 | `infra/setup-api.sh` | Lambda와 API Gateway |
| 4 | `infra/setup-auth.sh` | Cognito 로그인 |
| 5 | `infra/setup-github-oidc.sh` | GitHub Actions 배포 역할 |
| 6 | `infra/setup-web.sh` | 화면용 S3와 CloudFront |
| 7 | `infra/setup-social-login.sh` | 소셜 로그인 |
| 8 | `infra/setup-kb.sh`, `infra/setup-opp-kb.sh` | 멘토링과 정책 검색용 Knowledge Base |
| 9 | `infra/setup_opp_batch.py`, `infra/setup_mentoring_collection.py` | 정기 수집 일정 |

</details>

## 문서

- [프로젝트 제안서](docs/프로젝트_제안서.md): 서비스를 만든 배경과 전체 기획
- [사용자 흐름](docs/user-flow.md): 로그인부터 모의면접까지의 화면 흐름
- [API 규칙](docs/api.md)과 [DB 스키마](docs/db-schema.md)
- 파트별 명세: [멘토링](docs/개발계획서1.md), [부산 기회 추천](docs/개발계획서2.md), [모의면접](docs/개발계획서3.md), [채팅 Agent](docs/개발계획서4.md)
- [팀 개발 환경](docs/team-guide.md)과 [협업 규칙](docs/CONTRIBUTING.md)

기획 문서에는 구현하지 않은 기능도 들어 있습니다.

## 만든 사람들

| 기여자 | 주요 작업 |
|---|---|
| [@pso0207](https://github.com/pso0207) | 공고와 정책의 수집과 추천, 소셜 로그인, 홈과 채팅 화면 |
| [@dib3474](https://github.com/dib3474) | 화면 기본 구현과 화면 CI/CD, 파트 간 데이터 계약, 모의면접 화면 개선과 채용공고 연결 |
| [@oesmln](https://github.com/oesmln) | 이력서 분석, 적합도, 첨삭, 학습 경로, 채팅 Agent |
| [@k030623](https://github.com/k030623) | AWS 인프라와 자동 배포, 백엔드 API, DB 설계 |
| [@hyeonncode](https://github.com/hyeonncode) | 모의면접의 질문 생성, 음성, 시선 분석, 채점 |
