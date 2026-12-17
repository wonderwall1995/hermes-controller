# 인수인계

## 2026-12-17 Codex — REQ-0001 README 불필요한 서술 삭제

- 작업·세션: [REQ-0001](tasks/REQ-0001/README.md), [Codex 세션](tasks/REQ-0001/sessions/2026-12-17_053704_UTC_codex_0d91a4fd.md).
- 목표·기준: README 지정 섹션과 본문 삭제 후 커밋·푸시. main `c6924ff038508504232117349d7c2d5b0b437c8f`, 시작 시 clean. 아래 과거 미커밋 설명은 이전 시점 기록이다.
- 완료 변경: README.md의 문제 프레임, 설계, 아쉬운 점, 회고 (KPT) 삭제와 작업 기록. 제품 코드 변경 없음.
- 검증: git diff --check exit 0, README diff 직접 검토, 전체 프로젝트 README 42개 대상 헤더 잔존 0. security: known_gaps_only; failures=없음; known_gaps=shell-sast.
- 미검증: 문서 삭제 작업이므로 verify·빌드·앱 실행·브라우저 렌더링은 재실행하지 않음. 과거 verification은 이번 변경 검증이 아님.
- 실패·제약: 기존 보안 발견·분석 미지원은 별도이며 통과로 보지 않는다. 무관한 코드·이력 변경 없음.
- 현재 상태·다음 시작점: README 커밋 `f40674b6aa3f93da923abb04f576004b48a43fe3` 완료. 기록 커밋 후 함께 origin/main 푸시 진행. 해시·원격 확인은 본 세션 후속 기록과 하네스 REQ-0015에서 확인한다.


- 갱신 시각·작성 도구: 2026-12-11, Claude Code (하네스 REQ-0011)
- 목표: 하네스 `security`의 Bandit 중간 심각도 발견을 예외·억제 없이 코드로 해소
- 작업 폴더·브랜치·기준 커밋: 저장소 루트, `main`, `0f595f0`
- 진행 상태: 완료(미커밋)
- 결정 사항: Bandit 규칙 제외·`# nosec`을 쓰지 않는다. 상세는 하네스 `docs/ai/tasks/REQ-0011/`
- 완료한 변경: `src/hermes_controller/githubapp.py`(http·https 전용 opener, http(s)가 아닌 주소는 `github_bad_url`로 거부, 3xx는 응답 오류; B310), `tests/test_githubapp.py`(주소 검사 테스트)
- 미커밋 파일·사용자 기존 변경: 위 변경 파일만 미커밋. 기존 사용자 변경 없음
- 검증 명령·결과: WSL Ubuntu 깨끗한 clone에 diff 적용 후 unittest 78 OK. 하네스 `security`: python-sast passed, 남은 실패는 `shell-sast` not_run(셸 분석 어댑터 없음). Windows에서는 POSIX 전용 모듈(fcntl 등) 때문에 변경 전후 같은 오류가 나 판정에 쓰지 않음
- 미검증 항목·제약: 실제 Hermes 실행 환경에서의 동작은 미확인(테스트만). 실제 에이전트 세션의 규칙·훅 로딩 확인 필요
- 시도했지만 안 된 것: Windows checkout을 WSL에서 직접 테스트하면 CRLF로 셸 스크립트가 깨짐 → 임시 clone으로 검증
- 남은 작업: 커밋 여부 결정, 프로젝트 맥락(`docs/ai/context.md`) 작성
- 다음 시작점: `git status --short`, 현재 브랜치·커밋 및 diff 확인
