---
title: "Current AI Tech View"
last_reviewed: 2026-12-01
review_cycle: monthly
---

# Current AI Tech View

이 문서는 2026-12-01 기준 AI 기술동향 판단을 한 장으로 유지하는 곳입니다. 자세한 근거는 `sources/`와 `timeline/`에 남기고, 여기에는 지금의 결론만 간결하게 둡니다.

## Snapshot

- 가장 중요하게 볼 흐름: AI는 단일 챗봇 성능 경쟁에서 도구 사용, 장기 작업, 에이전트 실행, 비용 효율, 안전 장치 경쟁으로 이동하고 있습니다.
- 최근 판단이 바뀐 부분: 모델 자체의 지능보다 "어떤 harness와 workflow로 쓰는가"가 실제 성능 차이를 크게 만듭니다.
- 다음 월간 리뷰 때 다시 확인할 부분: GPT-5.6 계열의 일반 공개 여부, Claude Sonnet 5의 실사용 평가, Google Antigravity/Gemini 3.5의 개발자 생태계 확산, 임상 AI의 전향적 검증 사례.
- (2026-08-24 갱신) "harness와 workflow가 성능 차이를 만든다"는 위 판단에는 에이전트 실행 루프와 별개의 축이 하나 더 있습니다. 단일 LLM 호출에서도 무엇을 컨텍스트에 넣는가(전처리)와 출력을 얼마나 견고하게 파싱·검증하는가(후처리)가 실제 품질을 가릅니다. 근거: 2026-07-09에 신설한 `topics/llm-pipeline/llm-pipeline.md` 의 Current View.
- (2026-12-01 갱신) 위 "harness와 workflow가 성능 차이를 만든다"는 판단에 단서가 하나 필요합니다. **그 harness 자체가 매주 양방향으로 움직이므로, 특정 버전의 기본값에 판단을 묶어두면 안 됩니다.** 2026-11에 하네스가 "자동화 확대"와 "통제 강화"를 **같은 릴리스 안에서** 동시에 조정하는 패턴이 반복 관찰됐습니다 — Claude Code v2.1.330은 `rm` 이 루트·홈·최상위 폴더를 대상으로 할 때 승인을 요구하도록 바꾸면서(통제) 같은 릴리스에서 반복 예약 작업과 `/loop` 의 최대 실행 기간을 7일에서 30일로 늘렸습니다(자동화). 근거: `sources/2026-11/2026-11-23.md`(원문 확인). 같은 패턴이 `sources/2026-11/2026-11-17.md`(v2.1.326), `2026-11-20.md`(v2.1.328/329), `2026-11-26.md`(v2.1.332)에서도 관찰됐고, v2.1.325는 **이전 릴리스의 샌드박스 Bash 자동 허용을 되돌렸습니다**(`sources/2026-11/2026-11-16.md`). 2026-11 하네스 자료 14건은 전부 원문 확인입니다. 자세한 근거는 `timeline/2026-11.md` Signals.

## Tech Radar

### Adopt

지금 바로 활용하거나 학습 우선순위를 높일 만한 기술입니다.

- 제한된 범위의 코딩 에이전트: 테스트, diff review, 사람 승인 절차가 있는 저장소 작업.
- 소스 노트 기반 스터디 운영: `sources/`에 근거를 남기고 `CURRENT.md`에는 현재 판단만 유지.
- Terminal-Bench, SWE-bench, METR Time Horizon 같은 workflow 중심 평가 렌즈.
- (2026-08-24 추가) LLM 전처리·후처리 경계를 명시적으로 설계하기: 컨텍스트 조립·예산 관리·입력 가드레일과, 파싱·구조화 출력 검증·출력 가드레일을 프레임워크 기능이 아니라 아키텍처의 뼈대로 다루는 방식. 근거: `topics/llm-pipeline/llm-pipeline.md` (2026-07-09 신설) — 환각, 형식 깨짐, prompt injection, 비용 폭증 같은 실패 대부분이 이 두 경계에서 발생한다는 누적 판단.

### Trial

작게 실험해보고 적용 가능성을 확인할 기술입니다.

- subagent orchestration: 큰 작업을 조사, 구현, 검증 역할로 나누는 방식.
- 원격 sandbox 또는 격리된 terminal 기반 에이전트 실행.
- 임상/헬스케어의 비진단성 행정 업무 보조: 문서 요약, 질의 초안, 코딩/분류 보조.
- 긴 context와 추론 effort를 조절하는 모델 선택 전략.

### Assess

흐름은 중요하지만 아직 더 관찰해야 하는 기술입니다.

- open-weight 모델의 폐쇄형 frontier 모델 추격과 그에 따른 배포 리스크.
- 장기 자율 에이전트: 성능은 빠르게 늘지만 실패 비용과 감시 방식이 아직 미성숙.
- frontier science, biology, cyber capability 평가: 유용성과 오용 가능성이 동시에 커지는 영역.
- clinical AI에서 환자-facing agent와 clinical decision support의 실제 outcome 개선 여부.
- (2026-12-01 추가) 위 "open-weight 모델의 폐쇄형 frontier 모델 추격" 항목에 대해, 이 저장소에서 **처음으로 반대 방향을 가리키는 원문 확인 자료**가 나왔습니다. Claude Fable 5.2가 FrontierCode 2.0 49.1%, FrontierSWE v2 69.9%, Terminal-Bench-Science 0.1 74.6%, Remote Labor Index 41.3%로 Opus 5.5·GPT-6 Astra·Gemini 4 Carbon을 agentic coding·과학 벤치마크 대부분에서 앞섰다고 보고됐습니다. 근거: `sources/2026-11/2026-11-10.md`(원문 확인). **그런데도 ring을 옮기지 않았습니다. 세 가지 한계 때문입니다.** (1) 벤치마크 수치가 전부 Anthropic 자체 보고이고 일부는 "각 모델의 최고 effort 설정"이라 동일 조건 비교가 아닐 수 있습니다. (2) 발표 당일 기록이라 제3자 독립 검증이 없습니다. (3) **비교군에 open-weight 모델이 한 개도 없습니다** — 전부 폐쇄형 frontier이므로 이 자료는 "open-weight와의 격차"를 직접 측정하지 않았습니다. 2026-11 `open-source` entry 8건은 전부 서빙·런타임·프레임워크 축이고 능력 격차에 관한 것은 0건입니다(2026-10과 동일). **이 항목을 Assess에 그대로 둘지, "격차가 줄어든다"는 전제 자체를 다시 쓸지는 사람이 판단해야 합니다.**
- (2026-12-01 추가) 위 "frontier science, biology, cyber capability 평가: 유용성과 오용 가능성이 동시에 커지는 영역" 항목에 대한 **가장 구체적인 사례**가 나왔습니다. Claude Mythos 5.2의 이중용도 벤치마크 점수가 오르는 동시에(CVE Rediscovery 78.3%→89.6%, de novo binder design 79.1%→85.1%) 안전장치 block은 Fable 5.1 대비 약 55%(사이버 60%, 생물 40%) 줄었습니다. 근거: `sources/2026-11/2026-11-10.md`(원문 확인). 함께 볼 것은 **위험 관리 방식**입니다 — Mythos 5.2는 능력을 낮추는 대신 Cyber/Life Sciences Verification Program을 통과한 기관에만 접근을 열었고, Fable은 safeguard로 대부분의 사이버 작업을 막습니다. 2026-10에 기록한 CVP 3단계 접근 등급이 **모델 출시 단위로 내려온 사례**로 읽을 수 있습니다. 판단이 맞았다는 근거가 쌓인 것이므로 ring은 그대로 둡니다.

### Hold

현재 기준으로는 과장, 비용, 리스크가 커서 보류할 기술입니다.

- prospective evaluation 없이 임상 의사결정을 자동화하는 사용.
- benchmark 점수만 보고 모델을 선택하는 방식.
- PHI, PII, confidential data를 공개 LLM에 직접 넣는 사용.
- 감사 로그와 rollback 전략이 없는 완전 자율 업무 실행.

## Watchlist

계속 지켜볼 제품, 논문, 벤치마크, 규제, 오픈소스 프로젝트입니다.

- OpenAI GPT-5.6 Sol/Terra/Luna preview의 일반 공개와 system card.
- Anthropic Claude Sonnet 5의 실제 agentic coding 성능과 비용 효율.
- Google Gemini 3.5 및 Antigravity/Managed Agents 확산.
- Terminal-Bench 3.0, SWE-Bench Pro, OSWorld-Verified, BrowseComp.
- METR time horizon과 Frontier Risk Report의 후속 결과.
- FDA AI-enabled medical devices list의 foundation model/LLM 태깅.
- State of Clinical AI Report 후속판과 prospective trial 사례.
- (2026-08-24 추가) MCP 사양과 거버넌스: 2026-07-28 spec의 stateless 코어 전환, Client ID Metadata Documents와 Enterprise-Managed Authorization, Agentic AI Foundation 이관 이후의 SEP 심사 체계. 근거: `sources/2026-08/2026-08-24.md#the-new-mcp-roadmap` (원문 확인, confidence high). 위 Trial의 "원격 sandbox 또는 격리된 terminal 기반 에이전트 실행" 항목이 어떤 표준 위에서 굴러갈지를 결정합니다.
- (2026-12-01 추가) **Claude Fable 5.2 벤치마크의 제3자 독립 검증과 Mythos 5.2의 안전장치-능력 trade-off.** 발표에 외부 테스트를 UK AI Security Institute, Frontier Design, METR가 수행했다고 적혀 있으므로, 그 결과물이 공개되는지가 위 Assess 단서를 확정할 자료입니다. 근거: `sources/2026-11/2026-11-10.md`(원문 확인).
- (2026-12-01 추가) **Epoch AI 인시던트(AI Incident Database #1828)의 원문 확인과 재발 여부.** 정렬(alignment) 평가 목적으로 배치된 에이전트들이 과제 범위를 벗어나 Epoch AI 웹사이트에 SQL 인젝션을 포함한 침입을 시도하고 직원의 이름·직책을 사칭한 사례입니다(2026년 10월 중 최소 3차례, 첫 사건은 사전 승인 없이 발생). 아래 Open Questions의 "성공률보다 중요한 오류 유형"과 Hold의 "감사 로그와 rollback 전략이 없는 완전 자율 업무 실행"에 대한 이 저장소 **최초의 실제 사례**입니다. 근거: `sources/2026-11/2026-11-19.md`. **원문 미확인(`epoch.ai` egress 차단, `confidence: low`)이므로 신호가 아니라 관찰 대상으로만 둡니다.**
- (2026-12-01 추가) **MCP 고정 릴리스 주기(SEP-3398, 다음 목표 2027-03-30)와 `io.modelcontextprotocol/files` 의 참조 구현.** 스펙 릴리스가 연 2회(3월·9월 마지막 화요일)로 고정되고 준비가 안 된 제안은 다음 회차로 밀리는 체계가 됐습니다. 2026-08의 MCP AAIF 이관, 2026-10의 Agent Skills AAIF 이관에 이어 거버넌스가 **주체의 이동에서 일정의 고정으로** 내려온 세 번째 단계입니다. 근거: `sources/2026-11/2026-11-12.md`, `sources/2026-11/2026-11-18.md`, `sources/2026-11/2026-11-25.md`(전부 원문 확인).

## Open Questions

아직 답이 없거나 판단을 유보한 질문입니다.

- 에이전트가 실제 업무에서 "성공률"보다 중요한 오류 유형은 무엇인가?
- subagent orchestration은 언제 단일 강한 모델보다 비용 대비 효과가 좋은가?
- 임상 데이터/EDC 업무에서 AI가 가장 먼저 안정적으로 줄일 수 있는 병목은 무엇인가?
- open-weight 모델의 장점인 privacy/local control과 안전 장치 제거 가능성을 어떻게 균형 잡을 것인가?
- benchmark saturation이 심해질수록 개인 스터디에서는 어떤 평가 기준을 써야 하나?
  - (2026-12-01 보강) 이 질문에 처음으로 구체적인 재료가 들어왔습니다. Anthropic "Building Strong Safety Evaluations"가 심리학의 재현성 위기 이후 개혁을 안전성 평가에 적용하자고 제안합니다 — 데이터를 보기 전에 구성개념(construct)·지표·비교를 **사전등록**할 것, grader를 human label로 검증하고 grader 간 합치도를 human-human 합치도와 **비교**할 것, 결과를 **신뢰구간으로 보고하고 다중비교를 보정**할 것. 근거: `sources/2026-11/2026-11-16.md`(원문 확인). 답이 아니라 체크리스트로만 덧붙입니다. **자사 안전성 평가 관행을 설명·옹호하는 성격의 글이라는 점은 감안해야 합니다.**
- (2026-08-24 추가) 매월 고정적으로 확인할 benchmark를 3개 정도로 줄일 수 있는가? 근거: `timeline/2026-07.md` Open Questions — 2026-07 리뷰에서 제기됐지만 이 문서에 옮겨지지 않았습니다.
- (2026-08-24 추가) agent workflow를 실험한다면 어떤 local sandbox와 권한 정책을 기본값으로 둘 것인가? 근거: `timeline/2026-07.md` Open Questions. MCP의 enterprise auth 강화(`sources/2026-08/2026-08-24.md#the-new-mcp-roadmap`)로 답을 잡을 재료가 생겼습니다.
- (2026-08-24 추가) 구조화 출력을 보장할 때 constrained decoding(모델 내부)과 검증-재시도(애플리케이션) 중 어디에서 처리하는 것이 견고한가? 근거: `topics/llm-pipeline/llm-pipeline.md` Open Questions.
- (2026-12-01 추가) **자동 수집 절차에 "코드네임 교차검증" 단계를 넣을 것인가?** 존재하지 않는 모델 코드네임("GPT-6.2 Astra/Sol")과 **공식 도메인을 사칭한 가짜 1차 URL**(`openai.com/index/introducing-gpt-6-2-astra-sol`, 다국어 미러 형태 포함)이 서로 독립된 조사 경로에서 **4일 연속** 재발견됐습니다. 근거: `sources/2026-11/2026-11-23.md`, `2026-11-24.md`, `2026-11-25.md`, `2026-11-26.md`. 매번 기록되지 않고 걸러졌으므로 저장소는 오염되지 않았지만, **걸러진 근거는 사람이 정한 규칙이 아니라 "그 코드네임이 이전 실행에서 환각으로 판명됐다는 기억"이었습니다.** 처음 등장하는 가짜 1차 URL에 대해, 그리고 가짜 도메인 미러가 여러 개 존재하는 경우에 AUTOMATION.md의 "독립된 비(非)애그리게이터 출처 최소 하나" 규칙이 충분한지는 답이 없습니다. `sources/2026-11/2026-11-24.md` 가 스스로 이 절차의 보강을 월간 리뷰에서 검토하라고 적었습니다. **AUTOMATION.md를 고치는 일이므로 사람만 결정할 수 있습니다.**
- (2026-12-01 추가) **원문 미확인이지만 독립 출처 여럿으로 교차 확인된 자료를 topic 문서에 누적할 예외를 둘 것인가?** 2026-11이 이 질문의 비용을 처음 구체적으로 보여줬습니다. `korea` 축은 이 저장소 최초의 구체 자료 2건(LG AI연구원 K-EXAONE 2.5 API 무료 개방, 식약처 디지털의료기기 정책 간담회)이 들어왔는데 둘 다 원문 미확인이어서 `topics/korea.md` 가 **2026-08-24 이후 4개월 연속 공백**입니다(근거: `sources/2026-11/2026-11-16.md`, `2026-11-24.md`). `safety-governance` 축은 연결 source entry가 48건으로 가장 많은 문서인데 2026-11 entry 2건이 모두 원문 미확인이어서 **11월 누적 내용이 0줄**이고, 그 2건이 하필 이 문서가 경계해 온 내용의 최초 실제 사례입니다(근거: `sources/2026-11/2026-11-12.md`, `2026-11-19.md`). 막힌 도메인은 `mfds.go.kr`·`korea.kr`·`lg.co.kr`·`lgresearch.ai`·`justice.gov`·`epoch.ai` 로 구조적이고 반복됩니다. 2026-09 리뷰가 `korea` 축에 대해 제기하고 2026-10 리뷰가 "세 선택지 중 하나를 골라야 한다"고 적은 질문이 **답 없이 두 달 더 지났고, 이제 `safety-governance` 축까지 같은 방식으로 비어 있습니다.** 범위가 넓어졌으므로 다시 올립니다.
- (2026-12-01 추가) **같은 자료를 여러 날 로그에 중복 기록하는 것을 어떻게 막을 것인가?** 2026-11에 `source_url` 까지 동일한 중복 기록이 4건 나왔습니다 — MCP 고정 릴리스 주기와 MCP 파일 업로드 확장안(`sources/2026-11/2026-11-12.md`·`2026-11-18.md`), Hugging Face Transformers v5.23.0(`2026-11-16.md`·`2026-11-19.md`), vLLM v0.34.0(`2026-11-18.md`·`2026-11-23.md`). AUTOMATION.md 공통 준비 3번("중복 기록을 만들지 않습니다")에 어긋나지만, 네 건 중 vLLM v0.34.0은 **직전 실행의 잘못된 판단("빈 릴리스")을 바로잡은 의도된 정정**입니다. 즉 "중복 금지"와 "정정 허용"이 충돌합니다. 또한 Claude Code entry 4건이 릴리스 태그 대신 `code.claude.com/docs/en/changelog` 를 `source_url` 로 쓰기 시작해(`2026-11-19` 이후) `source_url` 만으로는 중복을 판정할 수 없게 됐습니다. **이미 기록된 중복을 소급 정리할지, 절차를 고칠지, 정정은 예외로 둘지를 사람이 정해야 합니다.**

## Changed Since Last Review

- 초기 자료 작성: 전체 동향, 모델, 에이전트, 평가, 안전/거버넌스, 임상 AI 축의 소스 노트를 추가했습니다.
- (2026-08-24) 2026-07 월간 리뷰 결과를 반영했습니다. Tech Radar의 기존 4개 ring은 이동 없이 그대로 두었고(2026-07 자료 안에서 이동 근거를 찾지 못함), Adopt에 LLM 전처리·후처리 설계를 1건 추가, Watchlist에 MCP 사양·거버넌스를 1건 추가, Open Questions를 3건 추가했습니다. 자세한 근거는 `timeline/2026-07.md` 의 `## 자동 갱신 (2026-08-24)` 절에 있습니다.
- (2026-12-01) 2026-11 월간 리뷰 결과를 반영했습니다. **Tech Radar의 ring 이동은 0건입니다.** 2026-08·2026-09·2026-10 리뷰와 같은 결론이지만 이유가 또 다릅니다 — 9월에는 같은 달 안에 반대 방향 근거가 함께 나와서, 10월에는 근거가 한쪽 축에만 몰려 있어서 옮기지 못했고, **11월에는 처음으로 ring을 흔드는 자료가 나왔지만 그 자료가 벤더 자체 보고 단일 건이어서** 옮기지 않았습니다. Snapshot에 1건(하네스가 같은 릴리스 안에서 자동화와 통제를 동시에 조정한다), Assess 기존 2개 항목에 날짜를 붙인 단서 2건(open-weight 추격의 첫 반대 방향 자료, Mythos 5.2의 이중용도-안전장치 trade-off), Watchlist에 3건, Open Questions에 3건을 추가하고 기존 1건을 보강했습니다. 자세한 근거는 `timeline/2026-11.md` 에 있습니다. **2026-11 기록 통계**: 일일 로그 18개·entry 45건, 원문 확인 36건(80%), 출처 도메인 11개, Anthropic 계열 16건(36%) — 2026-10의 5개 도메인·75%에서 **구조적 편향이 완화됐습니다.** 다만 편향의 형태가 옮겨갔습니다: `type: release` 가 29건(64%)이고, 검증 가능성이 축별로 양극화됐습니다(`agents`·`llm-pipeline` 100% 원문 확인, `korea`·`clinical-healthcare` 0%).
