---
title: "LLM Pipeline (전처리·후처리)"
topic: llm-pipeline
last_reviewed: 2026-12-20
---

# LLM Pipeline — 전처리와 후처리

LLM 호출 하나를 실제로 성립시키는 입력·출력 처리 파이프라인에 대한 누적 정리입니다. "요청을 모델 입력으로 바꾸는 과정(전처리)"과 "모델 출력을 쓸 수 있는 결과로 바꾸는 과정(후처리)"을 다룹니다. 각 과정은 다시 애플리케이션(오케스트레이션) 레벨과 모델 내부 레벨로 나눠 봅니다.

이 주제는 원래 [agents](../agents/agents.md) 아래에 있었지만, 토큰화·샘플링·임베딩 같은 모델 내부 처리와 컨텍스트 조립·가드레일 같은 애플리케이션 처리는 에이전트뿐 아니라 챗, RAG, 배치 추론 등 모든 LLM 사용에 공통되는 기반 주제라 별도 주제로 분리했습니다. 에이전트는 이 파이프라인을 목표 달성까지 매 스텝 반복 실행하는 특수한 경우입니다.

## Current View

- 모델 성능이 서로 비슷해질수록 실제 품질 차이는 "무엇을 컨텍스트에 넣는가(전처리)"와 "출력을 얼마나 견고하게 파싱·검증하는가(후처리)"에서 갈립니다.
- 전처리·후처리는 특정 프레임워크의 기능이 아니라 LLM 애플리케이션 아키텍처의 뼈대입니다. 대부분의 실패(환각, 형식 깨짐, prompt injection, 비용 폭증)는 이 두 경계에서 발생합니다.
- 앞단(애플리케이션 레벨)은 개발자가 직접 설계·통제하는 영역이고, 뒷단(모델 내부 레벨)은 모델·서빙 스택이 담당하지만 비용·한계·품질에 직접 영향을 줍니다.

## 세부 노트

- [전처리 (Preprocessing)](preprocessing.md): 입력 수집·프롬프트 구성·컨텍스트 조립·RAG·예산 관리·가드레일(애플리케이션) + 채팅 템플릿·토큰화·임베딩·위치 인코딩(모델 내부).
- [후처리 (Postprocessing)](postprocessing.md): 로짓 가공·샘플링·디코딩·정지·디토큰화·스트리밍(모델 내부) + 파싱·구조화 검증·도구 라우팅·출력 가드레일·종료 판정(애플리케이션).

## 전체 파이프라인 한눈에

```text
요청 (사용자 입력 + 맥락)
   │
   │  [전처리 — 애플리케이션 레벨]
   ├─ 입력 수집·정규화
   ├─ 프롬프트 구성 (system · 도구 schema · few-shot)
   ├─ 컨텍스트 조립 + RAG + 메모리
   ├─ 컨텍스트 예산 관리 (truncation · 압축)
   ├─ 입력 가드레일 (injection · PII)
   └─ 직렬화 · 캐싱
        │
        │  [전처리 — 모델 내부 레벨]
        └─ 채팅 템플릿 → 토큰화 → 임베딩 → 위치 인코딩
             │
             ▼
      ┌───────────────┐
      │   LLM 추론    │
      └───────────────┘
             │
        ┌────┘  [후처리 — 모델 내부 레벨]
        └─ 로짓 가공 → 샘플링 → 디코딩 루프 → 정지 → 디토큰화 → 스트리밍
        │
        │  [후처리 — 애플리케이션 레벨]
        ├─ 파싱·추출 (tool call 분리)
        ├─ 구조화 출력 검증
        ├─ 도구 라우팅·실행
        ├─ 출력 가드레일
        └─ 포매팅 · 로깅 · 종료 판정
   │
   ▼
결과  (에이전트면: 관찰 → 다음 스텝의 전처리로 되돌아감)
```

## 관련

- [Agent Loop](../agents/agent-loop.md): 이 파이프라인을 목표 달성까지 반복 실행하는 제어 구조. 이번 스텝의 후처리 결과(관찰)가 다음 스텝의 전처리 입력이 됩니다.
- [Agents 허브](../agents/agents.md): 에이전트 주제의 현재 판단과 목차.
- [Models](../models.md): 이 파이프라인이 감싸는 모델 자체의 특성(context 길이, reasoning effort, tool use).

## Notable Integrations

- (2026-10-11 추가) LangChain이 `langchain-openai`에 OpenAI Decisions API 베타 래퍼를 추가했습니다(2026-10-08 PR 병합, 원문 확인, confidence: medium — Decisions API 자체의 1차 발표는 검증하지 않음). `OpenAIAutoModeMiddleware`(도구 호출이 위험한지 판단해 거부 시 차단)와 `OpenAIModelRouterMiddleware`(선택지별로 다른 모델에 라우팅)를 프레임워크 미들웨어로 표준화한 사례로, "도구 호출 위험 판단"과 "출력 가드레일"([후처리](postprocessing.md) 참고)이 벤더(OpenAI) API에서 프레임워크(LangChain) 미들웨어로 내려오는 흐름을 보여줍니다. 베타 단계라 실제 안정성·오탐율은 다음 로그에서 더 볼 필요가 있습니다. (sources/2026-10/2026-10-09.md)
- (2026-11-29 추가) LangChain이 코어가 아닌 파트너/통합 패키지 10종(langchain-text-splitters, langchain-huggingface, langchain-qdrant 등)을 한꺼번에 릴리스하며(2026-11-23, 원문 확인) Core에 `reasoning_effort`를 표준 chat model 파라미터로 추가했습니다. 추론 강도 조절이 벤더별 개별 옵션이 아니라 프레임워크 공통 파라미터로 표준화되는 사례로, [후처리](postprocessing.md)가 다루는 "모델 내부 레벨" 설정이 애플리케이션 레벨 API로 한 단계 더 끌어올려지는 흐름입니다. 같은 릴리스에서 EOL된 Python 3.10 지원 제거와 `pygments>=2.20.0`(CVE-2026-4539) 보안 패치도 함께 적용됐습니다. (sources/2026-11/2026-11-24.md)
- (2026-12-06 추가) LiteLLM 메인라인이 구조화 출력 정합성을 두 patch에 걸쳐 보강했습니다. v1.112.0(2026-12-01, 원문 확인)이 stable로 확정되며 GPT Converse가 `text.format.strict`도 함께 전송하고 GovCloud Claude가 Bedrock 네이티브 구조화 출력을 쓰도록 바꾸고 Gemini 스키마의 `const` 필드 누락 버그를 고쳤으며, 통합 벡터 스토어 검색에 YAML 기반 fallback과 네이티브 passthrough failover를 추가했습니다. v1.112.1(2026-12-02, 원문 확인)은 MCP OAuth 토큰이 동시에 갱신되거나 provider 장애 상황에서 요청이 멈추던(hang) 버그를 고쳤습니다. 별도 LTS 브랜치 v1.108.24(2026-12-03, 원문 확인)는 Claude 5 계열에서 `reasoning_effort: "none"`을 보내도 실제로는 thinking이 꺼지지 않으면서 과금만 되던 버그를 고쳤습니다 — [후처리](postprocessing.md)의 구조화 출력 검증과는 별개로, **전처리에서 지정한 설정이 모델 내부에 실제로 반영되는지 자체가 숨은 비용 요인**이 될 수 있음을 보여주는 사례입니다. 같은 날 LangChain core 1.9.0(원문 확인)은 모델 프로필에 prompt-cache 정책을 노출하는 기능을 추가해, [전처리](preprocessing.md)의 캐싱 준비(prefix caching) 설정이 프레임워크 표준 API로 한 단계 더 내려오는 흐름을 더합니다. (sources/2026-12/2026-12-02.md#litellm-v11120--구조화-출력-정합성-개선-통합-벡터-스토어-검색-fallbackfailover-추가, sources/2026-12/2026-12-03.md#litellm-v11121--mcp-oauth-토큰-갱신-경쟁-상태hang-수정, sources/2026-12/2026-12-04.md#litellm-v110824-lts--reasoning_effort-claude-5-과금-버그-수정-bedrock-converse-null-스키마-버그-수정, sources/2026-12/2026-12-04.md#langchain-core-190--basemessage-기본-id-부여-모델-프로필에-prompt-cache-정책-노출)
- (2026-12-13 추가) LiteLLM 메인라인이 v1.112.2(12-07)→v1.112.3(12-07)→v1.113.0(12-08)→v1.113.1(12-09)로, LTS가 v1.108.25→v1.108.29(12-07~12-09)로, 메인터넌스 브랜치 v1.112.4(12-10)까지 거의 매일 패치됐습니다. v1.113.0(원문 확인)에서 Rust 기반 게이트웨이가 config 파일+DB 설정으로 부팅해 spend log 기록·rate limit 강제·`/v1/messages` 네이티브 가격 계산을 지원하도록 확장되고, Presidio 가드레일이 tool call 내 PII도 마스킹하도록 바뀌었습니다(breaking) — [후처리](postprocessing.md)의 출력 가드레일이 도구 호출 인자까지 범위를 넓히는 사례입니다. v1.108.27(원문 확인)은 Anthropic 스트리밍 구조화 출력에서 숫자가 `Infinity`로 바뀌던 버그를 고쳐, [후처리](postprocessing.md)의 구조화 출력 검증이 왜 프레임워크 기능이 아니라 아키텍처의 뼈대로 다뤄져야 하는지를 보여주는 구체 사례를 더합니다. LangChain도 core 1.9.1(12-07)→1.9.4(12-10), langchain 1.5.3(12-09)→1.6.0(12-10)으로 이어지며, 1.6.0(원문 확인)에서 클라이언트 측 `ToolSearchMiddleware`(사용자별 검색, 임베딩 기반 retriever·네이티브 tool search 모드 지원)를 추가했습니다 — [전처리](preprocessing.md)의 "컨텍스트 조립·예산 관리"(도구 목록을 전체 주입하는 대신 검색으로 좁히는 방식)를 프레임워크 기본 미들웨어로 구현한 사례입니다. (sources/2026-12/2026-12-07.md, sources/2026-12/2026-12-08.md, sources/2026-12/2026-12-09.md, sources/2026-12/2026-12-10.md, sources/2026-12/2026-12-11.md)
- (2026-12-20 추가) LiteLLM 메인라인이 v1.113.2(12-11)→v1.113.4(12-13)로, 유지보수 v1.112.5→v1.112.6, LTS 1.108.30→1.108.31로 이어지며 spend ledger(비용 집계) 전달을 파드 1개에서만 실행하도록 바꾸고(opt-out 가능) FIPS 모드가 설정값이 아니라 빌드 자체를 따르도록 강화했습니다(v1.113.4, 원문 확인) — 비용 집계·규정 준수 경계가 계속 보강되는 사례입니다. 다만 이 조사 과정에서 서브에이전트 하나가 존재하지 않는 breaking change("orjson을 meteorjson으로 교체")를 사실처럼 보고했다가 원문 재확인으로 걸러진 일이 있었습니다 — 통합 레이어 업그레이드를 추적하는 자동 조사 자체도 환각 오류를 낼 수 있다는 점을 보여줍니다. 같은 주 langchain-openai 1.8.10(12-14, 원문 확인)은 `OpenAIPromptCachingMiddleware`를 추가해 콜백으로 모델 호출마다 prompt cache key를 지정할 수 있게 했습니다(라우팅/fallback 로직 이후에 등록해야 실제 선택된 모델을 콜백이 볼 수 있음) — [전처리](preprocessing.md)의 캐싱 설계가 프로바이더 간 제어로 한 단계 더 세분화된 사례입니다. (sources/2026-12/2026-12-14.md, sources/2026-12/2026-12-15.md)

## Open Questions

- 전처리에서 컨텍스트 예산을 truncation/요약/RAG 중 무엇으로 관리하는 것이 작업별로 유리한가?
- 후처리의 구조화 출력 보장을 constrained decoding(모델 내부)과 검증-재시도(애플리케이션) 중 어디에서 처리하는 것이 견고한가?
- 입력·출력 가드레일을 별도 모델로 둘 때와 같은 모델에 통합할 때의 비용·신뢰성 trade-off는?
