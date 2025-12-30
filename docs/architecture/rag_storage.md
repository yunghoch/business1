# RAG 커리큘럼 스토리지 설계

## 파일/오브젝트 스토어 경로 규칙
- **버킷/루트**: `curriculum-content/`
- **경로 패턴**  
  - 원본 자료: `curriculum-content/{academy_slug}/{subject_slug}/v{version}/topic-{seq}_{topic-slug}/{locale}/raw/{filename}`  
  - 전처리본(텍스트/청크): `curriculum-content/{academy_slug}/{subject_slug}/v{version}/topic-{seq}_{topic-slug}/{locale}/derived/{variant}/{filename}`  
  - 평가/문항 근거 스냅샷: `.../evidence/{date}/report-{report_id}.json`
- **규칙**  
  - `academy_slug`와 `subject_slug`는 소문자-kebab-case.  
  - `version`은 세 자리 시맨틱 문자열 예: `1.0.0`.  
  - `topic-slug`는 커리큘럼 토픽명 슬러그화.  
  - `variant` 예: `text-clean`, `chunk-512`, `qa-pairs`, `embedding`.
  - 모든 오브젝트는 `ETag`, `Content-MD5`를 메타데이터로 저장하여 무결성 추적.

## 메타 테이블 정의 (SQL 예시)

### `curriculum_assets`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 자원 식별자 |
| subject_id (FK) | BIGINT | 과목 참조 |
| curriculum_version_id (FK) | BIGINT | 커리큘럼 버전 참조 |
| topic_id (FK) | BIGINT | 토픽 참조 |
| locale | VARCHAR(10) | 언어/지역 (ko-KR, en-US) |
| asset_type | ENUM(raw, text, chunk, qa_pairs, embedding, evidence) | 자원 종류 |
| storage_path | TEXT | 오브젝트 스토어 경로 |
| source_uri | TEXT | 원본 URL 또는 업로드 출처 |
| checksum | VARCHAR(64) | MD5/SHA256 등 무결성 값 |
| embedding_index | VARCHAR(64) | 벡터 인덱스 이름(embedding일 때) |
| chunking_params | JSONB | 토큰 길이, 중첩 등 전처리 파라미터 |
| created_at | TIMESTAMPTZ | 생성 시각 |
| created_by (FK) | BIGINT | 업로더/작성자 |

### `curriculum_versions`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 버전 식별자 |
| subject_id (FK) | BIGINT | 과목 참조 |
| version | VARCHAR(16) | 시맨틱 버전 (예: 1.1.0) |
| title | VARCHAR(255) | 버전명 |
| status | ENUM(draft, active, deprecated) | 배포 상태 |
| effective_from | DATE | 적용 시작일 |
| notes | TEXT | 변경 요약 |
| created_at | TIMESTAMPTZ | 생성 시각 |
| created_by (FK) | BIGINT | 작성자 |

### `curriculum_topics`
| 필드 | 타입 | 설명 |
| --- | --- | --- |
| id (PK) | BIGINT | 토픽 식별자 |
| curriculum_version_id (FK) | BIGINT | 커리큘럼 버전 참조 |
| seq | INT | 진행 순서 |
| topic_title | VARCHAR(255) | 토픽명 |
| summary | TEXT | 개요 |
| keywords | TEXT[] / JSONB | 주요 키워드 |
| expected_outcomes | JSONB | 학습 목표 |
| recommended_assets | JSONB | 대표 자료(storage_path, asset_type) |

## 운영 플로우
1) 커리큘럼 버전 등록 → 토픽 등록 → 원본 자료 업로드(`asset_type=raw`).  
2) 전처리 파이프라인이 derived/embedding 자산 생성 후 `curriculum_assets`에 추가.  
3) RAG 요청 시 `subject_id + version + topic_id + locale`로 자산 조회 후, 최신 `embedding` 레코드의 `embedding_index`를 사용.  
4) 평가 리포트/문제풀이 기록 시 evidence 자산을 동일 경로 규칙에 맞춰 저장하여 근거 추적 일관성 유지.
