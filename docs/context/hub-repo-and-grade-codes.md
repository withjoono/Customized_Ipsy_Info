---
name: hub-repo-and-grade-codes
description: Hub 코드가 어느 폴더에 있는지(사본 함정), 학년 코드 두 체계, Hub NEIS 응답의 한계
type: reference
source: claude.ai 프로젝트 기억(맞춤 입시 정보)에서 이관, 2026-10-25
---

# Hub 저장소 위치와 학년 코드

API 계약 본문은 `schema-and-hub-contracts.md`, 설계 배경은 `docs/입시캘린더-기획.md` §1.6·§1.8 에 있다. 여기엔 **그곳에 없는 것만** 적는다.

## Hub 코드는 `E:\Dev\github\Hub\` 안을 본다

- 정본: `E:\Dev\github\Hub\Hub-Backend`, `E:\Dev\github\Hub\Hub-Frontend`.
- 최상위 `E:\Dev\github\Hub-Backend`·`E:\Dev\github\Hub-Frontend` 는 **다른 사본이며 NEIS 모듈이 없다.** 계약을 확인하거나 위젯을 참고할 땐 반드시 `Hub/` 쪽을 연다.
- NEIS 구현: `Hub/Hub-Backend/src/modules/neis/` · 위젯: `Hub/Hub-Frontend/src/components/dashboard/{schedule,meal,timetable}-widget.tsx`

## 학년 코드 — 두 체계를 섞지 말 것

| 체계 | 표기 | 의미 |
|---|---|---|
| 학생 아이디 | `26h1`/`h2`/`h3`/`h4` | 2026학년도 기준 고1 / 고2 / 고3 / **N수생** (사용자 확인 완료) |
| Hub 프론트 라우트 | `/h1` `/h2` `/h3` `/h4` `/j` | 예비고1 / 고1 / 고2 / N수생 / **고3** |
| Hub 프론트 Grade 타입 | `"0"\|"1"\|"2"\|"2N"\|"3"` | `use-grade-store.ts` |
| Hub 프로파일 API | `grade: number` | 재수생 표현 불가 → 아이디 파생 우선 |

> CLAUDE.md 에는 "h4 이상은 재수생 전용 표기로 간주(정확한 표기 미확정)"라고 적혀 있으나, **`h4` = N수생은 사용자 확인을 마쳤다.** `h5` 이상의 표기만 미확정이다.

혼동하면 전 사용자의 학년이 한 칸씩 어긋난다.

## Hub NEIS — 계약서에 없는 엔드포인트와 한계

`schema-and-hub-contracts.md` 의 두 경로 외에 Hub 에는 다음도 있다(필요해지면 쓴다, 직접 NEIS 호출 금지 원칙은 동일).

| 엔드포인트 | 인증 | 비고 |
|---|---|---|
| `GET {HUB}/neis/schedule?atpt_code=&schul_code=&from_date=&to_date=` | 공개 | 위젯용, 날짜 YYYYMMDD |
| `POST`/`DELETE {HUB}/neis/my-school` | 사용자 JWT | 학교 연동/해제 |
| `GET {HUB}/neis/schools?q=` | 공개 | 2글자 이상 |
| `GET {HUB}/neis/meal`, `/neis/timetable` | 공개 | 급식·시간표 |
| `POST {HUB}/neis/schedule/refresh` | 사용자 JWT | 24h 캐시 무효화 |

**한계**: NEIS 원본의 `ONE~SIX_GRADE_EVENT_YN`(학년별 대상 플래그)을 Hub 가 버린다. 그래서 행사명의 '3학년'·'고2' 표기로만 학년을 판별하고 있다. 정확도를 올리려면 **Hub 에 학년 필드 추가를 요청**하는 것이 정답이다(우리 쪽에서 NEIS 를 직접 붙여 해결하지 않는다).
