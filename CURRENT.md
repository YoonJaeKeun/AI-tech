---
title: "Current AI Tech View"
last_reviewed: 2027-01-01
review_cycle: monthly
---

# Current AI Tech View

이 문서는 2027-01-01 기준 AI 기술동향 판단을 한 장으로 유지하는 곳입니다. 자세한 근거는 `sources/`와 `timeline/`에 남기고, 여기에는 지금의 결론만 간결하게 둡니다.

## Snapshot

- 가장 중요하게 볼 흐름: AI는 단일 챗봇 성능 경쟁에서 도구 사용, 장기 작업, 에이전트 실행, 비용 효율, 안전 장치 경쟁으로 이동하고 있습니다.
- 최근 판단이 바뀐 부분: 모델 자체의 지능보다 "어떤 harness와 workflow로 쓰는가"가 실제 성능 차이를 크게 만듭니다.
- 다음 월간 리뷰 때 다시 확인할 부분: GPT-5.6 계열의 일반 공개 여부, Claude Sonnet 5의 실사용 평가, Google Antigravity/Gemini 3.5의 개발자 생태계 확산, 임상 AI의 전향적 검증 사례.
- (2026-08-24 갱신) "harness와 workflow가 성능 차이를 만든다"는 위 판단에는 에이전트 실행 루프와 별개의 축이 하나 더 있습니다. 단일 LLM 호출에서도 무엇을 컨텍스트에 넣는가(전처리)와 출력을 얼마나 견고하게 파싱·검증하는가(후처리)가 실제 품질을 가릅니다. 근거: 2026-07-09에 신설한 `topics/llm-pipeline/llm-pipeline.md` 의 Current View.
- (2027-01-01 추가) **능력 확장 발표와 거버넌스 발표가 한 세트로 묶여 나옵니다.** 2026-11까지는 이 교대가 릴리스 노트 층위(같은 릴리스 안에서 자동화 확대와 통제 강화가 함께 움직임)에서 관찰됐는데, 2026-12에는 기업 발표 층위로 올라왔습니다. 2026-12-21 하루에 Claude Opus 5.6 / Claude Sonnet 5.6 공개와 "Updating Claude's Constitution"(Constitution v2), "Sharing our current approach to aligning Claude", "Piloting a speed limit on AI self-improvement"(출시 후 14일 역량연구 금지 조치의 첫 시행 결과)가 동시에 나왔고, 2026-12-10 Risk Report 갱신은 리스크 등급 상향과 차기 프론티어 모델 사전학습 연기를 함께 발표했습니다. 근거: `sources/2026-12/2026-12-22.md`, `sources/2026-12/2026-12-24.md`, `sources/2026-12/2026-12-14.md`, `sources/2026-12/2026-12-18.md` (근거 6건 전부 원문 확인). **단서: 이 패턴은 현재 Anthropic 발표에서만 확인됐습니다.** 2026-12의 OpenAI·Google·Meta·Mistral 발표는 전부 원문 미확인이라 다른 벤더에서 같은 패턴이 나타나는지는 이 자료로 말할 수 없습니다.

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
- (2027-01-01 추가) **Anthropic Risk Report의 "자동화 AI R&D 리스크 uncertain" 상향과 차기 프론티어 모델 사전학습 2027-01 연기가 실제로 지켜지는지.** misalignment는 "very low→low", 자동화 AI R&D는 "low→uncertain"으로 바뀌었고, 차기 모델 사전학습이 2027-01까지 연기됐습니다. "자사를 포함한 어떤 프론티어 개발사도 모델 가중치 탈취를 막을 보안을 갖추지 못했다"는 진술이 함께 실렸습니다. 근거: `sources/2026-12/2026-12-14.md` (원문 확인, confidence high). **리스크 등급이 올라가서 실제 개발 일정이 미뤄진 첫 사례**이므로, 2027-01에 사전학습이 시작되는지와 등급이 다시 내려가는지가 위 Assess의 "frontier science, biology, cyber capability 평가"를 확정할 자료입니다. "uncertain"은 악화가 아니라 "확신을 갖고 낮다고 말할 수 없어졌다"는 불확실성 증가로 읽습니다.
- (2027-01-01 추가) 위 "Anthropic Claude Sonnet 5의 실제 agentic coding 성능과 비용 효율" 항목은 이제 **Claude Opus 5.6 / Claude Sonnet 5.6 기준으로 읽습니다.** 2026-12-21 공개, 가격 동결, Claude Code v2.1.354로 당일 통합됐고, 발표에 세이프가드를 이유로 일반 공개를 의도적으로 지연했다고 명시돼 있습니다. 근거: `sources/2026-12/2026-12-22.md` (원문 확인, confidence high). 기존 문장을 지우지 않고 읽는 기준만 갱신합니다.
- (2027-01-01 추가) **실시간 풀-듀플렉스(동시 듣기·보기·말하기) 음성·영상 경쟁.** OpenAI GPT-Live-1.2(2026-12-18, Advanced Voice 대체)와 Google Gemini Live Duplex 1 / Gemini Live 1(2026-12-16, Google 최초)이 같은 주에 나왔습니다. 근거: `sources/2026-12/2026-12-21.md`. **두 건 모두 `confidence: low` / `status: unverified` 이므로 신호가 아니라 관찰 대상으로만 올립니다** — `openai.com`·`blog.google` egress 차단으로 원문을 열지 못했습니다. 이 저장소의 기존 판단축(harness·workflow 중심)과 다른 새 축이고, 접근이 열리면 가장 먼저 확인할 항목입니다.

## Open Questions

아직 답이 없거나 판단을 유보한 질문입니다.

- 에이전트가 실제 업무에서 "성공률"보다 중요한 오류 유형은 무엇인가?
- subagent orchestration은 언제 단일 강한 모델보다 비용 대비 효과가 좋은가?
- 임상 데이터/EDC 업무에서 AI가 가장 먼저 안정적으로 줄일 수 있는 병목은 무엇인가?
- open-weight 모델의 장점인 privacy/local control과 안전 장치 제거 가능성을 어떻게 균형 잡을 것인가?
- benchmark saturation이 심해질수록 개인 스터디에서는 어떤 평가 기준을 써야 하나?
- (2026-08-24 추가) 매월 고정적으로 확인할 benchmark를 3개 정도로 줄일 수 있는가? 근거: `timeline/2026-07.md` Open Questions — 2026-07 리뷰에서 제기됐지만 이 문서에 옮겨지지 않았습니다.
- (2026-08-24 추가) agent workflow를 실험한다면 어떤 local sandbox와 권한 정책을 기본값으로 둘 것인가? 근거: `timeline/2026-07.md` Open Questions. MCP의 enterprise auth 강화(`sources/2026-08/2026-08-24.md#the-new-mcp-roadmap`)로 답을 잡을 재료가 생겼습니다.
- (2026-08-24 추가) 구조화 출력을 보장할 때 constrained decoding(모델 내부)과 검증-재시도(애플리케이션) 중 어디에서 처리하는 것이 견고한가? 근거: `topics/llm-pipeline/llm-pipeline.md` Open Questions.
- (2027-01-01 추가) **`sources/2026-12/2026-12-16.md` 에 기록된 "NIST SI RMF 2.0" entry를 유지할 것인가, 단서를 달 것인가, 철회할 것인가?** 이 저장소가 같은 주장에 대해 실행마다 반대 답을 낸 첫 사례입니다. 2026-12-16 실행은 독립 매체 5곳 교차 확인을 근거로 `confidence: low` / `status: unverified` 로 기록했고, 2026-12-22 실행은 같은 주장을 "새로운 환각 의심 패턴"으로 플래그하고 기록을 거부했으며, 2026-12-23·12-25·12-28·12-29 네 번 더 배제했습니다(`sources/2026-12/2026-12-22.md`~`2026-12-29.md`). **12-22 이후 다섯 번의 실행 중 어느 것도 12-16 entry가 이미 존재한다는 사실을 언급하지 않았습니다.** 12-16 기록은 AUTOMATION.md의 "독립된 비애그리게이터 출처 최소 하나" 기준을 충족했고 Limitations에 "일치된 재인용에 가깝다"는 단서까지 달려 있으므로 **규칙 위반이 아닙니다.** CLAUDE.md의 "기존 내용을 덮어쓰지 않습니다" 원칙 때문에 자동 실행은 이 entry를 지우지 않았습니다. **사람만 정할 수 있는 결정입니다.** 1차 도메인(`nist.gov`)은 2026-12 내내 egress 차단이었습니다.
- (2027-01-01 추가) **"아직 확인하지 못했다"와 "존재하지 않는다"를 절차에서 어떻게 구분할 것인가?** 2026-12는 이 구분이 양쪽으로 틀릴 수 있다는 것을 같은 달 안에 보여줬습니다. (1) 2026-11 내내 환각으로 반증해온 "SGLang v1.0"이 2026-12-04에 **실제로 출시**됐고 GitHub 원문으로 확인됐습니다(`sources/2026-12/2026-12-07.md`, 원문 확인). (2) 2026-11부터 반복 배제해온 "GPT-6.x Astra" 계열에 대해, 2026-12-24 실행이 VentureBeat·9to5Mac·SDTimes 등 독립 비애그리게이터 매체 다수가 2026-12-11 공개일과 `gpt-6.3-astra` API명을 일관되게 보도하는 정황을 찾고 **기존 배제 판단을 뒤집을지 월간 리뷰에서 확인이 필요하다**고 직접 적었습니다(`sources/2026-12/2026-12-24.md`). 2027-01-01 월간 실행도 `openai.com` 차단으로 확인하지 못했습니다. 두 사례의 원인은 같습니다 — **1차 도메인이 막혀 반증도 확증도 못 하는데 실행마다 그 공백을 다르게 메웁니다.**
- (2027-01-01 추가) **AI 보조가 정확도를 올리면서 동시에 오답 확신을 올리는 조건은 무엇인가?** Nature Medicine "RaDaR" 희귀질환 진단 보조 LLM 무작위 배정 시험이 의사 진단 정확도를 21.4%p 올리면서 **오답에도 고확신을 보이는 비율이 함께 올랐다**고 보고했습니다. 연구 스스로 진단명 일치만 측정했고 처방·전원·예후 같은 outcome은 측정하지 않았다고 밝혔습니다. 근거: `sources/2026-12/2026-12-16.md` — **원문 미확인(`nature.com` egress 차단)이므로 이 질문도 미확인 자료에 기반합니다.** 위 "에이전트가 실제 업무에서 성공률보다 중요한 오류 유형은 무엇인가?"의 임상판이며 그보다 구체적입니다. 위 Hold의 "prospective evaluation 없이 임상 의사결정을 자동화하는 사용" 경계와 정확히 들어맞습니다.
- (2027-01-01 추가) **오픈웨이트 라이선스의 상업적 제한을 어떻게 평가할 것인가?** Mistral 5 Nano & Flash가 연매출 10억 달러 이상 기업의 호스팅을 제한하고, Meta Muse Glimmer 1.5는 가중치만 Apache 2.0으로 공개하고 학습 데이터·파이프라인은 비공개입니다. 근거: `sources/2026-12/2026-12-21.md` (**두 건 모두 원문 미확인**). 기존에 기록된 완전 개방형(Apache/MIT) 오픈웨이트와 다른 패턴이고, 위 Assess의 "open-weight 모델의 폐쇄형 frontier 모델 추격" 판단에서 **"open-weight"가 무엇을 뜻하는지**에 직접 영향을 줍니다.

## Changed Since Last Review

- 초기 자료 작성: 전체 동향, 모델, 에이전트, 평가, 안전/거버넌스, 임상 AI 축의 소스 노트를 추가했습니다.
- (2027-01-01) 2026-12 월간 리뷰 결과를 반영합니다. **Tech Radar의 ring 이동은 0건입니다 — 2026-08·2026-09·2026-10·2026-11 리뷰에 이어 다섯 달 연속이고, 2026-12의 이유는 또 다릅니다.** 2026-11에는 ring을 흔드는 자료가 나왔지만 벤더 단일 보고여서 옮기지 못했고, 2026-12에는 **ring을 흔드는 자료 자체가 나오지 않았습니다** — entry 85건의 `My Take` 를 전수 확인한 결과 기존 판단과 정면으로 어긋난 것은 0건입니다. Snapshot에 1건, Watchlist에 3건, Open Questions에 4건을 추가하고 `last_reviewed` 를 갱신합니다. 자세한 근거는 `timeline/2026-12.md` 에 있습니다. **이 제안은 main 기준으로 작성했으므로 아직 머지되지 않은 PR #2~#6이 제안한 항목은 포함하지 않습니다.**
- (2027-01-01 확인 필요) 2026-12는 **기록량이 역대 최대(일일 로그 23개, entry 85건)인 대신 원문 확인율이 석 달 연속 떨어진 달**입니다 — 2026-10 93%(44건 중 41건) → 2026-11 80%(45건 중 36건) → 2026-12 66%(85건 중 56건). 출처 도메인은 5개(2026-10) → 11개(2026-11) → 31개로 넓어졌고 Anthropic 계열 비중은 75% → 36% → 33%로 유지됐으므로, 2026-09·2026-10 리뷰가 지적한 구조적 편향은 완화된 상태입니다. 그러나 **축별 검증 가능성의 양극화는 더 벌어졌습니다**: `llm-pipeline` 16건 100%, `agents` 25건 92% / `models` 12건 33%, `safety-governance` 12건 33%, `clinical-healthcare` 4건 25%, **`korea` 11건 0%**. `topics/korea.md` 는 `last_reviewed: 2026-08-24` 로 5개월 연속 공백이고, 환자에게 닿는 임상 자료의 topic 누적은 다섯 달 연속 0건입니다. 이 수치들은 PR #6이 이미 제안한 "원문 미확인이지만 교차 확인된 자료를 topic에 누적할 예외를 둘 것인가?"라는 결정의 비용이 커졌다는 뜻이므로, 중복 항목을 만들지 않고 여기에 수치만 남깁니다.
- (2026-08-24) 2026-07 월간 리뷰 결과를 반영했습니다. Tech Radar의 기존 4개 ring은 이동 없이 그대로 두었고(2026-07 자료 안에서 이동 근거를 찾지 못함), Adopt에 LLM 전처리·후처리 설계를 1건 추가, Watchlist에 MCP 사양·거버넌스를 1건 추가, Open Questions를 3건 추가했습니다. 자세한 근거는 `timeline/2026-07.md` 의 `## 자동 갱신 (2026-08-24)` 절에 있습니다.
