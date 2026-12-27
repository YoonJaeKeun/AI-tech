---
title: "Models"
topic: models
last_reviewed: 2026-12-27
---

# Models

기초 모델, 추론 모델, 멀티모달 모델, 오픈 모델, 모델 라우팅과 관련된 누적 정리입니다.

## Current View

- frontier 모델 경쟁은 "정답률 높은 챗봇"에서 "추론 effort, 긴 context, tool use, cost tier, safety layer를 조합한 시스템" 경쟁으로 이동하고 있습니다.
- 최신 발표들은 coding, biology, cybersecurity, agentic workflow 같은 실제 실행형 작업을 강하게 강조합니다.
- open-weight 모델은 접근성과 privacy 측면에서 중요해졌지만, release 이후 회수가 어렵고 safeguard 제거가 쉽다는 리스크가 있습니다.

## Key Concepts

- Inference scaling: 응답 시점에 더 많은 계산과 추론 단계를 쓰는 방식입니다.
- Reasoning effort: 사용자가 작업 난이도에 따라 모델의 사고 깊이와 비용을 조절하는 제품 패턴입니다.
- Model family: flagship, balanced, fast/cheap 모델을 함께 제공해 routing과 비용 최적화를 가능하게 하는 구성입니다.
- Open-weight vs open-source: weights 공개와 training data/code 공개는 다릅니다.
- System card: 모델의 capability, limitation, safety evaluation을 기록한 문서입니다.

## Notable Systems

- OpenAI GPT-5.6 Sol/Terra/Luna: Sol은 flagship preview, Terra는 균형형, Luna는 저비용형으로 소개되었습니다.
- Anthropic Claude Sonnet 5: Sonnet급 모델에서 agentic coding과 tool use 성능을 크게 끌어올린 사례입니다.
- Google Gemini 3.5 series: Antigravity와 Managed Agents 흐름에서 agent-first 개발 플랫폼과 함께 제시되었습니다.
- Llama, DeepSeek, Qwen 계열 open-weight 모델: 폐쇄형 frontier와의 격차 축소와 배포 리스크를 동시에 봐야 합니다.
- (2026-09-27 추가) Anthropic Claude Opus 5.5(2026-09-22 공개, 원문 확인): Claude Fable 5.1급 성능을 Opus 5 대비 약 40% 낮은 비용(입력 $4/출력 $20 per Mtok, 캐시 읽기 $0.20)에 제공하며 처리 속도는 30% 이상 빠릅니다. Terminal-Bench 4.0 66.4%, GDPval-AA v2.1 1846 Elo, OSWorld 2.0 81.8%를 제시했고, METR·Frontier Design 등 외부 평가자의 사전 검증을 거쳤다고 밝혔습니다. (sources/2026-09/2026-09-23.md)
- (2026-10-04 추가) Anthropic Claude Sonnet 5.5(2026-09-28 공개, 원문 확인): Sonnet 5와 동일 가격(입력 $2/출력 $10 per Mtok, 캐시 읽기 $0.20)에 출력 생성이 30% 이상 빨라지고 작업당 비용은 최대 30% 낮아졌다고 밝힙니다. Terminal-Bench 4.0 70.6%(Sonnet 5는 10.3%), CursorBench 4.0 55.5%(Opus 5.5와 2점 차), GDPval-AA v2.1 1844, OSWorld 2.1 80.1%를 제시했습니다. Watchlist의 "Claude Sonnet 5의 실제 agentic coding 성능과 비용 효율" 항목이 다음 세대로 이어지는 직접 후속 사례입니다. (sources/2026-09/2026-09-29.md)
- (2026-10-11 추가) Anthropic Claude Haiku 5.5(2026-10-07 공개, 원문 확인): Haiku 계열 최초로 조절 가능한 effort(Low~Max)를 지원하는 가장 저렴·빠른 소형 모델입니다. Haiku 4.5 대비 평균 약 75% 저렴하다고 밝혔으나(10만 토큰까지 90%, 그 이상 50%), 새 tokenizer로 토큰 사용량 자체가 약간 늘어 절감폭이 일부 상쇄됩니다. Terminal-Bench 4.0 39.2%(Haiku 4.5는 0.0%, Sonnet 5.5는 70.6%)로 Anthropic은 복잡한 agentic coding에는 여전히 Sonnet 5.5·Opus 5.5가 낫다고 명시했습니다. 소형 모델에까지 effort 조절이 내려온 것은 Trial의 "추론 effort를 조절하는 모델 선택 전략"을 모델 선택 레이어에서 재확인하는 사례입니다. (sources/2026-10/2026-10-08.md)
- (2026-11-15 추가) Anthropic Claude Fable 5.2·Claude Mythos 5.2 공개(2026-11-09, 원문 확인): 같은 기반 모델을 공유하며 접근 권한으로만 구분됩니다. Fable은 사이버·생물 안전장치를 갖춰 모든 사용자에게 공개되고, Mythos는 Cyber/Life Sciences Verification Program을 통과한 검증된 기관에만 제공됩니다. 가격은 표준 입력 $8/출력 $40 per Mtok, Fast mode는 최대 2.5배 빠르고 $16/$80입니다. 벤치마크에서 Fable 5.2는 Opus 5.5·GPT-6 Astra·Gemini 4 Carbon을 FrontierCode 2.0(agentic coding, Xhigh) 49.1%, FrontierSWE v2 69.9%, Terminal-Bench-Science 0.1 74.6%, Remote Labor Index 41.3% 등 대부분의 agentic coding·과학 벤치마크에서 앞섰다고 보고됐습니다(Anthropic 자체 보고, 발표 당일이라 제3자 독립 검증은 아직 없음). Assess의 "open-weight 모델의 폐쇄형 frontier 모델 추격" 판단과는 반대 방향(폐쇄형 frontier가 다시 격차를 벌림)의 신호입니다. Mythos 5.2는 CVE Rediscovery 89.6%, de novo binder design 85.1% 같은 이중용도 벤치마크 점수가 오르는 동시에 안전장치 block은 Fable 5.1 대비 약 55%(사이버 60%, 생물 40%) 줄어, Assess의 "frontier science, biology, cyber capability 평가: 유용성과 오용 가능성이 동시에 커지는 영역" 판단의 구체 사례입니다. (sources/2026-11/2026-11-10.md)
- (2026-12-20 추가) Anthropic Messages API Async tools 정식 출시(GA), Claude Managed Agents에는 퍼블릭 베타(2026-12-09, 원문 확인): 긴 시간이 걸리는 tool call(테스트 스위트, 대용량 데이터 분석, 문서 검색 등) 실행 중 Claude가 다른 작업을 계속할 수 있게 됐습니다 — 매 tool 결과마다 블로킹하지 않습니다. Claude Opus 4.8 이상 필요. 플랫폼별 지원 범위가 달라 Claude Platform·AWS/Google Cloud상의 Anthropic 관리형 모델은 전체 지원하지만 Bedrock·Google 관리형·Microsoft Foundry는 Messages API 버전만 지원합니다(Managed Agents 베타는 미지원). Snapshot의 "모델 자체 지능보다 harness/workflow가 성능 차이를 만든다"는 판단을 harness 레벨 기능 확장으로 다시 뒷받침합니다. (sources/2026-12/2026-12-15.md)
- (2026-12-27 추가) Anthropic Claude Opus 5.6 / Claude Sonnet 5.6 공개(2026-12-21, 원문 확인): 2026-08 로그 이후 처음 나온 Claude 메인 라인 메이저 업그레이드입니다. Sonnet 5.6은 Free 플랜 기본 모델로 전환됐고, Opus 5.6은 세이프가드 강화를 이유로 일반 공개를 의도적으로 지연했다고 공식 밝혔습니다. Opus 5.6은 비전/공간추론·프런트엔드 코딩·3D 모델 생성("Claude 3D Builds")을 강화했고, Sonnet 5.6은 반복 업무 안정성·가독성을 개선했습니다. 두 모델 모두 가격은 전작과 동일(Opus $4/$20, Sonnet $2/$10 per Mtok). 생물·사이버보안·암호학·LLM 프리트레이닝 관련 요청은 분류기가 구버전 모델로 리다이렉트합니다. Terminal-Bench 4.1·HealthBench Professional 등 벤치마크 수치는 전부 Anthropic 자체 발표치라 기록에서 제외했습니다. "세이프가드 때문에 일반 공개를 의도적으로 지연"한다고 공식 밝힌 점은 Risk Areas/Hold의 "자율 확장+통제 강화 동시 진행" 패턴과 정확히 일치하며, 가격을 동결한 채 스펙만 올린 점은 harness/workflow 경쟁 심화라는 Snapshot 판단과도 맞물립니다. Watchlist의 "Claude Sonnet 5의 실제 agentic coding 성능과 비용 효율" 항목을 Sonnet 5.6 기준으로 갱신할 근거이며, 같은 날 Claude Code v2.1.354가 바로 통합했습니다(`topics/agents/agents.md` 참고). (sources/2026-12/2026-12-22.md)

## Key Concepts

- (2026-09-27 추가) Frontier science capability: 모델의 실행형 능력이 coding·agentic workflow를 넘어 기초과학 연구 자체로 확장되는 사례입니다. Anthropic이 2026-09-23 공개한 사례(원문 확인)에서는 Claude Science·Claude Code 기반 에이전트 파이프라인 약 950개가 21시간 동안 2억 1천만 토큰을 써서 DNA 서열 데이터베이스에서 CRISPR와 유사한 신규 효소계(ART)를 찾아냈고, 실제 습식 실험은 사람 과학자가 수행했습니다. CURRENT.md Assess의 "frontier science, biology, cyber capability 평가"가 지금까지 주로 오용 가능성 쪽에서 다뤄졌는데, 이번 사례는 유용성 쪽 구체 사례입니다. 이 축이 반복되면 `models`나 `clinical-healthcare`와 별개로 새 topic 슬러그(`frontier-science` 등) 신설을 검토할 근거로 남깁니다. (sources/2026-09/2026-09-24.md)
- (2026-10-04 추가) 위 frontier science capability 축에 두 번째 구체 사례가 나왔습니다. Claude Science 위에서 Fable 5.1이 N=4 super Yang-Mills 이론의 6-입자 산란 진폭을 9-loop 수준까지 독립 계산했고(2026-09-25, 원문 확인), SLAC 국립가속기연구소 물리학자 Lance Dixon이 결과를 검증했습니다. 부트스트랩 기법과 form-factor 접근 두 방법으로 상호 검증했으며 총 비용은 약 1,000~2,000달러입니다. Anthropic 연구자는 "이미 알려진 방법에 사람보다 조금 더 많은 컴퓨팅을 쓴 것"이라고 한계를 직접 밝혔습니다. (sources/2026-09/2026-09-28.md)

## Evaluation Notes

- 모델 선택은 단일 leaderboard보다 사용 목적별로 봐야 합니다: coding, terminal work, multimodal, clinical, safety, cost, latency.
- benchmark saturation 때문에 "잘 정의된 문제를 맞히는 능력"과 "실제 업무를 끝까지 수행하는 능력"을 분리해서 봐야 합니다.
- 비용 지표는 input/output token 가격뿐 아니라 retry, 실패 복구, human review 시간을 포함해야 합니다.

## Sources

- [Stanford AI Index 2026](../sources/2026-07/2026-07-09.md#the-2026-ai-index-report)
- [OpenAI GPT-5.6 Sol Preview](../sources/2026-07/2026-07-09.md#previewing-gpt-56-sol)
- [Anthropic Claude Sonnet 5](../sources/2026-07/2026-07-09.md#introducing-claude-sonnet-5)
- [Google I/O 2026 Developer Keynote](../sources/2026-07/2026-07-09.md#google-io-2026-developer-keynote-agentic-workflow)
- [International AI Safety Report 2026](../sources/2026-07/2026-07-09.md#international-ai-safety-report-2026)
- [Claude Opus 5.5](../sources/2026-09/2026-09-23.md#anthropic-claude-opus-55-공개--fable-51급-성능을-opus-5-대비-40-낮은-비용에)
- [Anthropic 생명과학 연구소, ART 효소계 발견](../sources/2026-09/2026-09-24.md#anthropic-새-생명과학-연구소-공개--claude-에이전트-950개가-crispr-유사-신규-효소계art-발견)
- [Claude Science 9-loop 산란 진폭 계산](../sources/2026-09/2026-09-28.md#anthropic-claude-science가-n4-super-yang-mills-이론의-9-loop-산란-진폭을-독립적으로-계산--물리학자-dixon이-검증)
- [Claude Sonnet 5.5](../sources/2026-09/2026-09-29.md#anthropic-claude-sonnet-55-공개--sonnet-5-동일-가격에-출력-30-빠르고-작업당-비용-최대-30-절감)
- [Claude Haiku 5.5](../sources/2026-10/2026-10-08.md#anthropic-claude-haiku-55-공개--가장-저렴빠른-소형-모델-haiku-계열-최초로-조절-가능한-effortlowmax-지원)
- [Claude Fable 5.2·Claude Mythos 5.2](../sources/2026-11/2026-11-10.md#anthropic-claude-fable-52claude-mythos-52-공개--코딩과학사이버-벤치마크-대폭-향상-안전장치-block-55-감소)
- [Anthropic Messages API Async tools GA](../sources/2026-12/2026-12-15.md)
- [Claude Opus 5.6 / Claude Sonnet 5.6](../sources/2026-12/2026-12-22.md)

## Open Questions

- reasoning effort를 높이는 것이 어떤 업무에서 실제 ROI로 이어지는가?
- open-weight 모델을 임상 데이터 환경에서 local/private하게 쓰는 것이 안전성과 운영비 측면에서 실용적인가?
- 모델 routing을 사람이 직접 고르는 방식과 자동 router 중 어떤 방식이 검증 가능성이 높은가?
