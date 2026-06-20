# specflow-ai
gotox-specflow-ai-assignment

## ERD

- SpecFlow AI 과제용 ERD는 `docs/specflow-erd.dbml`에서 관리하며, dbdiagram.io에서 열 수 있습니다.
- SpecFlow AI는 AI 결과를 단순 텍스트로 저장하지 않고, 프로젝트 입력값, 추가 질문, 사용자 답변, AI 생성 작업, 프롬프트 로그, 생성 결과, 버전 관리로 분리해 설계했습니다.
- 주요 설계 포인트는 `ai_generation_jobs`, `prompt_logs`, `spec_versions`, `generated_features`, `generated_screens`, `generated_domain_entities`, `api_specs`입니다.
- AI 원본 응답은 `generation_results`에 보관하고, 실제 서비스에서 조회·수정·비교할 결과는 기능/화면/도메인 엔티티/API 명세로 분리 저장합니다.
