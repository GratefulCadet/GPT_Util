# Codex Workflows

## GitHub 저장소에 정리 구조 만들기

1. 저장소 URL 또는 `owner/name`을 확인한다.
2. 저장소가 비어 있는지, 기본 브랜치가 무엇인지 확인한다.
3. 공개 가능한 파일 구조를 만든다.
4. 민감 자료 차단용 `.gitignore`를 먼저 둔다.
5. README, logs, patterns, templates, projects를 만든다.
6. 변경 내용을 커밋하고 push한다.

## ChatGPT export 읽기

1. 다운로드 폴더에서 OpenAI export zip을 찾는다.
2. 내부 `Conversations...zip`만 임시 폴더에 꺼낸다.
3. `conversations-*.json`에서 날짜, 제목, 짧은 분류 단서만 읽는다.
4. 원문 전체를 GitHub 파일에 복사하지 않는다.
5. 월별 로그와 프로젝트별 next action으로 변환한다.

## Obsidian과 GitHub 역할 분리

- Obsidian:
  - 개인 맥락
  - 원문에 가까운 메모
  - 감정/전략/장기 사고
  - 프로젝트별 세부 진행
- GitHub:
  - 공개 가능한 운영 규칙
  - 템플릿
  - 프롬프트 패턴
  - Codex 워크플로우
  - 요약된 날짜별 활용 로그

## 검증 체크리스트

- 원문 긴 본문이 들어가지 않았는가?
- zip/json/csv/html export 파일이 ignore되는가?
- README만 봐도 저장소 목적이 이해되는가?
- 날짜별 로그가 다음 행동으로 이어지는가?
- course, research, implementation, content-production이 분리되어 있는가?

