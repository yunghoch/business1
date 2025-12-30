# 핵심 테이블/컬렉션 초안

## 계정 및 소속
### `academies`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 학원 ID |
| name | VARCHAR(255) | 학원명 |
| slug | VARCHAR(64) UNIQUE | 식별 슬러그 |
| region | VARCHAR(128) | 지역/캠퍼스 |
| contact_phone | VARCHAR(32) | 대표 연락처 |
| created_at | TIMESTAMPTZ | 생성 시각 |

### `students`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 학생 ID |
| academy_id (FK) | BIGINT | 소속 학원 |
| name | VARCHAR(128) | 학생명 |
| grade | VARCHAR(32) | 학년/레벨 |
| contact_phone | VARCHAR(32) | 연락처 |
| status | ENUM(active, paused, graduated, dropped) | 상태 |
| enrolled_at | DATE | 등록 일자 |
| created_at | TIMESTAMPTZ | 생성 시각 |

### `parents`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 학부모 ID |
| name | VARCHAR(128) | 이름 |
| contact_phone | VARCHAR(32) | 연락처 |
| email | VARCHAR(128) | 이메일 |
| preferred_channel | ENUM(kakao, sms, email) | 알림 채널 |
| created_at | TIMESTAMPTZ | 생성 시각 |

### `parent_student_links`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 링크 ID |
| parent_id (FK) | BIGINT | 학부모 |
| student_id (FK) | BIGINT | 학생 |
| relationship | VARCHAR(32) | 관계(부/모/보호자) |
| is_primary | BOOLEAN | 주 보호자 여부 |
| created_at | TIMESTAMPTZ | 생성 시각 |

### `instructors`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 강사 ID |
| academy_id (FK) | BIGINT | 소속 학원 |
| name | VARCHAR(128) | 이름 |
| role | ENUM(lead, assistant, tutor) | 역할 |
| expertise | TEXT | 담당/전문 과목 |
| contact_email | VARCHAR(128) | 이메일 |
| status | ENUM(active, inactive) | 상태 |
| hired_at | DATE | 입사일 |
| created_at | TIMESTAMPTZ | 생성 시각 |

## 과목 및 커리큘럼
### `subjects`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 과목 ID |
| academy_id (FK) | BIGINT | 소속 학원 |
| name | VARCHAR(128) | 과목명 |
| slug | VARCHAR(64) | 슬러그 |
| default_curriculum_version_id (FK) | BIGINT | 기본 커리큘럼 버전 |
| target_grade | VARCHAR(32) | 대상 학년/레벨 |
| status | ENUM(active, paused, archived) | 상태 |
| created_at | TIMESTAMPTZ | 생성 시각 |

### `curriculum_versions`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 버전 ID |
| subject_id (FK) | BIGINT | 과목 참조 |
| version | VARCHAR(16) | 시맨틱 버전(1.0.0) |
| title | VARCHAR(255) | 버전명 |
| status | ENUM(draft, active, deprecated) | 상태 |
| effective_from | DATE | 적용 시작 |
| notes | TEXT | 변경 요약 |
| created_at | TIMESTAMPTZ | 생성 시각 |
| created_by (FK) | BIGINT | 작성자(강사/관리자) |

### `curriculum_topics`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 토픽 ID |
| curriculum_version_id (FK) | BIGINT | 버전 참조 |
| seq | INT | 순서 |
| topic_title | VARCHAR(255) | 토픽명 |
| summary | TEXT | 개요 |
| keywords | TEXT[] / JSONB | 키워드 |
| expected_outcomes | JSONB | 학습 목표 |
| reference_asset_path | TEXT | 대표 자료 경로(RAG) |

## 스케줄 및 출석
### `weekly_schedules`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 주차 스케줄 ID |
| subject_id (FK) | BIGINT | 과목 |
| curriculum_version_id (FK) | BIGINT | 커리큘럼 버전 |
| week_no | INT | 주차 번호 |
| start_date | DATE | 시작일 |
| end_date | DATE | 종료일 |
| focus_topic_id (FK) | BIGINT | 핵심 토픽 |
| plan_notes | TEXT | 계획 노트 |

### `daily_sessions`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 세션 ID |
| weekly_schedule_id (FK) | BIGINT | 주차 스케줄 |
| session_date | DATE | 수업 일자 |
| session_no | INT | 일자 내 순번 |
| instructor_id (FK) | BIGINT | 담당 강사 |
| topic_id (FK) | BIGINT | 다루는 토픽 |
| planned_hours | NUMERIC(4,2) | 계획 시간 |
| actual_hours | NUMERIC(4,2) | 실제 시간 |
| location | VARCHAR(128) | 강의실/온라인 링크 |

### `attendance_logs`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 출석 ID |
| session_id (FK) | BIGINT | 세션 |
| student_id (FK) | BIGINT | 학생 |
| status | ENUM(present, late, absent, early_leave) | 출결 상태 |
| check_in_at | TIMESTAMPTZ | 입실 |
| check_out_at | TIMESTAMPTZ | 퇴실 |
| notes | TEXT | 메모 |
| recorded_by (FK) | BIGINT | 기록자(강사/스태프) |

## 문제은행 및 질문/풀이
### `question_bank_items`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 문항 ID |
| subject_id (FK) | BIGINT | 과목 |
| topic_id (FK) | BIGINT | 토픽 |
| difficulty | ENUM(easy, medium, hard) | 난이도 |
| format | ENUM(mcq, short, essay, coding) | 문제 형식 |
| source_type | ENUM(file, url, generated) | 출처 |
| storage_path | TEXT | 파일/오브젝트 경로 |
| tags | TEXT[] / JSONB | 태그 |
| created_by (FK) | BIGINT | 작성자 |
| created_at | TIMESTAMPTZ | 생성 시각 |

### `question_logs`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 질문 로그 ID |
| session_id (FK) | BIGINT | 세션 |
| student_id (FK) | BIGINT | 질문 학생 |
| instructor_id (FK) | BIGINT | 응답 강사 |
| topic_id (FK) | BIGINT | 관련 토픽 |
| question_text | TEXT | 질문 내용 |
| answer_text | TEXT | 답변/참조 |
| reference_asset_path | TEXT | 참조 자료 경로(RAG) |
| asked_at | TIMESTAMPTZ | 질문 시각 |

### `problem_results`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 결과 ID |
| session_id (FK) | BIGINT | 세션 |
| student_id (FK) | BIGINT | 학생 |
| question_bank_item_id (FK) | BIGINT | 문제은행 문항 |
| attempt_no | INT | 시도 번호 |
| is_correct | BOOLEAN | 정답 여부 |
| score | NUMERIC(5,2) | 점수 |
| time_spent_sec | INT | 풀이 시간 |
| rubric_notes | TEXT | 루브릭 근거 |
| submitted_at | TIMESTAMPTZ | 제출 시각 |

## 평가 리포트
### `evaluation_reports`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 리포트 ID |
| student_id (FK) | BIGINT | 학생 |
| subject_id (FK) | BIGINT | 과목 |
| curriculum_version_id (FK) | BIGINT | 커리큘럼 버전 |
| period_start | DATE | 평가 기간 시작 |
| period_end | DATE | 평가 기간 종료 |
| status | ENUM(draft, shared, archived) | 상태 |
| summary | TEXT | 요약 |
| strengths | TEXT | 강점 |
| improvements | TEXT | 개선점 |
| next_actions | TEXT | 권장 액션 |
| created_by (FK) | BIGINT | 작성자(강사) |
| created_at | TIMESTAMPTZ | 생성 시각 |

### `evaluation_report_items`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 항목 ID |
| evaluation_report_id (FK) | BIGINT | 리포트 |
| topic_id (FK) | BIGINT | 토픽 |
| metric | VARCHAR(64) | 지표명(이해도/태도 등) |
| score | NUMERIC(5,2) | 지표 점수 |
| comments | TEXT | 세부 코멘트 |
| evidence_asset_path | TEXT | 근거 자료 경로 |
