# 헤르메스 - 테스트 게이트

Hermes Agent - Claude Code 연동, 테스트 문서 생성 자동화 & 테스트 문서 평가 자동화

이 프로젝트는 저장소 세 개로 나뉘어 있습니다. 이 README는 세 저장소에 같이 쓸 수 있도록 전체를 설명합니다.

| 구분 | 링크 |
|---|---|
| hermes-ced-taker Repo | https://github.com/wonderwall1995/hermes-ced-taker |
| hermes-controller Repo | https://github.com/wonderwall1995/hermes-controller |
| hermes-test-gate Repo | https://github.com/wonderwall1995/hermes-test-gate |
| 함께 쓰는 GitHub App | https://github.com/wonderwall1995/github-app |
| 이력서 | https://resume-hwk.ltwayne0.workers.dev/main |

<!-- 실행 방법, 기술 스택, 폴더 구조 같은 안내는 이 아래에 직접 채운다. 저장소마다 이 README를 넣을 때는 해당 저장소 줄에 "(이 저장소)"를 붙인다. -->

## 문제 프레임

QA 리드로 발탁된 직후 세운 첫 목표는 **팀원의 성과를 상향 평준화하는 것**이었습니다.
배포된 Test Checklist 생성 프로세스가 Legacy가 된 상황이었고, 로컬 LLM 사용에 따른 실효성이 떨어졌기에, **사람이 진행한 테스트를 고성능 LLM이 평가할 수 있도록 해보는 것**이 목표가 되어 진행했던 프로젝트였습니다.
큰 원동력은 Hermes가 실제 '오케스트레이터 및 웹훅' 역할이 가능하다는 점.
Hermes 내부의 Claude Code 활용이 API 종량제 호출 외 사용이 가능하다는 점이 있었습니다.

## 설계

### ced-taker

후에 소개될 **프로젝트④**에서 User 개인이 작성한 **Context Enrichment Docs(이하 CED)**를
Hermes - Obsidian Vault 측에 구축하고, 이것을 분석 전 **'참조 문서'**로 제공합니다.
재직 중 Legacy가 된 Test Checklist 생성 자동화는 '테스트의 경중을 모른다.', '맥락을 모른다.'
두 개의 큰 이슈가 있었고, **큰 프로젝트에서 자동 생성된 문서는 신뢰가 불가능한 단순 참조 문서였습니다.**
ced taker로 하여금 **이런 이슈를 해결**합니다.
Test에 필요한 맥락 문서를 LLM에게 줄 수 있는 캐시 저장, 전송 역할로 설계되었습니다.

(프로젝트④: DBViewer-tagger, https://github.com/wonderwall1995/dbviewer-tagger)

### controller

Hermes 내부의 **프로젝트들이 서로를 몰라야 한다는 의도로 만들어진 중간 허브(hub)**입니다.
에이전트 내부의 프로젝트들을 잇고, **프로젝트가 서로 독립성을 갖게끔 만드는 의도**입니다.
향후 API 테스트 코드를 자동으로 생성하게끔 맡겨 본다든가 하는 구상이 있습니다.
ced-taker와 test-gate가 다른 프로젝트에서 인용될 수 있게 미리 만들어둔 중간 다리 프로젝트입니다.

### test-gate

github-app이 가져온 Diff를 분석합니다. Claude Code를 호출하는 기능이 있습니다.
GitHub의 Pull Request 측 코멘트를 기억하고, 작성하고, 수정하는 역할을 겸하고 있습니다.
테스트에 대한 보고서 / 테스트 커버리지 충족 여부에 대한 조언, 그와 같은 내용을 HTML로도 제공하고 있습니다.

## 아쉬운 점

이전 재직 중이던 회사에서 기획하고 구현을 앞두고 있었으나, 퇴사를 결정하면서 생긴 문제는
실제로 본 프로젝트가 얼마나 효용 가치를 지녔는지 정성적인 성과, 정량적인 평가가 없다는 점입니다.
**다수의 User 대상으로 라이브 서비스 중인 제품 대상으로 적용해본 적이 없다는 점**이 가장 아쉽습니다.

## 회고 (KPT)

### Keep
- Hermes를 오케스트레이터, 파이프라인으로 사용하는 점에서 넓은 활용성을 기대하게 되었습니다.
- 복잡도 높을 제품 대상으로 바로 시험을 해볼 수 있을 프로젝트를 완결한 점이 흡족스럽습니다.

### Problem
1. 퇴사 이슈 외적으로, 반증과 ROI 같은 성과 계측이 있었다면 좋았겠다는 생각을 하게 됩니다.
2. 일반적인 Test Checklist 자동화 생성과 크게 거리를 둘 수 있는 프로젝트인지는 스스로 의문입니다.

### Try
- 테스트 코드 생성의 공장화 같은 추가적인 프로젝트를 만들 수도 있겠단 기대가 듭니다.
- 개인의 니즈 기반 서비스 구현을 Hermes 환경 하에 진행해보는 시도를 꾸준히 해보고자 합니다.

---

# hermes-controller

Hermes에 들어온 PR 코멘트를 받아 **알맞은 분석 프로젝트에 나눠 주는 오케스트레이터**이다. 분석 전에 컬럼 용어집(CED)을 맥락으로 붙인다.

## 왜 만드는가

PR의 diff에는 `balance`, `status` 같은 이름이 나온다. 이름만으로는 이 프로젝트에서의 뜻을 알 수 없다. 그래서 DB 컬럼의 뜻을 사람이 적은 문서(CED)를 ced-taker가 관리하고, 분석 프로젝트(testgate 등)는 그 문서를 용어집으로만 읽는다.

분석 프로젝트와 ced-taker가 서로를 모르게 하려면, 순서를 정하는 쪽이 따로 있어야 한다. 그 일이 이 프로젝트이다. 분석 프로젝트가 늘어도 Hermes 설정은 바꾸지 않고 이 프로젝트의 설정에 한 줄만 더한다.

## 구조

```
GitHub → github-app → Hermes 웹훅
                        │  scripts/ 의 시작 파일 하나 (hermes-controller stub 으로 만든다)
                        v
              hermes-controller intake   허용 계정 확인, 접두어(/qa 등)로 프로젝트 고르기, 요청 파일 저장
                        │  (백그라운드)
                        v
              hermes-controller run
                        │  1) PR 전체 diff를 github-app에서 받아 ced-taker에 묻는다 → 맥락 파일
                        │  2) 프로젝트 명령 실행: --request <요청 파일> --context <맥락 파일>
                        │  3) 프로젝트가 낸 결과로 Hermes 세션 이름을 바꾼다
                        v
              분석 프로젝트 (testgate: 분석하고 PR에 코멘트)
```

이어지는 모양은 [contracts/](contracts/README.md)에 있다. 새 프로젝트를 붙이는 법도 거기에 있다.

## 원칙

- **요청을 받았으면 프로젝트는 반드시 실행한다.** 맥락을 못 만들어도, PR 정보를 못 가져와도 실행한다(`finally`에서 실행). 맥락 파일에 사유 코드가 남는다.
- **받을 수 없으면 처음부터 받지 않는다.** 설정이 없거나 프로젝트 명령을 실행할 수 없으면 요청을 저장하지 않는다(fail closed).
- **코멘트 문법은 프로젝트가 읽는다.** controller는 접두어만 본다.
- **서로의 코드를 가져오지 않는다.** 명령, 파일, API의 약속으로만 부른다. 시험은 가짜 상대로 통과한다.
- **내용은 기록에 남기지 않는다.** 로그에는 배달ID, 단계, 사유 코드만 남는다. 서명 키는 환경 변수 이름만 설정에 적는다.

## 실행

```
pnpm test                                   # 시험
bin/hermes-controller stub                  # Hermes scripts/ 에 둘 시작 파일 내용
bin/hermes-controller contracts-check <저장소>...   # 약속 사본이 원본과 같은지
```

설정은 Git에서 제외된 `local/config.json`이다. 항목은 [config.py](src/hermes_controller/config.py) 맨 위에 있다.

## 지금 상태

- 가짜 상대와 임시 홈으로 intake, run, 맥락, 프로젝트 실행, 세션 이름까지 시험했다.
- 실제 Hermes에는 아직 연결하지 않았다. 시작 파일 등록과 라우트 변경은 사용자 확인 뒤에 한다.

## 공개 저장소 원칙

개인 정보, 접속 정보, 개인 경로, 서명 키를 넣지 않는다. 시험 자료는 모두 가짜이다.
