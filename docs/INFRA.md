# 인프라 구조 — PiUS ERP

> 이 문서는 `pius-be` · `pius-fe` 양쪽에 같은 내용으로 들어간다.

## 이 배포의 목적

**기획자와 개발자가 화면을 보고 피드백을 주기 위한 리뷰 환경이다.** 실사용 오픈이 아니다.

이 전제가 아래 설계 곳곳을 결정한다 — 콜드 스타트 15초를 그냥 받아들이고, 상시 가동
장치를 만들지 않고, 데모 데이터를 그대로 띄운다. 실사용으로 넘어갈 때 무엇이 더
필요한지는 [§6](#6-실사용-전환-시-필요한-것) 에 모아뒀다.

---

## 1. 구성

```
                      ┌──────────────── 브라우저 (한국) ────────────────┐
                      │                                                │
        ① /api/auth/* │                                  ② /api/v1/*   │
                      ▼                                                ▼
        ┌─────────────────────────────┐              ┌──────────────────────────────┐
        │  admin.pius.co.kr           │              │  api.pius.co.kr              │
        │  Vercel (icn1 · 서울)       │──── BFF ────▶│  Cloud Run (도쿄)            │
        │  Next.js 16 / Node 22       │   서버간 호출 │  Spring Boot 4 / JRE 21      │
        │  Production Branch = dev    │              │  min 0 · max 2 · 512Mi       │
        └─────────────────────────────┘              └───────────┬──────────────────┘
                      ▲                                          │
                      │ git push (dev)                           ├──▶ Supabase Postgres
                      │                                          │    (Supavisor 풀러 :5432)
        ┌─────────────┴───────────────┐                          │
        │  GitHub  PIUS-org           │                          └──▶ Cloudflare R2
        │  pius-fe / pius-be  [dev]   │                               (S3 API · egress 무료)
        └─────────────┬───────────────┘
                      │ Cloud Build 트리거 (dev push)
                      ▼
        Artifact Registry (도쿄) ──▶ Cloud Run 새 리비전
```

### 실제 배포된 것 (2026-08-31 기준)

| | |
| --- | --- |
| GCP 프로젝트 | `pius-org` (955451033095) |
| Cloud Run 서비스 | `pius-be-dev` · `asia-northeast1` |
| 기본 URL | `https://pius-be-dev-3rxtpfxv3a-an.a.run.app` (도메인 매핑 전) |
| 이미지 | `asia-northeast1-docker.pkg.dev/pius-org/pius/pius-be:<git-sha>` |
| 설정 | `cpu=1 memory=512Mi maxScale=2 concurrency=80 startup-cpu-boost=true cpu-throttling=true` |
| Supabase | 프로젝트 `eduutxepqivomhdasdwh` · 리전 `ap-northeast-2` · PostgreSQL 17.6 |
| R2 버킷 | `pms-storage-dev` (APAC) |

배포 환경에서 확인된 것:

| 항목 | 결과 |
| --- | --- |
| Flyway | Supabase 에 테이블 8개 생성 |
| 데모 시드 | 인력 20 · 계정 20 · 거래처 9 · 프로젝트 14 · 참여인력 28 |
| 로그인 | `siochoi` / `0000` → 200 |
| R2 업로드 | 객체 생성 확인 (`PROJECT_CONTRACT/1/<uuid>.pdf`) |
| R2 다운로드 | 200, `Content-Disposition` 한글 파일명 규격(RFC 5987) 정상 |
| 콜드 스타트 | 기동 25.8초. 실제 API 는 리비전 전환 직후에도 200 |

| 구성요소 | 선택 | 이유 |
| --- | --- | --- |
| 백엔드 | Cloud Run `asia-northeast1` | 컨테이너를 그대로 올릴 수 있고 유휴 시 0 으로 줄어든다 |
| 프론트 | Vercel, 함수 리전 `icn1` | Next.js 네이티브 빌드라 Dockerfile 이 필요 없다 |
| DB | Supabase (무료) | 관리형 PostgreSQL |
| 파일 | Cloudflare R2 | egress 무료. 첨부 다운로드가 많아도 요금이 늘지 않는다 |
| 배포 | GitHub `dev` merge → Cloud Build 가 당겨서 빌드 | |

### 트래픽 경로가 둘로 갈리는 이유

브라우저는 **인증 3종**(`login` · `refresh` · `logout`)만 Vercel 의 BFF 라우트를 거치고,
나머지 데이터 API 는 Cloud Run 을 직접 호출한다.

인증만 BFF 를 타는 건 **쿠키 때문**이다. Refresh 토큰은 httpOnly 쿠키로 다뤄야 하는데,
백엔드가 다른 출처라 브라우저가 XHR 에 쿠키를 실어 보내지 않는다. 그래서 Next 서버가
백엔드 쿠키를 받아 자기 도메인의 `pius_session` 으로 다시 구워준다.

나머지를 전부 프록시로 넘기지 않은 건 홉이 하나 더 늘고(한국→서울→도쿄→서울→한국)
첨부파일 다운로드가 Vercel 대역폭을 그대로 먹기 때문이다.

`admin` 과 `api` 가 같은 `pius.co.kr` 아래에 있어도 **출처가 다르므로 CORS 는 필요하다.**
다만 주소가 고정이라 한 번 넣으면 다시 건드릴 일이 없다.

> **Vercel 프리뷰 배포 URL 은 CORS 목록에 없어 데이터 조회가 실패한다.**
> 프리뷰는 UI 확인용으로만 쓰고, 리뷰는 `admin.pius.co.kr` 에서 한다.

### 커스텀 도메인을 처음부터 쓰는 이유

`NEXT_PUBLIC_API_BASE_URL` 은 **빌드 타임에 클라이언트 번들에 문자열로 박히는** 값이다.
백엔드 주소로 `*.run.app` 을 쓰면 서비스를 다시 만들 때마다 프론트를 재빌드해야 한다.

---

## 2. 환경변수

### 백엔드 (Cloud Run)

| 이름 | 값 | 비고 |
| --- | --- | --- |
| `SPRING_PROFILES_ACTIVE` | `dev` | **반드시 지정한다.** 이미지에 `docker` 가 박혀 있다 |
| `DB_URL` | `jdbc:postgresql://...pooler.supabase.com:5432/postgres?sslmode=require` | Supavisor **session** 풀러 |
| `DB_USERNAME` | `postgres.<project-ref>` | 그냥 `postgres` 가 아니다 |
| `DB_PASSWORD` | | |
| `JWT_SECRET` | `openssl rand -base64 48` | |
| `RRN_ENCRYPTION_KEY` | `openssl rand -base64 32` | **한 번 정하면 바꾸지 않는다** |
| `CORS_ALLOWED_ORIGINS` | `https://admin.pius.co.kr` | 와일드카드 금지 |
| `PIUS_SEED_ENABLED` | `true` | 리뷰 환경 한정 |
| `PIUS_STORAGE_TYPE` | `r2` | |
| `PIUS_STORAGE_R2_ACCOUNT_ID` | | |
| `PIUS_STORAGE_R2_BUCKET` | `pms-storage-dev` | |
| `PIUS_STORAGE_R2_ACCESS_KEY_ID` | | |
| `PIUS_STORAGE_R2_SECRET_ACCESS_KEY` | | |

`SPRING_PROFILES_ACTIVE` 를 빠뜨리면 `docker` 프로필로 뜬다 — 하드코딩된 JWT 시크릿,
DEBUG 로그, `/actuator/env` 노출이 그대로 붙는다.

### 프론트 (Vercel · Production 스코프)

| 이름 | 값 | 반영 시점 |
| --- | --- | --- |
| `NEXT_PUBLIC_APP_ENV` | `dev` | 빌드 |
| `NEXT_PUBLIC_API_BASE_URL` | `https://api.pius.co.kr/api/v1` | **빌드 타임에 번들에 박힌다** |
| `API_INTERNAL_URL` | `https://api.pius.co.kr/api/v1` | 런타임 |

### Cloud Run 리소스

```
--memory 512Mi --cpu 1 --max-instances 2 --concurrency 80 --cpu-boost --port 8080
```

`min-instances` 는 **0 이다.** 1 로 올리면 무료 티어를 즉시 초과한다. 대신 유휴 후 첫
요청이 15~25 초 걸린다.

`--max-instances 2` 는 Hikari 풀 크기 5 와 짝이다. Cloud Run 은 인스턴스마다 풀을 따로
만들므로 실제 Supabase 커넥션은 `5 × 인스턴스 수`가 된다.

---

## 3. Supabase 연결 시 주의

**반드시 Supavisor 풀러를 쓴다.** 무료 플랜의 직접 연결(direct connection)은 **IPv6 전용**인데
Cloud Run 은 기본적으로 IPv6 로 나가지 못한다. 그냥 연결하면 붙지 않는다.

대시보드에서 **Session pooler (포트 5432)** 문자열을 쓴다. HikariCP 처럼 커넥션을 오래
쥐는 방식과 맞는 건 session 모드다. transaction 모드(6543)를 쓰려면 prepared statement 를
꺼야 한다(`prepareThreshold=0`).

계정 형식도 `postgres` 가 아니라 `postgres.<project-ref>` 다.

스키마는 Flyway 가 기동 시 만든다. `ddl-auto` 는 `validate` 라 Hibernate 가 테이블을
건드리지 않는다.

---

## 3-1. Cloud Run 에서 주의할 것 (실제로 막혔던 것들)

### CPU 스로틀링이 데모 시더를 굶긴다

`DemoDataSeeder` 는 `ApplicationRunner` 라 **Tomcat 이 포트를 연 뒤에** 돈다.
Cloud Run 은 요청을 처리하지 않는 동안 CPU 를 거의 0 으로 조이기 때문에, BCrypt 해싱
20회가 포함된 시딩이 사실상 진행되지 않는다.

증상이 헷갈린다 — 기동 로그는 멀쩡하다.

```
Started PiusErpApplication in 25.794 seconds     ← 정상으로 보인다
/actuator/health → {"status":"OUT_OF_SERVICE"}   ← ApplicationReadyEvent 가 안 뜬다
테이블 8개는 생성됨, 시드는 0건
```

**최초 1회만** CPU 상시 할당으로 올려 시딩을 끝내고 되돌린다.

```bash
gcloud run services update pius-be-dev --region asia-northeast1 --no-cpu-throttling
#  health 가 UP 이 되고 시드가 들어간 것을 확인한 뒤
gcloud run services update pius-be-dev --region asia-northeast1 --cpu-throttling
```

시더는 멱등해서 이후 콜드 스타트에서는 `count()` 한 번으로 끝난다.

> **상시 할당으로 두면 안 된다.** 인스턴스가 살아있는 내내 vCPU 가 과금돼
> 무료 티어(월 180k vCPU-s)를 넘긴다. 리뷰 트래픽만으로도 초과한다.

같은 이유로, 앞으로 **요청 밖에서 도는 무거운 작업을 추가하면 같은 함정에 빠진다.**

### 리비전 전환 직후 `/actuator/health` 가 잠깐 503 이다

새 리비전이 뜬 직후 몇 초간 readiness 가 `OUT_OF_SERVICE` 라 헬스 엔드포인트가 503 을
준다. **실제 API 는 이 구간에도 정상 응답한다**(로그인 200 확인). Cloud Run 이 포트 개방
여부로 트래픽을 라우팅하고 actuator readiness 를 보지 않기 때문이다.

### 이미지 빌드

`gcloud builds submit --tag` 은 저장소 루트의 `Dockerfile` 을 찾는다. 우리 것은
`docker/Dockerfile` 이라 `--config` 로 cloudbuild 설정을 줘야 한다.

```yaml
steps:
  - name: gcr.io/cloud-builders/docker
    args: ['build', '-f', 'docker/Dockerfile', '-t', '<image>', '.']
images: ['<image>']
options:
  logging: CLOUD_LOGGING_ONLY
```

`machineType: E2_HIGHCPU_8` 은 이 프로젝트 쿼터로 거부된다. 기본 머신 타입을 쓴다 —
무료 티어(월 2,500 빌드분) 대상이기도 하다. 빌드는 약 4분 걸린다.

### R2 버킷은 오브젝트 토큰으로 만들 수 없다

*Object Read & Write* 토큰은 `CreateBucket` · `ListBuckets` 에 `AccessDenied` 를 준다.
버킷은 Cloudflare 대시보드에서 미리 만들어 둔다. 오브젝트 읽기/쓰기는 이 토큰으로 된다.

---

## 4. 배포 절차

### Phase 1 — 손으로 띄워서 정상 구동 확인

1. **Supabase** 프로젝트 생성 (리전 `ap-northeast-2` 서울) → Session pooler 문자열 확보
2. **R2** 버킷 `pms-storage-dev` 생성 → API 토큰 (Object Read & Write) 발급
3. **GCP** 프로젝트 생성, 결제 계정 연결, `run` · `cloudbuild` · `artifactregistry` API 활성화
4. Artifact Registry 저장소 `pius` (도쿄) 생성 + **정리 정책**(최근 3개)
5. 키 생성 — `openssl rand -base64 48` (JWT), `openssl rand -base64 32` (RRN)
6. 백엔드 배포
   ```bash
   gcloud run deploy pius-be-dev \
     --source . --region asia-northeast1 \
     --allow-unauthenticated --port 8080 \
     --memory 512Mi --cpu 1 --max-instances 2 --cpu-boost \
     --set-env-vars SPRING_PROFILES_ACTIVE=dev,PIUS_SEED_ENABLED=true,...
   ```
7. **최초 1회** CPU 상시 할당으로 올려 시딩을 끝낸다 (§3-1 참고)
   ```bash
   gcloud run services update pius-be-dev --region asia-northeast1 --no-cpu-throttling
   #  health 가 UP 이 되면
   gcloud run services update pius-be-dev --region asia-northeast1 --cpu-throttling
   ```
   `/actuator/health` → `UP`, Supabase 에 테이블 8개와 시드(인력 20명)가 들어갔는지 확인
8. **도메인 연결** (인증서 발급에 시간이 걸리므로 여기서 시작한다)
   - Google Search Console 에서 `pius.co.kr` 소유 확인 (등록업체 DNS 에 TXT)
   - `gcloud beta run domain-mappings create --service pius-be-dev --domain api.pius.co.kr --region asia-northeast1`
   - 출력된 `CNAME api → ghs.googlehosted.com` 을 등록업체 DNS 에 추가
   - 인증서 자동 발급까지 보통 15분, 최대 24시간
9. **Vercel** — 프로젝트 연결 → Production Branch `dev` → 환경변수 → 커스텀 도메인
   `admin.pius.co.kr` (아래 DNS 표 참고)
   - **Production Branch 는 대시보드에서 손으로 바꿔야 한다.** CLI·API 로 안 된다 (§4-1)
10. 브라우저로 확인 — `siochoi` / `0000` 로그인 → 인사 목록 20명 → 첨부 업로드/다운로드

### Phase 2 — `dev` merge 자동 배포 (완료)

`dev` 에 merge 하면 양쪽 다 자동으로 올라간다.

| | 방식 | 트리거 |
| --- | --- | --- |
| 프론트 | Vercel Git 연동 | Production Branch = `dev` |
| 백엔드 | **GitHub Actions** (`.github/workflows/deploy.yml`) | `push: branches: [dev]` |

#### 백엔드가 Cloud Build 트리거가 아닌 이유

원래 계획은 Cloud Run 콘솔의 "지속적 배포"(Cloud Build 트리거)였다. 그런데
`PIUS-org` 에 설치된 GitHub App 은 Vercel 하나뿐이고 **Cloud Build App 설치는
브라우저에서만 가능하다.**

바꾼 결과가 더 낫다 — **장기 키를 저장하지 않는다.** Workload Identity Federation 으로
GitHub 가 발급한 단기 OIDC 토큰을 GCP 자격증명과 교환한다. 서비스 계정 JSON 키를
저장소 시크릿에 넣는 흔한 방식보다 안전하다. 유출되어도 되돌릴 키 자체가 없다.

#### 흐름

```
dev merge
   ↓
[test]    ./gradlew test  (201건, Testcontainers 는 러너의 Docker 사용)
   ↓      실패하면 여기서 멈춘다
[deploy]  WIF 인증 → docker build/push (러너에서 직접)
   ↓                → gcloud run deploy --image
   ↓                → /actuator/health 가 200 이 될 때까지 확인
Cloud Run 새 리비전
```

#### 구성 요소

| | |
| --- | --- |
| 서비스 계정 | `github-deployer@pius-org.iam.gserviceaccount.com` |
| 역할 | `artifactregistry.writer` · `run.admin` · `iam.serviceAccountUser` — 이 셋뿐이다 |
| WIF 풀 / 프로바이더 | `github` / `github` (issuer `token.actions.githubusercontent.com`) |
| 저장소 시크릿 | `GCP_WIF_PROVIDER` · `GCP_SERVICE_ACCOUNT` (둘 다 리소스 이름일 뿐 비밀값 아님) |

#### 안전장치 — 이게 없으면 아무 저장소나 우리 프로젝트에 배포할 수 있다

프로바이더에 조건을 걸고, 서비스 계정 가장도 같은 저장소로만 묶었다.

```
attributeCondition:  assertion.repository == 'PIUS-org/pius-be'
workloadIdentityUser: principalSet://.../attribute.repository/PIUS-org/pius-be
```

확인:

```bash
gcloud iam workload-identity-pools providers describe github \
  --workload-identity-pool=github --location=global --project pius-org \
  --format='value(attributeCondition)'
```

#### 왜 Cloud Build 를 쓰지 않고 러너에서 빌드하나

처음에는 `gcloud builds submit` 을 썼는데 두 번 막혔다.

1. `machineType: E2_HIGHCPU_8` 이 이 프로젝트 쿼터로 거부됨
2. 소스 tarball 을 `gs://pius-org_cloudbuild` 에 올리는데, 서비스 계정에
   `storage.objectAdmin` 을 줘도 **버킷 접근 권한이 없어** 계속 실패
   (`The user is forbidden from accessing the bucket`)

러너에서 `docker build && docker push` 하면 이 문제가 통째로 사라진다.
필요한 권한은 `artifactregistry.writer` 하나뿐이고, 빌드 로그도 Actions 화면에서
그대로 보인다. 러너가 amd64 라 에뮬레이션도 없다.

그 덕에 서비스 계정 역할을 7개에서 **3개로 줄였다.**

#### 배포 단계에서 절대 하면 안 되는 것

**`gcloud run deploy` 에 `--set-env-vars` 를 넣지 않는다.** `--image` 만 주면 Cloud Run 이
기존 환경변수 13개와 리소스 설정을 그대로 유지한다. 넣는 순간 DB 접속정보와
`RRN_ENCRYPTION_KEY` 가 날아가는데, **그 키를 잃으면 이미 저장된 주민등록번호 암호문을
영영 못 읽는다.**

배포 후 확인:

```bash
gcloud run services describe pius-be-dev --region asia-northeast1 \
  --format='value(spec.template.spec.containers[0].env[].name)' | tr ';' '\n' | wc -l   # 13
```

#### 되돌리는 법

워크플로우 파일만 지우면 손 배포 상태로 돌아간다. 서비스와 환경변수는 그대로 남는다.
리비전 롤백은:

```bash
gcloud run services update-traffic pius-be-dev --region asia-northeast1 \
  --to-revisions <이전-리비전>=100
```

## 4-1. Vercel 에서 손으로 해야 하는 것

### Production Branch 를 `dev` 로 바꾸기

**CLI 로도 API 로도 안 된다.** `PATCH /v9/projects/{id}` 는 `link` 를 additional
property 로 거부하고, `POST /v9/projects/{id}/link` 는 200 을 주면서도 값을 바꾸지 않는다.

> Vercel 대시보드 → 프로젝트 → Settings → Git → **Production Branch** → `dev`

기본값이 `main` 이라 **그대로 두면 `dev` 에 merge 해도 프로덕션 배포가 안 되고
프리뷰 배포만 생긴다.** 프리뷰 URL 은 백엔드 CORS 목록에 없어서 데이터 조회가 실패한다.

### 환경변수는 명시적으로 넣는다

`vercel link` 가 저장소의 `.env.production` 을 읽어 환경변수를 자동으로 만들어 두는데,
값이 `[SENSITIVE]` 로 가려져 CLI 로 확인할 수 없다. 확실히 하려면 지우고 다시 넣는다.

```bash
vercel env rm  NEXT_PUBLIC_API_BASE_URL production --yes
printf 'https://api.pius.co.kr/api/v1' | vercel env add NEXT_PUBLIC_API_BASE_URL production
```

`preview` 스코프에도 같은 값을 넣어야 프리뷰 빌드가 깨지지 않는다 —
`NEXT_PUBLIC_API_BASE_URL` 이 비면 `src/shared/config/env.ts` 가 빌드 중에 throw 한다.

### DNS 레코드 정리

| 이름 | 타입 | 값 |
| --- | --- | --- |
| `api` | CNAME | `ghs.googlehosted.com` |
| `admin` | A | `76.76.21.21` |
| (소유 확인) | TXT | Search Console 이 지정한 값 |

---

## 5. 비용

리뷰 트래픽 기준 **월 1 USD 미만**이다. 완전히 0 은 아니다.

| 서비스 | 무료 한도 | 판정 |
| --- | --- | --- |
| Cloud Run | 월 200만 요청 / 180k vCPU-s / 360k GiB-s | 무료 |
| Cloud Build | 월 2,500 빌드분 | 무료 (Gradle 빌드 ~5분) |
| Artifact Registry | 0.5 GB | 무료 (아래) |
| Cloud Run egress | 도쿄→한국 무료분 없음 (~$0.12/GB) | 리뷰 트래픽이면 무시 가능 |
| 도메인 매핑 | 인증서 포함 무료 | 무료 |
| Supabase | 500MB DB, 프로젝트 2개 | 무료 |
| Cloudflare R2 | 10GB, Class A 100만, egress 무제한 | 무료 |
| Vercel Hobby | 대역폭 100GB, 커스텀 도메인 포함 | 무료 (§6 ToS 주의) |

**Artifact Registry** — 이미지 레이어가 리비전 간에 공유된다. JRE 베이스 레이어(압축 ~70MB)는
한 번만 저장되고 리비전마다 새로 쌓이는 건 앱 jar 레이어(~60MB)뿐이다. 최근 3개만 남기는
정리 정책을 걸면 ~250MB 로 0.5GB 안에 들어온다. 정책이 없으면 계속 커진다.

**도쿄 리전 무료 티어** — 구글 공식 가격 문서는 무료 티어가 Tier 1 리전에 적용된다고 하고
`asia-northeast1` 은 Tier 1 이다. 다만 "미국 3개 리전만"이라고 쓴 2차 자료도 있어 자료가
어긋난다. **첫 달 청구서에서 확인한다.**

---

## 6. 실사용 전환 시 필요한 것

리뷰 환경이라 의도적으로 뺀 것들이다.

| 항목 | 내용 |
| --- | --- |
| **Supabase 일시정지** | 무료 프로젝트는 7일간 요청이 없으면 자동 정지된다. 대시보드에서 재개 버튼 한 번이면 되므로 상시 핑 장치는 만들지 않았다. 실사용 시엔 Cloud Scheduler 잡(월 3개 무료)이 `/actuator/health` 를 주기적으로 호출하면 된다 — Actuator 의 DB 인디케이터가 `SELECT 1` 을 실행한다 |
| **초기 마스터 계정** | 실사용 DB 에는 데모 데이터를 넣으면 안 되므로 부트스트랩 컴포넌트가 따로 필요하다. 리뷰 환경은 데모 시더가 그 역할을 겸한다 |
| **데모 시더 끄기** | `PIUS_SEED_ENABLED` 를 빼고 `prod` 프로필을 쓴다. `prod` 는 프로필과 프로퍼티 양쪽으로 막혀 있다 |
| **Vercel Hobby ToS** | Vercel 은 Hobby 를 비상업 용도로 한정하고 "급여를 받는 인력이 만든 프로젝트"를 상업적 사용으로 본다. 실제 운영을 시작하면 Pro(월 $20)로 올리거나 FE 도 Cloud Run 으로 옮겨야 한다 |
| **시드 비밀번호** | 데모 계정은 전부 `0000` 이고 `admin.pius.co.kr` 은 공개다. 리뷰가 끝나면 서비스를 내리거나 비밀번호를 바꾸는 편이 낫다 |
| **시크릿 관리** | 지금은 평문 환경변수라 GCP 콘솔·리비전 이력에 남는다. Viewer 권한만 있으면 읽히므로 프로젝트 IAM 을 좁게 유지한다. Secret Manager 로 옮기는 건 환경변수 참조만 바꾸면 되고 코드 변경은 없다. **`RRN_ENCRYPTION_KEY` 는 절대 바꾸지 않는다** — 바꾸는 순간 기존 암호문을 못 읽는다 |
| **콜드 스타트** | 유휴 후 첫 요청 15~25초. 실사용에선 `min-instances=1`(무료 티어 초과) 또는 CRaC/AppCDS 검토 |
| **호스트명** | 리뷰 환경이 `api` · `admin` 을 이미 쓰고 있다. 실사용 환경을 따로 띄운다면 이 환경을 승격시킬지 리뷰용을 옮길지 그때 정한다 |

---

## 7. 중지와 재가동

2026-12-04 에 비용을 멈추려고 꺼두었다. **데이터는 전부 그대로다** —
Supabase DB · R2 첨부파일 · Artifact Registry 이미지 모두 보존돼 있다.

### 무엇을 껐나

| | |
| --- | --- |
| Cloud Run ingress | `all` → **`internal`** (공개 인터넷에서 닿지 않는다) |
| Cloud Run IAM | `allUsers` 의 `run.invoker` 제거 |
| GitHub Actions `deploy` | **비활성화** — `dev` 에 merge 해도 빌드·배포가 돌지 않는다 |

서비스 자체와 **도메인 매핑 · TLS 인증서는 남겨 두었다.** 지우면 재가동할 때
인증서 발급을 다시 15분 기다려야 한다.

### 왜 이 방식인가

Cloud Run 은 `min-instances=0` 이라 유휴 시 인스턴스가 없어 과금되지 않는다.
비용이 생기는 지점은 **요청이 들어올 때의 CPU·메모리와 egress** 뿐이고,
도쿄 리전에는 무료 egress 구간이 없다. 그래서 "요청이 못 들어오게 막는 것" 이
곧 "비용을 0으로 만드는 것" 이다. 서비스를 지울 필요가 없다.

> 참고 — §5 에 적어둔 "도쿄 리전에 무료 티어가 실제로 적용되는지" 는 첫 청구서로
> 확인됐다. 3개월 남짓 쓰고 **₩1,137** 이 청구됐다. Artifact Registry(341MB) ·
> GCS(0.37MB) · Cloud Build(1건) 는 모두 무료 한도 안이었으므로, 남는 항목은
> Cloud Run 의 컴퓨팅과 egress 다. 기대만큼 무료 티어가 먹지 않았다고 보는 편이 맞다.

### 다시 켜기

```bash
# 1. 공개 접속 복구
gcloud run services update pius-be-dev --region asia-northeast1 --project pius-org --ingress all
gcloud run services add-iam-policy-binding pius-be-dev --region asia-northeast1 --project pius-org \
  --member=allUsers --role=roles/run.invoker

# 2. 자동 배포 복구
gh workflow enable deploy.yml --repo PIUS-org/pius-be

# 3. 확인 — Supabase 가 7일 유휴로 정지돼 있으면 대시보드에서 먼저 재개한다
curl -s https://api.pius.co.kr/actuator/health      # UP
```

첫 요청은 콜드 스타트로 **15~25초** 걸린다 (§3-1).

환경변수 13개는 서비스에 그대로 남아 있어 다시 넣을 필요가 없다.
값 자체는 `~/pius-deploy.env` 에도 보관돼 있다 — `RRN_ENCRYPTION_KEY` 는
**절대 새로 만들면 안 된다.** 바꾸는 순간 기존 주민등록번호 암호문을 못 읽는다.

### 프론트는 그대로 두었다

Vercel Hobby 는 무료라 끌 이유가 없다. 다만 백엔드가 막혀 있어 로그인부터 실패한다.
`admin.pius.co.kr` 은 열리지만 쓸 수는 없는 상태다.

