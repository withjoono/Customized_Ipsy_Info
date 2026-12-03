---
name: deploy-and-ownership
description: T맞춤정보의 git remote·Firebase site·App Engine 배포 상태와 시크릿 파일 취급
type: reference
---

# 배포와 소유권

## git remote (2026-09-03 실측)

이 리포는 Saenggi-Book 을 복제해 만들어졌고, 한동안 `origin` 이 원본을 가리켰다. 현재는 교정된 상태다.

```
origin  https://github.com/withjoono/Customized_Ipsy_Info.git (fetch)
origin  https://github.com/withjoono/Customized_Ipsy_Info.git (push)
```

`.git/config` 도 동일. 브랜치 `main`, upstream `origin/main`.

**push 전에 `git remote -v` 를 다시 확인한다.** 어긋나 있으면:

```bash
git remote set-url origin https://github.com/withjoono/Customized_Ipsy_Info.git
```

어긋난 채 push 하면 생기북 리포에 커밋이 들어간다.

혼선의 뿌리 두 가지(사고 교훈):
- `withjoono/Saenggi-Book.git` 은 생기북 앱 저장소가 아니라 Hub·ExamHub 등 수십 개 프로젝트를 통째로 담은 **잡동사니 모노레포**다. 그 리포에서 이 앱 소스를 가져오지 말 것.
- 2026-07-16 까지 `E:\Dev\github` **루트 자체**가 `.git` 을 가진 저장소였고 origin 이 `withjoono/Customized_Ipsy_Info` 였다(하위 폴더 110개 스냅샷, 미푸시 275커밋). 삭제해서 지금 루트는 순수 컨테이너 폴더다. git 명령은 반드시 `E:\Dev\github\Customized_Ipsy_Info` 안에서 친다 — 루트에서 치면 "not a git repository" 가 정상이다.

## GitHub Actions (2026-10-25 확인)

`.github/workflows/` 에 두 개. **main push 시 백엔드가 자동 배포된다.**

| 워크플로 | 트리거 | 하는 일 |
|---|---|---|
| `verify-connection-budget.yml` | push·PR(`infocast-backend/**`, 워크플로 변경 시), 수동 | 가짜 URL 로 DB 커넥션 예산 테스트. 클라우드 자격증명·DB 접근 없음 |
| `deploy-backend.yml` | `push(main)` 및 `workflow_dispatch(main)` | OIDC 로 GCP 인증 → Secret 에서 `app.yaml` 생성 → 커넥션 정책 적용·검증 → 권한 점검 → push 또는 수동 `validate_only=false`일 때 `gcloud app deploy` |

- 인증은 GitHub OIDC(Workload Identity). `GCP_SA_KEY` 없음. 저장소 변수 `GCP_WIF_PROVIDER`·`GCP_DEPLOY_SERVICE_ACCOUNT`, 암호화 시크릿 `BACKEND_APP_YAML_B64`(값은 GitHub 에만 있다).
- 기본값 `validate_only=true` 는 배포·Cloud Build 없이 검증만. 실제 배포는 `false` 를 명시 — **실서비스 배포이므로 사용자 확인 후에만.**
- 커넥션 예산: ORM 풀당 커넥션 1개, App Engine `min_instances=0 / max_instances=1`. 공유 Cloud SQL 커넥션 고갈 방지용. 런타임(`src/prisma/db-pool-policy.ts`)과 배포 단계(`apply-connection-policy.py`) 양쪽에서 강제한다. 커밋된 `app.yaml` 의 max 2 는 배포 시 정책으로 1 로 덮인다.
- 비공개 리포라 Actions 분 단위 과금 가능 — 무료 한도 확인 후 실행.
- 상세: `infocast-backend/CI_DEPLOYMENT.md`, `infocast-backend/CONNECTION_BUDGET.md` (옮기지 않고 연결만).

**프론트 자동 배포를 붙이려면** 필요한 것: `FIREBASE_SERVICE_ACCOUNT`(또는 OIDC) 시크릿, 빌드 전에 `VITE_API_BASE_URL`·`VITE_HUB_URL`·`VITE_APP_URL` 을 저장소 변수로 주입(`frontend-build-env.md` — 비면 깨진 번들이 나간다), 배포 명령은 반드시 `--only hosting:infocast-front`.

## Firebase Hosting

`infocast-frontend/firebase.json` — hosting 블록 **1개**, `"target": "infocast-front"`, `public: "dist"`, SPA rewrite.

`infocast-frontend/.firebaserc`

```json
{ "projects": { "default": "ts-front-479305" },
  "targets": { "ts-front-479305": { "hosting": { "infocast-front": ["infocast-front"] } } } }
```

- 배포는 **항상** `firebase deploy --only hosting:infocast-front`.
- `package.json` 에 배포 스크립트가 **없다.** 손으로 치게 되므로 target 누락 위험이 T검색보다 높다.
- `--only hosting` (target 생략)은 금지. 2026-05-16 에 생기북 빌드가 Hub 의 `ts-front-479305` site 를 덮어써 `www.tskool.kr` 이 생기북을 서빙한 사고가 있었다.

## App Engine

- service 명 `infocast-backend`, 프로젝트 `ts-back-nest-479305`.
- 위성앱 레지스트리 기준 **미배포**. (컨테이너 외부 네트워크가 막혀 live 확인은 못 함 — `gcloud app services list --project ts-back-nest-479305` 로 확인 필요.)
- 커밋된 `app.yaml`: `runtime: nodejs22`, `service: infocast-backend`, `instance_class: F1`, `entrypoint: node dist/main.js`, `automatic_scaling` min 0 / max 2, `handlers: url /.* secure: always`. **시크릿 없음** — 주석에 "여기 평문 금지" 명시.
- `gcp-build` = `prisma generate && nest build`.

## 시크릿 파일

`infocast-backend/app.deploy.yaml` 은 `.gitignore` 에 있어 **추적되지 않는다**(`git ls-files` 확인 — 추적되는 env 계열은 `.env.example` 두 개뿐).

들어 있는 키 (값은 여기 옮기지 않는다):

`NODE_ENV` `PORT` `SERVICE_ID` `VERTEX_LOCATION` `VERTEX_EMBEDDING_MODEL` `DATABASE_URL` `AUTH_JWT_SECRET` `AUTH_SERVICE_SECRET` `HUB_BASE_URL` `HUB_INTERNAL_BASE_URL` `FRONTEND_URL` `ADMIN_EMAILS` `GCP_PROJECT_ID`

값 중 비밀이 아닌 것만 기록해 둔다.

- DB 계정: `infocast_app`, 스키마 `infocast`
- `HUB_BASE_URL` = `HUB_INTERNAL_BASE_URL` = Hub App Engine 기본 도메인 (`https://ts-back-nest-479305.du.r.appspot.com`)
- `FRONTEND_URL` = `https://infocast-front.web.app` (CORS / SSO redirect 허용 대상)
- `AUTH_JWT_SECRET` 은 **생태계 공유 Base64 값. 변경 시 전 위성앱 세션 무효화.**

**규칙**: `app.deploy.yaml` 을 커밋하지 않는다. `.gitignore` 에서 그 줄을 지우지 않는다. `ADMIN_EMAILS` 포함해 값을 문서·이슈·로그로 옮기지 않는다.

## 작업 트리 주의

커밋되지 않은 남의 진행 중 변경이 남아 있을 수 있다(2026-10-25 기준 `infocast-frontend/src/store/auth.ts` 의 Hub 로그인 폴백 수정이 미커밋). 작업 전 `git status` 로 확인하고 덮어쓰지 않는다. 원격이 앞서 있으면(GitHub 웹에서 커밋됨) 로컬 미추적 파일이 원격 파일과 충돌할 수 있으니 `git fetch` 후 비교부터 한다.
