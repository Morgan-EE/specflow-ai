# specflow-ai
gotox-specflow-ai-assignment

## ERD

- SpecFlow AI 과제용 ERD는 `docs/specflow-erd.dbml`에서 관리하며, dbdiagram.io에서 열 수 있습니다.
- SpecFlow AI는 AI 결과를 단순 텍스트로 저장하지 않고, 프로젝트 입력값, 추가 질문, 사용자 답변, AI 생성 작업, 프롬프트 로그, 생성 결과, 버전 관리로 분리해 설계했습니다.
- 주요 설계 포인트는 `ai_generation_jobs`, `prompt_logs`, `spec_versions`, `generated_entities`, `api_specs`입니다.
