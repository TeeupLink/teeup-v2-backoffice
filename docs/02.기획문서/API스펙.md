기준: teeup-v2-backoffice @ 3adc12b, teeup-v2-backend @ 0a75afa (2026-12-05 현행화)

# API 스펙

**프로젝트명**: 티업링크 백오피스 재구축
**작성일**: 2026-10-28 (현행화 2026-12-05)
**버전**: v1.1
**입력**: [기능명세서](기능명세서.md), 백오피스 호출 코드 `src/features/*/api.ts`·`src/app/*`·`src/components/form/LookupSelect.tsx`, 백엔드 `teeup-v2-backend/routers/admin/*`
**구현 이슈**: teeup-v2-backend #46 (정규화·신설), #49 (감사 로그), #50 (활동 로그), #51 (빌링), #48 (토스 인증 헤더)

> 2026-12-05 현행화: 2장 표를 **백오피스가 실제로 호출하는 API**와 백엔드 라우터의 실제 메서드·경로로 다시 만들었습니다. 상태 열의 뜻이 바뀌었습니다(아래 2장 머리말). 계획만 있고 만들어지지 않은 엔드포인트는 2.10에 모았습니다. 요청 필드의 세부는 백엔드 `schemas/`와 각 라우터의 Pydantic 모델이 기준입니다.

---

## 1. 공통 사항

| 항목 | 내용 |
|------|------|
| Base URL | `/api/v1/admin` (백엔드 `routers/admin/__init__.py` `APIRouter(prefix="/admin")`, `main.py`에서 `/api/v1` 아래 등록). 백오피스는 상대 경로 `/api/v1` 로 호출(`lib/api/client.ts`) |
| 운영 배치 | GCP Cloud Run 컨테이너 하나가 API(`/api/v1/*`)와 정적 파일 두 벌을 같이 서빙. 백오피스 정적 파일은 `admin.teeup.kr` 호스트로 들어온 요청에만 나가고 Basic 인증을 거침(`static_serving.py`, 환경변수 `STATIC_ADMIN_DIR`·`ADMIN_HOSTS`·`ADMIN_BASIC_USER`·`ADMIN_BASIC_PASSWORD`). 개발은 Vite proxy |
| 인증 | `Authorization: Bearer {JWT}` (`POST /login` 발급) |
| CSRF | POST·PUT·PATCH·DELETE는 `X-CSRF-Token` 필수. `GET /api/v1/auth/csrf-token`으로 요청마다 발급(일회성). `CSRFProtectionMiddleware`(`utils/csrf_protection.py`) |
| 형식 | JSON, UTF-8. 금액은 원 단위 정수 |
| 앱 호환 | `/api/v1/admin` 밖의 앱 API 응답은 바꾸지 않음 (NFR-013) |

### 1.1 목록 요청·응답

신설·정규화된 목록(`PageParams` 사용: 가입신청·문의·신고·차단·감사 로그·결제·구독·청구 실패·약관 동의·lookup)은 아래 계약을 따릅니다(`routers/admin/pagination.py`).

| 쿼리 | 타입 | 기본 | 설명 |
|------|------|------|------|
| page | int ≥ 1 | 1 | 1-base |
| size | 20·50·100 | 20 | 그 외 값은 422. `size` 가 없으면 `limit` 을 씀 |
| sort | string | 엔드포인트별 | `created_at`(오름), `-created_at`(내림). 허용 필드 밖은 422 |
| q | string ≤ 100 | - | 검색어 |
| (필터) | | | 엔드포인트별. 다중 값은 반복 키 `status=A&status=B` |

```json
{ "items": [ ... ], "total": 132, "page": 1, "size": 20 }
```

예전 목록(회원·클럽·클럽 멤버·라운딩·소셜·공지·FAQ·관리자·알림 등)은 아직 `page`·`limit`·`search`·`status_filter` 같은 예전 파라미터와 예전 응답 키를 씁니다. 백오피스는 각 `api.ts`의 쿼리 변환(예: `mapUsersQuery`)과 `lib/api/envelope.ts` `toPage()`로 맞춥니다. 프론트 `useListQuery`는 모든 목록에 `limit`(= size)을 함께 보냅니다.

### 1.2 일괄 처리

```
POST /{resource}/bulk
{ "ids": [1, 2, 3], "action": "approve", "reason": "선택", "status": "선택" }

200
{ "succeeded": [1, 3], "failed": [ { "id": 2, "message": "이미 처리된 신청입니다" } ] }
```

- 최대 100건(`BULK_MAX`). 건별로 독립 처리(한 건 실패가 나머지를 롤백하지 않음), 중복 id 는 한 번만
- 감사 로그: 성공 건은 각 처리 함수가, 실패 건은 `audit_as` 지정 시 FAIL 로 기록
- 사용: `/join-requests/bulk`, `/users/bulk`, `/inquiries/bulk`, `/reports/bulk`. 점수 일괄은 형식이 다름(API-089)

### 1.3 에러

| HTTP | 형식 | 상황 |
|------|------|------|
| 400 | `{ "detail": "메시지" }` | 업무 규칙 위반 |
| 401 | `{ "detail": "..." }` | 토큰 없음·만료 |
| 403 | `{ "detail": "..." }` | 권한 없음("이 기능에 대한 접근 권한이 없습니다."), CSRF 토큰 없음·불일치 |
| 404 | `{ "detail": "..." }` | 대상 없음 |
| 409 | `{ "detail": "..." }` | 상태 충돌 (예: 정기결제 비활성 시 재청구, 규정이 남은 카테고리 삭제, 게시된 약관 수정) |
| 422 | `{ "detail": "..." \| [ ... ] }` | 검증 실패 (size·sort 위반 포함) |

프론트(`lib/api/errors.ts`)는 `detail` 문자열 → `detail` 배열의 첫 메시지 → `message` 순으로 읽고, `code` 필드가 있으면 `CSRF`·`INACTIVE`를 구분합니다. 백엔드가 403 에 `code` 를 붙이는 처리는 이번 확인에서 찾지 못했습니다(3장 메모).

### 1.4 권한 적용 방식

권한 표는 `routers/admin/permissions.py` `PERMISSIONS` 한 곳(정보구조도 3장과 같음). 라우터 단위로 `require_resource("<영역>")`를 붙이고 **HTTP 메서드로 읽기/쓰기를 판단**합니다(GET·HEAD·OPTIONS = read, 그 외 = write). SUPER_ADMIN 은 항상 write, 역할이 비었거나 알 수 없으면 권한 없음.

| 라우터 | 의존성 |
|--------|--------|
| auth, profile, search, dashboard, upload, notifications, lookup | 인증만 (`get_admin_user`) |
| admins | `require_super_admin` |
| users, activities | `require_resource("users")` |
| clubs | `require_resource("clubs")` |
| join_requests | `require_resource("joinRequests")` |
| rounds, meetings, scores | `require_resource("meetings")` |
| notices, faq, terms | `require_resource("content")` |
| inquiries | `require_resource("inquiries")` |
| reports | `require_resource("reports")` |
| payments, billing | `require_resource("payments")` |
| billing_sandbox | `require_resource("billingSandbox")` |
| audit_logs | `require_resource("auditLogs")` |
| kpi | `require_resource("kpi")` |

`GET /me` 응답에 `permissions`(영역별 `read`·`write`·null)가 들어갑니다.

---

## 2. 엔드포인트 목록

경로는 `/api/v1/admin` 생략(앱 공용은 "(앱 공용)" 표시). **상태** 열: `사용` = 백오피스가 호출함, `미사용` = 백엔드에 있으나 백오피스가 호출하지 않음. 계획했으나 없는 것은 2.10. **BE** 열은 엔드포인트를 넣거나 크게 바꾼 백엔드 커밋입니다(확인한 것만).

### 2.1 인증·공통

| API-ID | Method | URL | 기능 | 상태 | 권한 | BE | F-ID |
|--------|--------|-----|------|------|------|----|------|
| API-000 | GET | /api/v1/auth/csrf-token (앱 공용) | CSRF 토큰 발급 | 사용 | 공개 | | F-011 |
| API-001 | POST | /login | 로그인 → `access_token` | 사용 | 공개 | 850b58c (PBKDF2) | F-010 |
| API-002 | POST | /logout | 로그아웃 | 사용 | 인증 | | F-010 |
| API-003 | GET | /me | 내 정보 + permissions | 사용 | 인증 | c905ecc | F-013 |
| API-004a | GET | /profile | 내 계정 조회 | 사용 | 인증 | 964c9ef | F-081 |
| API-004 | PUT | /profile | 이름·전화 수정 | 사용 | 인증 | 964c9ef | F-081 |
| API-005 | PUT | /password | 내 비밀번호 변경 (현재·새·확인) | 사용 | 인증 | 964c9ef | F-081 |
| API-006 | GET | /search | 통합 검색 `q`, `limit`(기본 5), `types` — 역할 범위로 거름. 응답 `users`·`clubs`·`meetings`·`admins` (각 `link` 포함) | 사용 | 인증 | 964c9ef | F-015 |
| API-007 | POST | /upload | 에디터 이미지 업로드 | 사용 | 인증 | | F-007 |
| API-008 | GET | /lookup/users | 회원 선택용 (`q`, `size`) | 사용 | 인증 | c905ecc | F-008 |
| API-009 | GET | /lookup/clubs | 클럽 선택용 (`q`, `size`, `include_inactive`) | 사용 | 인증 | c905ecc | F-008 |
| API-010 | GET | /lookup/clubs/{id}/members | 클럽 멤버 선택용 | 미사용 | 인증 | c905ecc | - |
| API-011 | GET | /notifications | 관리자 알림 (`limit`, `status_filter` UNREAD·READ, `type_filter`) — `admin_notifications` | 사용 | 인증 | 964c9ef | F-016 |
| API-012 | PUT | /notifications/{id}/read | 읽음 | 사용 | 인증 | | F-016 |
| API-013 | PUT | /notifications/read-all | 모두 읽음 | 사용 | 인증 | | F-016 |
| API-014 | GET | /notifications/unread-count | 배지용 `{count}` | 사용 | 인증 | 964c9ef | F-016 |
| - | POST | /generate-client-token | 예전 기능 | 미사용 | 인증 | | - |
| - | GET | /settings | 예전 기능 | 미사용 | 인증 | | - |

### 2.2 대시보드·KPI

| API-ID | Method | URL | 기능 | 상태 | 권한 | BE | F-ID |
|--------|--------|-----|------|------|------|----|------|
| API-020 | GET | /dashboard/todo | `{join_requests, unanswered_inquiries, today_rounds, pending_reports}` (권한 밖 null) | 사용 | 인증 | c905ecc | F-020 |
| API-021 | GET | /dashboard/stats | `{total_users, total_clubs, total_meetings, weekly_rounds}` | 사용 | 인증 | | F-021 |
| API-022 | GET | /dashboard/activities | 최근 활동 | 미사용 | 인증 | | - |
| API-023 | GET | /kpi | `from`·`to`(YYYY-MM-DD), `interval` day·week·month → 기간 시계열·합계·이전 기간·4주 리텐션. `revenue` 는 항상 null | 사용 | kpi (SUPER) | f971d3a | F-130 |
| - | GET | /dashboard | 예전 요약 (8b71820 에서 500 원인 제거) | 미사용 | 인증 | 8b71820 | - |

### 2.3 업무

| API-ID | Method | URL | 기능 | 상태 | 권한 | BE | F-ID |
|--------|--------|-----|------|------|------|----|------|
| API-030 | GET | /join-requests | 전 클럽 PENDING 멤버십 (`q`, `club_id`, `date_from`, `date_to`, `sort`) | 사용 | joinRequests | c905ecc | F-040 |
| API-031 | POST | /join-requests/bulk | `approve`·`reject` (`ids` = membership_id, `reason`) | 사용 | joinRequests | c905ecc | F-040 |
| API-032 | GET | /join-requests/history | 처리 이력 (감사 로그 기반) | 사용 | joinRequests | eff9236 | F-040 |
| API-033 | PUT | /clubs/{cid}/members/{uid}/approve·reject | 행 단위 승인·거절 | 미사용 (행 작업도 bulk 로 처리) | clubs | | - |
| API-040 | GET | /inquiries | `status`(다중), `type`, `q`, `date_from`, `date_to`, `sort` | 사용 | inquiries | c905ecc | F-070 |
| API-041 | POST | /inquiries/bulk | `{action: "status", status}` | 사용 | inquiries | c905ecc | F-070 |
| API-042 | GET | /inquiries/{id} | 상세 + 답변 | 사용 | inquiries | | F-071 |
| API-042a | PUT | /inquiries/{id}/status | 상태 변경 | 사용 | inquiries | | F-071 |
| API-042b | PUT | /inquiries/{id} | 문의 수정 | 미사용 | inquiries | | - |
| API-043 | POST | /inquiries/{id}/responses | 답변 `{content, is_internal, set_status?}` | 사용 | inquiries | 558e1cc | F-071 |
| API-043a | PUT·DELETE | /inquiries/{id}/responses/{rid} | 답변 수정·삭제 | 사용 | inquiries | | F-071 |
| API-050 | GET | /reports | `status`(다중), `target_type`, `reason`, `target_id`, `reporter_id`, `date_from`, `date_to` | 사용 | reports | b0453d5 | F-100 |
| API-051 | GET | /reports/{id} | 상세 + 대상 + 같은 대상 신고(`same_target`, `same_target_count`) | 사용 | reports | b0453d5 | F-100 |
| API-052 | PUT | /reports/{id} | `{status, admin_note}` | 사용 | reports | b0453d5 | F-100 |
| API-053 | POST | /reports/bulk | 상태 일괄 (`action`·`status`, `reason` = 메모). 백오피스는 검토중·기각만 씀 | 사용 | reports | b0453d5 | F-100 |
| API-054 | GET | /blocks | 차단 관계 (`user_id` 선택) | 사용 | reports | b0453d5 | F-101 |
| API-055 | DELETE | /blocks/{id} | 차단 해제 (`reason` 필수) | 사용 | reports | b0453d5 | F-101 |

### 2.4 회원

| API-ID | Method | URL | 기능 | 상태 | 권한 | BE | F-ID |
|--------|--------|-----|------|------|------|----|------|
| API-060 | GET | /users | 목록 — 예전 파라미터 `page`, `limit`, `search`, `status_filter`, `sort_order`(oldest·latest). 응답에 `club_count`, `last_login_at` | 사용 | users | ab04a6e | F-030 |
| API-061 | POST | /users/bulk | `activate`·`deactivate` (`reason`) | 사용 | users | c905ecc | F-030 |
| API-063 | POST | /users | 회원 생성 | 사용 | users | ab04a6e | F-031 |
| API-063a | PUT | /users/{id} | 회원 수정 (필드 단위 에러) | 사용 | users | ab04a6e | F-031 |
| API-063b | DELETE | /users/{id} | 삭제 (`reason`) | 사용 | users | | F-031 |
| API-063c | GET | /users/create, /users/create/clubs | 생성 화면 옵션 (예전) | 미사용 | users | | - |
| API-064 | GET | /users/{id} | 상세 (VIEW_PII 기록) | 사용 | users | ab04a6e | F-032 |
| API-065 | GET | /users/{id}/clubs · /meetings · /handicap-history | 탭 데이터 (`page`, `limit`) | 사용 | users | | F-032 |
| API-066 | GET | /users/{id}/activities | 활동 타임라인 (`types` 다중, `from`, `to`, `cursor`, `size` 기본 30·최대 100) — 커서 응답 | 사용 | users | 1eb99e2 | F-033 |
| API-067 | GET | /users/{id}/terms-agreements | 약관 동의 이력 | 사용 | users | ea28e49 | F-111 |
| API-068 | PUT | /users/{id}/clubs/{cid}/note | 클럽별 메모 `{note}` | 사용 | users | ea28e49 | F-034 |
| - | GET | /users/search | 예전 회원 검색 (`/lookup/users`로 대체) | 미사용 | users | | - |

### 2.5 클럽

| API-ID | Method | URL | 기능 | 상태 | 권한 | BE | F-ID |
|--------|--------|-----|------|------|------|----|------|
| API-070 | GET | /clubs | `page`, `limit`, `status_filter`(ACTIVE·INACTIVE), `search`, `type`, `sido_code`, `include_deleted`(기본 false), `sort`(name·member_count·created_at) + `pending_count` | 사용 | clubs | 900d4b5, 1b94bd1 | F-041 |
| API-072 | POST | /clubs | 생성 | 사용 | clubs | | F-042 |
| API-072a | GET·PUT·DELETE | /clubs/{id} | 상세·수정(상태 변경 시 `reason`)·삭제(`reason`) | 사용 | clubs | 900d4b5 | F-042 |
| API-073 | GET | /clubs/{id}/members | `search`, `role_filter`, `status_filter`, 페이징 | 사용 | clubs | 900d4b5 | F-043 |
| API-073a | GET | /clubs/{id}/pending-members | 예전 대기 멤버 | 미사용 | clubs | | - |
| API-074 | PUT | /clubs/{id}/members/{uid}/role | 역할 변경 `{new_role}` (LEADER 지정은 원자적 교체, 리더 강등 차단) | 사용 | clubs | f231e1f, 1b94bd1 | F-043 |
| API-074a | DELETE | /clubs/{id}/members/{uid} | 내보내기 (`reason`) | 사용 | clubs | | F-043 |
| API-074b | POST | /clubs/{id}/members | 멤버 추가 | 미사용 | clubs | | - |
| API-075 | POST | /clubs/{id}/leader | 리더 교체 `{new_leader_id, reason}` (한 트랜잭션) | 사용 | clubs | 900d4b5 | F-044 |
| API-076 | GET·POST | /clubs/{id}/notices | 클럽 공지 목록(`q`)·작성 | 사용 | clubs | 32086a4 | F-045 |
| API-076a | GET·PUT·DELETE | /clubs/{id}/notices/{nid} | 클럽 공지 상세·수정·삭제 | 사용 | clubs | | F-045 |
| API-077 | GET·POST | /clubs/{id}/regulations | 규정 목록·작성 | 사용 | clubs | | F-046 |
| API-077a | GET·PUT·DELETE | /clubs/{id}/regulations/{rid} | 규정 상세·수정·삭제 | 사용 | clubs | | F-046 |
| API-077b | GET·POST | /clubs/{id}/regulations/categories | 카테고리 목록·추가 | 사용 | clubs | | F-046 |
| API-077c | PUT·DELETE | /clubs/{id}/regulations/categories/{cid} | 이름 수정·삭제 (규정이 남아 있으면 409) | 사용 | clubs | 32086a4 | F-046 |
| API-078 | GET·POST | /clubs/{id}/fees | 회비 항목 | 사용 | clubs | | F-047 |
| API-078a | PUT·DELETE | /clubs/{id}/fees/{fid} | 회비 수정·삭제 | 사용 | clubs | | F-047 |
| API-079 | GET | /api/v1/sido-list, /api/v1/gungu-list (앱 공용) | 지역 | 사용 | 공개 | | F-042 |

### 2.6 모임 (라운딩·소셜)

| API-ID | Method | URL | 기능 | 상태 | 권한 | BE | F-ID |
|--------|--------|-----|------|------|------|----|------|
| API-080 | GET | /meetings/rounding | `page`, `limit`, `status`, `search`, `club_id`, `date=today`, `date_from`, `date_to`, `sort`(meeting_time·created_at) | 사용 | meetings | f8dcc6e | F-050 |
| API-080a | GET | /meetings/event | 위와 같음 + `social_type`(CASUAL·DINNER·EVENT) | 사용 | meetings | 70faa2a | F-060 |
| API-081 | GET | /meetings, /meetings/stats | 예전 통합 목록·통계 | 미사용 | meetings | | - |
| API-082 | POST | /meetings/rounding, /meetings/event | 생성 | 사용 | meetings | 53915db, 70faa2a | F-051, F-061 |
| API-082a | POST | /meetings | 예전 생성 | 미사용 | meetings | | - |
| API-083 | GET·PUT·DELETE | /meetings/{id} | 상세·수정(상태 변경 포함)·삭제 | 사용 | meetings | | F-052 |
| API-084 | GET | /meetings/{id}/participants | 참가자 | 사용 | meetings | | F-052 |
| API-086 | GET·POST | /meetings/{id}/teams | 팀 목록·추가 | 사용 | meetings | | F-053 |
| API-086a | PUT·DELETE | /meetings/{id}/teams/{tid} | 팀 이름 수정·삭제 | 사용 | meetings | | F-053 |
| API-086b | POST | /meetings/{id}/teams/auto-formation | 자동 편성 | 사용 | meetings | | F-053 |
| API-087 | PUT | /meetings/{id}/teams/{tid}/members | 팀 멤버 지정 `{participant_ids}`(최대 8) | 사용 | meetings | f8dcc6e | F-053 |
| API-088 | GET | /meetings/{id}/scores | 점수 조회 | 사용 | meetings | | F-054 |
| API-088a | PUT | /meetings/{id}/scores/{participant_id} | 건별 점수 | 미사용 | meetings | | - |
| API-088b | GET·POST·PUT·DELETE | /meetings/{id}/participants/{pid}/hole-scores[/{sid}] | 홀별 점수 | 미사용 | meetings | | - |
| API-089 | PUT | /meetings/{id}/scores/bulk | 총타 일괄 `{items: [{participant_id, score}], reason?}` → `{succeeded, failed}` | 사용 | meetings | f8dcc6e | F-054 |
| API-090 | GET | /meetings/{id}/settlement | 정산 조회 | 사용 | meetings | | F-055, F-062 |
| API-090a | POST | /meetings/{id}/settlement/rounding | 라운딩 정산 저장 (대상은 참가자 id) | 사용 | meetings | f6a5fb1 | F-055 |
| API-090b | POST | /meetings/{id}/settlement/social | 소셜 정산 저장 | 사용 | meetings | | F-062 |
| API-090c | GET | /meetings/{id}/settlement/available-participants | 정산 대상 후보 | 미사용 | meetings | | - |
| API-091 | PATCH | /meetings/{id}/expenses/{eid}/participants/mark-paid | 납부 표시 | 사용 | meetings | | F-055 |
| API-091a | GET·POST·PUT·DELETE | /meetings/{id}/expenses[/{eid}] | 비용 항목 | 미사용 | meetings | | - |
| - | GET | /scores, /meeting_participants | 예전 조회 | 미사용 | meetings | | - |

### 2.7 콘텐츠

| API-ID | Method | URL | 기능 | 상태 | 권한 | BE | F-ID |
|--------|--------|-----|------|------|------|----|------|
| API-100 | GET | /notices | 시스템 공지 `page`, `limit`, `q`, `is_published`, `is_important` | 사용 | content | 490c033 | F-072 |
| API-101 | POST | /notices | 작성 (게시면 활성 회원 알림) | 사용 | content | 490c033 | F-072 |
| API-101a | GET·PUT·DELETE | /notices/{id} | 상세·수정(게시·내리기)·삭제(`reason`) | 사용 | content | 490c033 | F-072 |
| API-101b | POST | /notices/upload | 첨부 업로드 | 미사용 | content | | - |
| API-102 | GET·POST | /faq | 목록(`category_id`, `is_active`, 페이징)·작성 | 사용 | content | | F-073 |
| API-103 | GET·PUT·DELETE | /faq/{id} | 상세·수정·삭제 | 사용 | content | | F-073 |
| API-103a | PATCH | /faq/{id}/toggle-active | 공개 토글 | 사용 | content | | F-073 |
| API-103b | PUT | /faq-order | 순서 일괄 `{ids}` | 사용 | content | 490c033 | F-073 |
| API-103c | GET·POST | /faq-categories | 카테고리 목록·추가 `{title, order}` | 사용 | content | | F-073 |
| API-103d | PUT·DELETE | /faq-categories/{id} | 카테고리 수정(`title`·`order`·`is_active`)·삭제 | 사용 | content | | F-073 |
| API-104 | GET | /terms/versions | `type` 없으면 종류별 요약, 있으면 그 종류 버전 목록 (`{items}`) | 사용 | content | cbefa0f | F-110 |
| API-104a | GET | /terms/versions/{id} | 버전 상세(본문) | 사용 | content | cbefa0f | F-110 |
| API-105 | POST | /terms/versions | 새 초안 `{type, title, content, is_required}` | 사용 | content | cbefa0f | F-110 |
| API-106 | PUT·DELETE | /terms/versions/{id} | 초안 수정·삭제 (게시·지난 버전은 거부) | 사용 | content | cbefa0f | F-110 |
| API-107 | POST | /terms/versions/{id}/publish | 게시 — 같은 종류 기존 게시본은 지난 버전 | 사용 | content | cbefa0f | F-110 |
| API-108 | GET | /terms/versions/{id}/agreements | 버전별 동의 회원 (페이징·`q`·정렬) | 사용 | content | ea28e49 | F-111 |
| - | GET·PUT | /terms, /terms/{type} | 예전 화면용 | 미사용 | content | cbefa0f | - |

### 2.8 결제·빌링

| API-ID | Method | URL | 기능 | 상태 | 권한 | BE | F-ID |
|--------|--------|-----|------|------|------|----|------|
| API-120 | GET | /payments | `status`(다중), `user_id`, 기간, 페이징 | 사용 | payments | 684a224 | F-122 |
| API-121 | GET | /payments/{id} | 상세 + 취소 이력 | 사용 | payments | 684a224 | F-122 |
| API-122 | POST | /payments/{id}/cancel | 전액·부분 환불 `{amount, reason}` | 사용 | payments 쓰기(SUPER) | 684a224, 1667c8f | F-122 |
| API-123 | GET | /payments/export | CSV (`reason` 포함) | 사용 | payments | 684a224 | F-006 |
| API-124 | GET·POST | /plans | 요금제 목록·생성 | 사용 | payments (쓰기 SUPER) | 684a224 | F-120 |
| API-124a | PUT·DELETE | /plans/{id} | 요금제 수정·삭제 | 사용 | payments 쓰기(SUPER) | 684a224 | F-120 |
| API-125 | GET | /subscriptions | `status`(다중), `user_id`, `plan_id`, 페이징 | 사용 | payments | 684a224 | F-121 |
| API-126 | GET | /subscriptions/{id} | 상세 + 결제 수단 + 청구 이력 | 사용 | payments | 684a224 | F-121 |
| API-127 | POST | /subscriptions/{id}/cancel | 해지 `{reason}` | 사용 | payments 쓰기(SUPER) | 684a224 | F-121 |
| API-128 | GET | /billing/status | `{enabled, mode: test\|live\|unset, encryption_ready, max_attempt, retry_days}` | 사용 | payments | 684a224 | F-124 |
| API-129 | GET | /billing/failures | 청구 실패 목록 (`status` 다중) | 사용 | payments | 684a224 | F-123 |
| API-130 | POST | /billing/charges/{id}/retry | 수동 재청구 (비활성이면 409) | 사용 | payments 쓰기(SUPER) | 684a224 | F-123 |
| API-131 | POST | /billing/sandbox/issue | `{auth_key, customer_key}` → 빌링키 발급 (TEST 모드만) | 사용 | billingSandbox | 684a224 | F-125 |
| API-132 | POST | /billing/sandbox/charge | `{token, customer_key}` → 100원 청구 (TEST 모드만) | 사용 | billingSandbox | 684a224 | F-125 |
| API-134 | POST | /billing/sandbox/cancel | `{payment_key}` → 전액 취소 (TEST 모드만) | 사용 | billingSandbox | 684a224 | F-125 |
| API-133 | POST | /api/v1/payments/webhook (admin 밖) | 토스 웹훅 | (백엔드 전용) | 토스 | 684a224 | F-124 |

### 2.9 시스템

| API-ID | Method | URL | 기능 | 상태 | 권한 | BE | F-ID |
|--------|--------|-----|------|------|------|----|------|
| API-140 | GET | /admins | `page`, `limit`, `search`·`q`, `status_filter`, `role` | 사용 | SUPER | 964c9ef | F-080 |
| API-141 | POST | /admins | 생성 | 사용 | SUPER | 964c9ef | F-080 |
| API-141a | GET·PUT·DELETE | /admins/{id} | 상세·수정(역할·상태)·삭제(`reason`). 역할 검증·잠금 방지 | 사용 | SUPER | 964c9ef | F-080 |
| API-142 | PUT | /admins/{id}/password | 비밀번호 재설정 `{new_password}` | 사용 | SUPER | | F-080 |
| API-150 | GET | /audit-logs | `actor_id`, `action`(다중), `target_type`, `target_id`, `date_from`, `date_to`, `result`(SUCCESS·FAIL), `q`, 페이징 | 사용 | auditLogs | eff9236 | F-091 |
| API-151 | GET | /audit-logs/{id} | 상세 (before·after 등) | 사용 | auditLogs | eff9236 | F-091 |
| API-152 | GET | /audit-logs/export | CSV (`reason` 필수) | 사용 | auditLogs | eff9236 | F-091 |
| API-153 | GET | /audit-logs/monthly | 월간 집계 (`month` 필수, YYYY-MM) | 사용 | auditLogs | eff9236 | F-091 |
| API-154 | POST | /audit-logs/monthly/{month}/review | 점검 완료 기록 `{memo}` | 사용 | auditLogs | eff9236 | F-091 |

### 2.10 계획했으나 없는 엔드포인트

| 계획 ID | URL | 현황 |
|---------|-----|------|
| API-044 | GET /inquiries/{id}/next | 없음. 프론트가 `/inquiries` 목록으로 대신 찾음 |
| API-062 | GET /users/export | 없음 |
| API-071 | GET /clubs/export | 없음 |
| API-085 | PUT /meetings/{id}/participants/{pid}/status | 없음 |
| API-012·013 | PATCH /notifications/* | 없음 (PUT 만) |

---

## 3. 주요 엔드포인트 상세

### API-020. 오늘 처리할 일

`GET /dashboard/todo` → `{ "join_requests": 7, "unanswered_inquiries": 3, "today_rounds": 2, "pending_reports": null }`

null = 호출자 권한 밖. 화면의 카드 링크: 가입신청·문의·신고는 각 목록 기본 탭(대기·미답변·대기), 오늘 라운딩은 `/rounds?date=today`(백엔드 `date=today`).

### API-030 · API-031. 가입신청

`GET /join-requests?club_id=&q=&date_from=&date_to=&sort=-created_at&page=1&size=20`

```json
{ "items": [ {
    "membership_id": 301, "club": { "id": 5, "display_id": "...", "name": "강남 골프회" },
    "user": { "id": 12, "nickname": "golfking", "name": "김민수", "average_score": 92 },
    "created_at": "2026-10-27T21:04:00"
  } ], "total": 7, "page": 1, "size": 20 }
```

`q` 는 신청자 닉네임·실명 부분 일치. `POST /join-requests/bulk` 의 `ids` 는 **membership_id**, `action` 은 `approve`·`reject`. 처리 이력(`/join-requests/history`)은 감사 로그 기반이라 거절로 멤버십 행이 지워져도 남습니다.

### API-066. 회원 활동 타임라인

`GET /users/{id}/activities?types=LOGIN&types=CLUB_JOIN&from=2026-09-28&to=2026-10-28&cursor=...&size=30`

커서 페이징. 이 엔드포인트만 공통 envelope 의 예외입니다(`items` + 다음 커서).

### API-075. 리더 교체

`POST /clubs/{id}/leader` `{ "new_leader_id": 12, "reason": "선택" }` — 한 트랜잭션에서 기존 LEADER → MANAGER, 대상 → LEADER.

### API-089. 점수 일괄 저장

`PUT /meetings/{id}/scores/bulk` `{ "items": [ { "participant_id": 1, "score": 92 } ], "reason": "선택" }`(최대 100건) → 공통 bulk 응답(`succeeded`/`failed` = participant_id). 건별 감사 로그 `UPDATE SCORE`, 저장 후 해당 회원 핸디캡 갱신.

### API-122. 결제 환불

`POST /payments/{id}/cancel` `{ "amount": 5000, "reason": "고객 요청" }` — 잔액 초과 금액은 거부, 토스 취소 API 호출(인증 헤더는 #48 수정분 사용), 취소 이력 저장, 감사 로그.

### API-128 ~ API-134. 빌링 (BE#51, 684a224)

| 항목 | 내용 |
|------|------|
| 플래그 | `BILLING_ENABLED`. false 면 일일 청구가 아무것도 하지 않고, 수동 재청구(API-130)는 409 |
| 모드 | 토스 시크릿 키(`TOSS_PAYMENTS_SECRET_KEY`)가 `test_` 로 시작하면 `test`, 비어 있으면 `unset`, 그 외 `live` (`services/billing/toss.py` `mode()`). 샌드박스(API-131·132·134)는 `test` 가 아니면 403, DB 에 남기지 않음 |
| 빌링키 | 암호화 저장(`BILLING_KEY_ENC_KEY` 설정 여부가 `encryption_ready`) |
| 일일 청구 | `scripts/run_billing.py` → `engine.run_due`. 스크립트 주석상 매일 04:00 KST(Cloud Scheduler → Cloud Run Job). **운영 등록 여부는 코드로 알 수 없음 — 확인 필요** |
| 재시도 | 실패 시 구독 PAST_DUE, 1·3·7일 뒤 재시도(최대 4회 시도), 마지막까지 실패하면 GAVE_UP + 관리자 알림 |
| 웹훅 | `POST /api/v1/payments/webhook` (`routers/payment_webhook.py`) |

### API-150 · API-153. 감사 로그

목록은 공통 envelope. 기간 미지정 시 최근 7일, 최대 1년(`audit_logs.py` `DEFAULT_DAYS`·`MAX_DAYS`). 상세(API-151)에 before·after 가 들어가고 프론트가 `JsonDiff` 로 비교합니다. 월간 집계(API-153)는 관리자별 개인정보 열람·내보내기·변경·로그인 실패 건수와 1일 열람 100건 초과 표시(`flagged`)를 줍니다.

---

## 4. 감사 로그 기록 규칙 (BE#49)

| 대상 | 기록 방식 |
|------|-----------|
| admin 변경 요청 | 미들웨어가 기록 (`main.py`: CSRF·CORS 안쪽에서 동작 — 그 단계에서 막힌 요청은 남지 않음) |
| before/after | 처리 함수에서 `audit.record(...)` 호출 (예: 점수 일괄, 회원 수정) |
| 일괄 | 건별 기록, 실패 건도 `audit_as` 로 FAIL 기록 |
| 개인정보 조회 (VIEW_PII) | 회원 상세(`users.py`), 결제 상세(`payments.py`), 구독 상세(`billing.py`) |
| 내보내기 | 감사 로그·결제 내보내기 (`reason` 필수) |
| 실패 격리 | 기록 예외가 본 요청을 실패시키지 않음 |

세부 행위 목록·컬럼은 데이터베이스설계서(03.구현문서)를 봅니다. 이번 현행화에서 미들웨어 코드를 다시 읽지는 않았습니다.

---

## 5. 현행화 메모

- 예전 목록 API(회원·클럽·라운딩·소셜·공지·FAQ·관리자)는 공통 목록 계약(1.1)으로 정규화되지 않았습니다. 기존 문서의 "admin 목록은 이 형식으로 교체, 하위 호환 키를 남기지 않음"은 실제와 다릅니다. 프론트 어댑터가 흡수합니다.
- 기존 문서가 403 응답에 `code`(CSRF·FORBIDDEN·INACTIVE)를 추가한다고 했으나 백엔드에서 확인되지 않았습니다. 확인 필요.
- 기존 문서의 권한 방식 예시(`require_access(resource, "read"|"write")` 엔드포인트별 선언)는 실제로는 라우터 단위 `require_resource` + 메서드 판단으로 구현됐습니다.
- `/dashboard`, `/users/search`, `/terms/{type}` 등 "폐기" 예정이던 엔드포인트가 백엔드에 남아 있습니다(백오피스는 호출하지 않음).
- 문서의 API-ID 중 `a`·`b` 접미사가 붙은 것은 이번 현행화에서 기존 묶음 행을 나누며 새로 붙인 것입니다.

---

## 6. 변경 이력

git 이력에서 확인된 것만 적습니다. BO = teeup-v2-backoffice, BE = teeup-v2-backend.

| 날짜 | 커밋 / PR | 내용 |
|------|-----------|------|
| 2026-10-28 | BO 6657278 [S3] (#16) | API 스펙 최초 작성, 실제 enum 기준 정정 |
| 2026-10-28 | BE c905ecc (#46) | 권한 표·`/me` permissions·lookup·가입신청 통합·문의 페이징·대시보드 할 일·일괄 처리 |
| 2026-10-28 | BE 558e1cc (#46) | 문의 내부 메모 노출 수정, 답변 등록 시 상태 전환(`set_status`) |
| 2026-10-28 | BE eff9236 (#49), PR #54 · #53 | 감사 로그, 가입신청 처리 이력, 감사 로그 조회·CSV·월간 점검 |
| 2026-10-28 | BE 1eb99e2 (#50), PR #55 | 회원 활동 로그·타임라인 API |
| 2026-10-28 | BE 1667c8f (#48), PR #52 | 토스 조회·취소 인증 헤더 base64 수정 |
| 2026-10-29 | BE ab04a6e, PR #58 | 관리자 회원 등록·수정 API 재작성 |
| 2026-10-29 | BE f8dcc6e, PR #59 | 라운딩 목록 기간·정렬, 팀 멤버 지정, 총타 일괄 저장 |
| 2026-10-29 | BE 53915db PR #60, f6a5fb1 PR #61 | 관리자 id·회원 id 혼동 수정(모임 개설자·자동 참가자·정산 작성자·정산 대상·알림) |
| 2026-10-29 | BE 900d4b5 · f231e1f, PR #62 | 클럽 목록 집계·필터·정렬, 리더 교체, 역할·내보내기 제한, 상태·삭제 감사 |
| 2026-10-29 | BE 32086a4, PR #63 | 규정 카테고리 삭제 시 하위 규정 삭제 문제 수정, 클럽 공지 검색 |
| 2026-10-29 | BE 70faa2a (#25), PR #64 | 소셜 목록 필터·정렬, 상세·수정 필드, 등록 검증 |
| 2026-10-29 | BE 490c033 (#26), PR #65 | 시스템 공지 분리·검색·게시 알림, FAQ 순서 일괄 변경 |
| 2026-10-29 | BE 964c9ef · 850b58c (#27), PR #66 #67 | 관리자 역할 검증·잠금 방지, 권한별 검색, 관리자 알림 분리, 비밀번호 PBKDF2 |
| 2026-10-29 | BE b0453d5 (#29), PR #68 | 신고 목록·상세·처리, 차단 조회·해제 |
| 2026-10-29 | BE cbefa0f (#30), PR #69 | 약관 버전 관리 |
| 2026-10-29 | BE f971d3a (#32), PR #70 | KPI API |
| 2026-10-30 | BE 1b94bd1 (#33), PR #72 | 클럽 리더 강등 차단, 목록 기본값 삭제 제외 |
| 2026-10-30 | BE 95fcb1e | `/admin/debug/sessions` 제거 |
| 2026-10-30 | BE ea28e49, PR #74 | 클럽별 회원 메모, 회원별·버전별 약관 동의 API |
| 2026-10-30 | BO edea0a0 [S5] (BE#46) | 이 문서를 구현에 맞춤(약관 버전 파생 등) |
| 2026-10-30 | BO efd991b [S4] (#31) | 결제 화면 작업과 함께 이 문서 2.8·3장 빌링 갱신 |
| 2026-11-15 | BE 684a224 (#51), PR #77 | 정기결제 엔진, 결제·구독·요금제 관리 API, 샌드박스, 웹훅 (커밋 2026-10-30, 병합 2026-11-15) |
| 2026-11-21 | BE 8b71820 | 없는 열거형 멤버 참조 제거 (`/admin/dashboard` 500, 결제 상태 CANCELED 추가 등) |
| 2026-11-23 | BE 0a75afa, PR #79 | requirements 버전 고정 (API 변경 없음, 기준 커밋) |
| 2026-12-05 | (이번 현행화, 미커밋) | 2장을 실제 호출·라우터 기준으로 재작성, 1장 운영 배치·권한 방식·목록 계약 정정, 미구현 엔드포인트 2.10 분리 |
