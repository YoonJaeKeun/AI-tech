---
title: "Evals / Benchmarks"
topic: evals-benchmarks
last_reviewed: 2026-12-27
---

# Evals / Benchmarks

AI 모델과 에이전트의 성능을 어떻게 측정할지 정리하는 주제 파일입니다.

## Current View

- 전통적인 QA, 시험, 단일 정답 benchmark는 빠르게 포화되고 있습니다.
- 2026년 현재 중요한 평가는 실제 업무에 가까운 coding, terminal, computer use, long-horizon task, clinical workflow 평가입니다.
- benchmark 점수는 모델 선택의 시작점일 뿐이며, 실제 업무에서는 failure mode, 비용, 복구 가능성, auditability가 더 중요할 수 있습니다.
- (2026-11-22 추가) Anthropic이 "Building Strong Safety Evaluations"(2026-11-13, 원문 확인)에서 안전성 평가에 심리학 재현성 위기 이후 개혁(사전등록, grader 보정, 불확실성 보고)을 적용하자는 방법론을 제안했습니다. 핵심 권고는 데이터를 보기 전에 구성개념(construct)·지표·비교를 사전등록할 것, grader를 human label로 검증하고 grader 간 합치도를 human-human 합치도와 비교할 것, 결과를 신뢰구간으로 보고하고 다중비교를 보정할 것입니다. 아래 Evaluation Questions의 "결과가 재현 가능하고 감사 가능한가?"에 구체적인 체크리스트를 더합니다. 자사 안전성 평가 관행을 설명·옹호하는 성격의 글이라는 점은 감안해야 합니다. (sources/2026-11/2026-11-16.md)
- (2026-12-27 추가) Anthropic "Sharing our current approach to aligning Claude"(2026-12-21, 원문 확인)가 평가 방법론의 한계를 자체적으로 명시했습니다: "평가는 노골적이고 흔한 오작동은 잘 잡지만 미묘하거나 드문 실패는 못 잡는다", "모델이 테스트 상황을 더 잘 인식해 평가 설계가 점점 어려워진다"는 두 한계입니다. Open Questions의 "benchmark saturation이 심해질수록 개인 스터디에서는 어떤 평가 기준을 써야 하나"에 구체적 근거를 더합니다. "확실하지 않으면 명시한다"는 이 저장소의 원칙과도 결이 맞는 태도입니다. (sources/2026-12/2026-12-22.md)

## Benchmarks To Track

- SWE-bench Verified: 실제 GitHub issue 해결 능력을 보는 coding benchmark입니다.
- Terminal-Bench: terminal 환경에서 command-line workflow를 수행하는 agent benchmark입니다. 최신 버전은 4.0(GitHub 릴리스 태그 기준 2026-08-26 발행, confidence: high). 자세한 경위는 Open Questions 참고.
- METR Time Horizon: AI agent가 어느 정도 길이의 소프트웨어 작업을 성공적으로 수행하는지 측정합니다.
- OSWorld / OSWorld-Verified: 컴퓨터 사용과 GUI workflow 수행력을 보는 평가입니다.
- BrowseComp: agentic search와 정보 탐색 성능을 보는 평가입니다.
- Clinical workflow evals: prospective trial, post-deployment monitoring, real-world task 기반 평가가 중요합니다.
- (2026-12-27 추가) Scale AI "AI4Sci-Bench"(최신 병합 커밋 2026-12-18, GitHub README 원문 확인, 발행일 unknown): end-to-end 과학 연구 워크플로 벤치마크. 10개 이상 대학·연구소와 공동 구축했고, 에이전트가 원시 데이터만 받고 방법론 힌트 없이 과제당 1.5~8시간 혼자 작업해 전문가가 수용할 결과물을 제출해야 합니다. 전체 100개 과제 중 72개 공개(T1 정답 known 18·T2 전문가 워크플로 26·T3 open problem 28), 분야는 생명과학 27·화학재료 19·임상인구보건 9 등입니다. 리더보드 모델별 점수는 2차 출처의 "GPT-6.2 Astra 24.3% 1위" 보도가 이 저장소가 반복 플래그해온 환각 의심 명명 패턴과 일치하고 원문 README의 모델명 표기와도 달라 기록하지 않았습니다. Open Questions의 "benchmark saturation" 질문에 "과제당 수 시간짜리 open-ended 평가"라는 새로운 설계 축을 더합니다. (sources/2026-12/2026-12-24.md)

## Evaluation Questions

- 이 benchmark는 실제 업무와 얼마나 닮았는가?
- 모델이 실패할 때 실패를 감지할 수 있는가?
- 같은 비용으로 retry와 human review를 포함하면 어떤 모델이 나은가?
- 평가 대상이 model 자체인가, agent harness인가, 전체 workflow인가?
- 결과가 재현 가능하고 감사 가능한가?

## Sources

- [Terminal-Bench 2.0](../sources/2026-07/2026-07-09.md#terminal-bench-20)
- [METR Frontier Risk Report](../sources/2026-07/2026-07-09.md#metr-frontier-risk-report-february-to-march-2026)
- [Stanford AI Index 2026](../sources/2026-07/2026-07-09.md#the-2026-ai-index-report)
- [State of Clinical AI Report 2026](../sources/2026-07/2026-07-09.md#state-of-clinical-ai-report-2026)
- [Anthropic, "Building Strong Safety Evaluations"](../sources/2026-11/2026-11-16.md#anthropic-building-strong-safety-evaluations-공개--심리학-재현성-위기식-개혁을-안전성-평가에-적용하자는-방법론-제안)
- [Anthropic, "Sharing our current approach to aligning Claude"](../sources/2026-12/2026-12-22.md)
- [Scale AI, "AI4Sci-Bench"](../sources/2026-12/2026-12-24.md)

## Open Questions

- 개인 스터디에서 매달 고정으로 확인할 benchmark는 무엇으로 제한할 것인가?
- 임상 데이터/EDC 업무에 맞는 작은 내부 benchmark를 만들 수 있는가?
- benchmark saturation 이후에는 어떤 qualitative evidence를 함께 기록해야 하는가?
- (2026-09-06 확인 필요) Terminal-Bench가 3.0(2026-08-24, 태스크셋 개편)에 이어 4.0(2026-08-27, 자원 보정 위주 유지보수 릴리스)까지 나왔다는 보도가 있으나 둘 다 원문 미확인(confidence: low)입니다. 원문이 확인되면 Benchmarks To Track의 Terminal-Bench 버전 표기를 갱신할 후보입니다. (sources/2026-08/2026-08-31.md, sources/2026-09/2026-09-03.md)
  - (2026-09-14 해소) GitHub 릴리스 페이지(harbor-framework/terminal-bench)를 직접 열어 확인한 결과, v4.0.0의 공식 발행 시각은 2026-08-26 04:48 UTC이며 task 8개 제거·19개 수정을 포함한 태스크셋 개편입니다(confidence: high, 직접 확인). 2026-09-09/11 로그에서 반복 지적된 tbench.ai 블로그 보도(2026-09-01~02)와의 날짜 불일치는, canonical 발행일을 GitHub 릴리스 태그 기준 2026-08-26으로 보는 것으로 해소합니다. tbench.ai 블로그 글은 태그 발행보다 늦게 나온 announcement로 추정됩니다. (https://github.com/harbor-framework/terminal-bench/releases/tag/v4.0.0)
- (2026-09-27 확인 필요) 태스크셋 발행일 문제와는 별개로, 리더보드 집계 자체의 신뢰도 문제가 이번 주 반복됐습니다: SWE-bench Pro는 집계 기관마다 같은 모델이 81%대와 47%대로 동시에 보고되고(09-23), Terminal-Bench 4.0도 출처마다 58.2%/61.62%/55.8%/57.7%로 엇갈려(09-25) 어느 쪽도 신뢰할 수 있는 단일 수치로 기록하지 못했습니다. 별도로, OpenAI의 "Separating signal from noise in coding evaluations"(2026-07-08, 확장 창 밖이라 미기록)는 SWE-bench Pro task의 약 30%가 결함이 있다는 감사 결과를 담고 있어(09-21 로그에서 확인) 이 벤치마크의 신뢰도 자체에 의문을 제기합니다. 모두 원문 미확인(confidence: low)이거나 원문 자체가 서로 모순돼 이번 주 topic 문서에 반영하지 못했습니다. 원문이 확인되면 Benchmarks To Track의 SWE-bench Pro/Terminal-Bench 항목에 "집계 기관별 수치 불일치 주의"를 명시할 근거입니다. (sources/2026-09/2026-09-21.md, sources/2026-09/2026-09-23.md, sources/2026-09/2026-09-25.md)
