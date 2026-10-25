# docs/context — 코드 작업용 맥락 색인

Claude Code 는 루트 `CLAUDE.md` 를 통해 이 파일과 `AGENTS.md` 를 자동으로 읽는다.
**규칙 본문은 `AGENTS.md`** 에 있고, 여기 파일들은 필요할 때만 여는 배경 자료다.

| 파일 | 언제 읽나 |
|---|---|
| `deploy-and-ownership.md` | 배포·GitHub Actions(수동 배포 워크플로)·Firebase target·git remote·시크릿 파일을 건드릴 때 |
| `schema-and-hub-contracts.md` | Prisma 마이그레이션, Hub SSO·프로파일·NEIS 계약, 발송 스케줄러 |
| `frontend-build-env.md` | 프론트 빌드·환경변수·배포본이 깨진 원인을 볼 때 |
| `hub-repo-and-grade-codes.md` | Hub 코드를 열어 볼 때(사본 함정), 학년 코드 변환, NEIS 한계 |
| `seed-data-and-dev-env.md` | 캘린더 시드 추가·수정, 대량 조회, 리눅스에서 빌드·렌더 확인 |

## 저장소 안 다른 설계 문서 (옮기지 않고 연결만)

| 문서 | 내용 |
|---|---|
| `docs/핸드오프-가이드.md` | 전체 설계·구현 Phase |
| `docs/입시캘린더-기획.md` | 캘린더 결정 전부 — 왜 캘린더인가(§0), 시드 출처(§1.1~1.2, 1.7, 1.9), 대학명 canonical(§1.3), 공개 페이지(§1.4), 학년 분기·아이디 파생(§1.5~1.6), NEIS(§1.8), 기간 필터(§1.10), 비로그인 개방(§1.11) |
| `docs/ui-ux-redesign.md` | UI 리디자인 메모 |

## 범위 경계

- 소유자가 따로 구상 중인 **학부모 상담 관리·자동 안내 시스템(상담 CRM)** 은 이 저장소에서 구현하기로 정해진 바 없다. 이 앱에 상담 기록·학생 개인정보 저장 기능을 임의로 붙이지 말 것.
- 학생·학부모 개인정보, 비밀번호, API 키는 이 폴더를 포함해 저장소 어디에도 적지 않는다(`AGENTS.md` 고유 규칙 6).
