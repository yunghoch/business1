# 도메인 ERD 및 개요

## 주체와 리소스
- **주체**: 학생(Student), 학부모(Parent), 학원(Academy), 강사(Instructor)
- **핵심 리소스**: 과목(Subject), 커리큘럼(Curriculum/Topic), 스케줄(Schedule), 출석(Attendance), 문제은행(Question Bank), 문제풀이 결과(Problem Result), 평가 리포트(Evaluation Report)

## ERD (개념 모델)
```mermaid
erDiagram
    ACADEMY ||--o{ INSTRUCTOR : employs
    ACADEMY ||--o{ SUBJECT : offers
    SUBJECT ||--o{ CURRICULUM_VERSION : "versioned by"
    CURRICULUM_VERSION ||--o{ CURRICULUM_TOPIC : contains

    ACADEMY ||--o{ STUDENT : enrolls
    PARENT ||--o{ PARENT_STUDENT : links
    STUDENT ||--o{ PARENT_STUDENT : links

    SUBJECT ||--o{ WEEKLY_SCHEDULE : "planned by"
    WEEKLY_SCHEDULE ||--o{ DAILY_SESSION : expands
    DAILY_SESSION ||--o{ ATTENDANCE_LOG : records
    STUDENT ||--o{ ATTENDANCE_LOG : "has"
    INSTRUCTOR ||--o{ DAILY_SESSION : teaches

    SUBJECT ||--o{ QUESTION_BANK_ITEM : "provides"
    CURRICULUM_TOPIC ||--o{ QUESTION_BANK_ITEM : tagged
    DAILY_SESSION ||--o{ QUESTION_LOG : captures
    STUDENT ||--o{ QUESTION_LOG : raises
    INSTRUCTOR ||--o{ QUESTION_LOG : answers

    DAILY_SESSION ||--o{ PROBLEM_RESULT : evaluates
    STUDENT ||--o{ PROBLEM_RESULT : attempts
    QUESTION_BANK_ITEM ||--o{ PROBLEM_RESULT : references

    STUDENT ||--o{ EVALUATION_REPORT : receives
    SUBJECT ||--o{ EVALUATION_REPORT : context
    CURRICULUM_VERSION ||--o{ EVALUATION_REPORT : versioned
```

## 엔터티 설명
- **Academy**: 학원 조직 단위. 제공 과목, 강사, 학생을 소속시킴.
- **Instructor**: 강사 계정. 담당 과목/세션, 평가 작성 권한 보유.
- **Student**: 학생 계정. 학부모 연계, 과목 수강, 세션 출석 및 평가 대상.
- **Parent**: 학부모 계정. 여러 학생과 관계 설정.
- **Subject**: 학원이 개설한 과목. 기본 커리큘럼 버전, 난이도, 대상 학년 등을 포함.
- **Curriculum Version/Topic**: 과목별 버전 관리된 커리큘럼과 세부 토픽. RAG 및 평가에서 버전/토픽 단위로 추적.
- **Weekly Schedule / Daily Session**: 주차-일자 단위 수업 계획. 강사 배정, 토픽 매핑, 예상/실제 시간 기록.
- **Attendance Log**: 세션별 출석 상태(출석/지각/결석/조퇴)와 시간 기록.
- **Question Bank Item**: 문제은행 문항. 과목/토픽/난이도 태그와 출처(파일/URL/생성형) 포함.
- **Question Log**: 수업 중 질의응답 로그. 학생 질문, 강사 답변, 관련 토픽/자료 링크.
- **Problem Result**: 학생 문제 풀이 결과. 정오답/점수/풀이시간/루브릭 근거와 연계.
- **Evaluation Report**: 기간/버전 기준 학습 리포트. 핵심 지표, 강사 코멘트, 권장 다음 액션 포함.

## 관계 요약
- 학생은 학부모와 N:M(PARENT_STUDENT)로 연결되고, 학원 소속이며 과목 수강을 통해 주차/세션에 참여한다.
- 과목은 버전 기반 커리큘럼을 갖고, 주차/일자 스케줄은 특정 버전/토픽을 가리킨다.
- 세션 출석(Attendance), 질문 로그, 문제풀이 결과는 모두 세션과 학생을 축으로 연결된다.
- 평가 리포트는 과목·커리큘럼 버전·기간을 기준으로 학생 단위로 생성된다.

## RAG 커리큘럼 연계 개요
- 커리큘럼 버전/토픽별로 원본 자료(예: PDF, 노트, 슬라이드)를 파일/오브젝트 스토어에 저장하고, 메타테이블에서 버전·토픽·출처를 관리한다.
- 평가 리포트와 문제풀이 결과는 RAG 조회 시 해당 버전·토픽의 자료 경로를 통해 근거 문서를 참조하도록 설계한다.
