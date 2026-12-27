---
title: "Infra / Cost"
topic: infra-cost
last_reviewed: 2026-12-27
---

# Infra / Cost

추론 비용, 가격 정책, 서빙 최적화, 하드웨어와 관련된 누적 정리입니다.
`CURRENT.md` Snapshot이 "비용 효율 경쟁"을 핵심 흐름으로 보고 있어 별도 주제로 분리했습니다.

## Current View

- 아직 자료가 쌓이지 않았습니다. 이 축은 2026-08-24에 수집 대상으로 추가했습니다.
- (2026-08-30 갱신) 첫 원문 확인 자료가 들어왔습니다: 오픈소스 서빙 엔진(vLLM)이 최신 open-weight 모델(Kimi-K3, DeepSeek V4)용 최적화를 계속 추가하며, 모델 가격 인하·전용 추론 칩과 나란히 "서빙 소프트웨어" 축에서도 비용 효율 경쟁이 진행 중입니다. (sources/2026-08/2026-08-27.md)
- (2026-09-20 갱신) 위 흐름이 이어집니다. vLLM v0.29.0은 Model Runner V2를 모든 모델의 기본값으로 승격하고 CUDA graph 메모리 프로파일링으로 KV cache 크기를 자동 산정하며, 특정 아키텍처의 decode 커널에 deterministic matmul을 적용해 약 3배 성능 향상을 보고합니다. 서빙 엔진 자체의 개선이 벤더 가격 인하 못지않게 실제 운영 비용에 직접 영향을 준다는 판단을 뒷받침합니다. (sources/2026-09/2026-09-14.md)
- (2026-09-27 갱신) 벤더 가격 인하 축에서 새 사례가 나왔습니다. Anthropic Claude Opus 5.5(2026-09-22, 원문 확인)는 Opus 5 대비 약 40% 낮은 비용(입력 $4/출력 $20, 캐시 읽기 $0.20 per Mtok, 60% 인하)에 유사 성능을 제공한다고 밝혔습니다. Snapshot의 "비용 효율 경쟁"이 flagship 모델 라인에서도 계속되고 있다는 근거입니다. (sources/2026-09/2026-09-23.md)
- (2026-10-04 갱신) Anthropic·Barclays의 전사 확산 계약(2026-10-01, 원문 확인)은 Colleague Knowledge Assistant 1.6만명 이상 사용·검색 100만 건+, Global Markets 일일 이메일 12만 건 처리 같은 사용 규모 수치를 공개했지만, 구체적인 비용 절감액이나 절감 시간 수치는 포함하지 않았습니다. Evaluation Questions의 "같은 작업을 같은 품질로 끝내는 데 드는 총비용은 얼마인가"에 대해, 벤더 발표가 사용 규모는 보여주면서도 ROI 수치는 비워두는 패턴이 반복되고 있다는 점을 보여줍니다. (sources/2026-10/2026-10-02.md)
- (2026-10-11 갱신) vLLM v0.31.0(2026-10-05 태그, 원문 확인)이 `vllm preload`(양자화 가중치를 GPU 메모리에 유지하는 캐시 데몬으로 엔진 재시작 로딩 시간 절감)와 실험적 CRIU 기반 엔진 스냅샷(`vllm snapshot create/restore`)을 추가했습니다. DeepSeek-V4.1-Flash용 FlashMLA 어텐션 기본화, Model Runner V2의 드래프트 모델 기반 투기적 디코딩 지원도 포함됩니다. 재시작 가속·투기적 디코딩 모두 "서빙 소프트웨어 자체가 비용 효율에 직접 영향을 준다"는 이 축의 기존 판단을 잇는 사례입니다. (sources/2026-10/2026-10-09.md)
- (2026-10-18 갱신) Claude Opus 5.5의 Fast mode가 research preview를 벗어나 정식 출시(GA)됐습니다(2026-10-15, 원문 확인). 더 이상 접근 신청이나 베타 헤더가 필요 없고, 모든 사용량 tier에 기본 rate limit이 생겼습니다(Microsoft Foundry 경로도 포함). Claude Opus 5·Opus 4.8의 Fast mode는 여전히 research preview로 남습니다. Evaluation Questions의 "reasoning effort와 context 길이를 조절할 때 비용 대비 품질 곡선" 실험이 비용·속도를 함께 고려하는 실무 단계로 넘어가고 있다는 신호입니다. (sources/2026-10/2026-10-16.md#claude-developer-platform-릴리스-노트2026-10-15--claude-opus-55-fast-mode-정식-출시베타-해제-compliance-api에-사용자별-커스텀-지침-조회-기능-추가)
- (2026-10-25 갱신) vLLM v0.32.0(2026-10-18, 원문 확인)이 breaking change 중심으로 공개됐습니다. Python 3.10 지원 종료, 기본 CORS origin을 `*`에서 none으로 제한, cascade attention 제거와 함께 신규 구조화 디코딩 엔드포인트(`POST /v1/systemone`), 저정밀 KV cache 확대(NVFP4), Model Runner V2의 GPU n-gram speculator·Elastic EP가 추가됐습니다. v0.30.0(9/22)→v0.31.0(10/5)→v0.32.0(10/18)으로 월 단위 cadence가 이어지고 있어, Evaluation Questions의 "harness 설계가 비용을 좌우하는가" 질문에서 서빙 엔진의 업그레이드 추적 비용 자체가 과소평가되기 쉽다는 관찰을 더합니다. (sources/2026-10/2026-10-23.md#vllm-v0320-공개--python-310-지원-종료-cors-기본값-변경-model-runner-v2-확장)
- (2026-11-08 갱신) vLLM v0.33.0(태그 v0.33.0rc3, 2026-11-02, 원문 확인)이 CUDA 13.0 단일화(CUDA 12.9 wheel·이미지 지원 종료)와 ROCm 10.0 기본 이미지 전환, Medusa·MLP speculator·레거시 Ray compiled-graph executor 제거를 포함한 breaking change 다수와 함께 공개됐습니다. 이틀 뒤 llama.cpp v0.9.0(2026-11-04, 원문 확인)도 OCP FP8 E4M3 텐서 타입 지원과 ggml v0.29.0 기반 NCCL 멀티노드 텐서 병렬화를 추가해, 두 주요 서빙 스택이 같은 주에 나란히 하드웨어 활용 범위를 넓히면서도 자체 호스팅 쪽에 드라이버·의존성 업그레이드 부담을 지웠습니다. "서빙 소프트웨어 업그레이드 추적 비용이 과소평가되기 쉽다"는 위 관찰을 한 번 더 뒷받침합니다. (sources/2026-11/2026-11-03.md, sources/2026-11/2026-11-05.md)
- (2026-11-22 갱신) llama.cpp v1.0.0(2026-11-13, 원문 확인)이 semantic versioning 체제로 major 버전을 전환하며 deprecated 함수 35개 제거 등 breaking change 다수, FP8 KV 캐시, MoE 전문가 host memory 캐시를 추가했습니다. vLLM도 v0.34.0(2026-11-16, 원문 확인)에서 KV 캐시 기본값을 워밍업 후 실제 남은 메모리 기준으로 확장하고 Model Runner V1을 제거해 V2를 유일한 GPU 러너로 전환했습니다(기본 block size 16→64 등 breaking change 포함). vLLM v0.34.0은 2026-11-17 로그가 "release 본문이 비어 있다"는 이유로 제외했던 판단을 2026-11-18 로그가 같은 페이지를 다시 열어 정정한 사례이기도 합니다. 두 서빙 엔진이 나란히 major 전환점을 지나간다는 점에서, "서빙 소프트웨어 업그레이드 추적 비용이 과소평가되기 쉽다"는 기존 판단을 다시 뒷받침합니다. (sources/2026-11/2026-11-18.md)
- (2026-12-13 갱신) 서빙 엔진 축에 세 번째 사례가 들어왔습니다. SGLang이 v1.0.0(2026-12-04, 원문 확인)으로 0.5 시리즈를 정리하고 1.x 라인을 시작했습니다 — deprecated 설정은 조용히 보정되지 않고 startup 실패/4xx 에러로 처리되고, `sgl-router` 0.1.0이 `sgl-model-gateway`를 대체했으며, GB300에서 DeepSeek-V4.1-Flash PD serving 처리량이 최대 59% 향상됐다고(벤더 자체 보고) 밝혔습니다. "1.0은 1.x 라인을 시작하지만 호환성 정책 문서는 아직 없다"는 점은 vLLM·llama.cpp에 이어 세 번째 서빙 엔진에서도 "업그레이드 추적 비용이 과소평가되기 쉽다"는 기존 판단을 다시 뒷받침합니다. vLLM도 v0.35.0(2026-12-08, 원문 확인)에서 GB300/MI300X/Blackwell 처리량 최적화(GLM-5.3-Flash GB300 +27%, DeepSeek-V4.1-Flash MI300X 디코드 약 2.16배 등, 모두 벤더 자체 보고)와 Kimi K3.1 Pro 등 day-0 모델 지원을 추가하면서, Mamba1 모델·`lm-format-enforcer` 백엔드·일부 레거시 모델/플래그를 제거하는 breaking change도 함께 냈습니다. (sources/2026-12/2026-12-07.md, sources/2026-12/2026-12-09.md)
- (2026-12-13 갱신) Anthropic API에서 Claude Sonnet 4.5·Opus 4.8 Fast mode가 완전히 retire됐습니다(2026-11-30, 원문 확인 — 확장 창 자료). `claude-sonnet-4-5`/`claude-sonnet-4-5-20250929` 요청은 에러를 반환하고, Opus 4.8에 `speed: "fast"`를 요청해도 에러가 납니다. Fast mode를 쓰던 Managed Agents는 새 버전 생성이 필요합니다. Watch Items의 "frontier 모델 가격 인하와 tier 재편"이 이번에는 구형 tier의 완전 폐쇄(breaking change)로 구체화된 사례이며, 하위 호환을 위한 LangChain 쪽 교체 처리(`topics/llm-pipeline/llm-pipeline.md` 참고)로 통합 레이어까지 전파됐습니다. (sources/2026-12/2026-12-07.md)
- (2026-12-20 갱신) llama.cpp v1.2.0(2026-12-16, 원문 확인)이 MoE 캐시 최적화(decode 시 prefill scratch space 재사용, pinned host experts)와 `llama-server` service mode를 추가해, vLLM·SGLang이 이번 주 정체된 사이 서빙 소프트웨어 자체가 비용 효율에 직접 영향을 준다는 기존 판단을 뒷받침하는 가장 눈에 띄는 사례가 됐습니다. (sources/2026-12/2026-12-17.md)
- (2026-12-27 갱신) SGLang v1.0.1(2026-12-22, 원문 확인)이 `--quantization nvfp4_online` 옵션으로 BF16/FP8 체크포인트를 변환 없이 NVFP4로 바로 서빙할 수 있게 했습니다(Qwen3.6-27B 기준 B300 1장에서 디코딩 속도 약 1.8배, 메모리 사용량 51GB→19GB 감소, SGLang 자체 발표치). DeepSeek-V4.1-Flash prefill이 AMD MI355X에서 128K 토큰 프롬프트 기준 약 2배 빨라졌고, CUDA 13.4 + PyTorch 2.15로 전환하며 NVIDIA용 이미지 하나로 Blackwell·Rubin을 모두 지원합니다. 변환 없이 메모리를 1/3 이하로 줄이는 온라인 양자화는 "모델 지능보다 harness/workflow(서빙 스택)가 성능·비용 차이를 만든다"는 Snapshot 판단에 구체적 데이터포인트를 더합니다. (sources/2026-12/2026-12-23.md)

## Notable Systems

- vLLM v0.28.0 (2026-08-26 태그): Kimi-K3용 Decode Context Parallel·fused FlashKDA 커널·shared-expert 메모리 절감, DeepSeek V4용 end-to-end Sparse MLA, Model Runner V2의 E/P/D disaggregation·weight offloading. 원문(GitHub 릴리스 페이지)을 직접 확인했습니다. (sources/2026-08/2026-08-27.md)
- vLLM v0.29.0 (2026-09-09 태그): Model Runner V2 기본화, CUDA graph 메모리 프로파일링 기반 KV cache 자동 산정, batch-sharded sampling으로 스텝당 logits 메모리를 텐서 병렬(TP) 비율의 1/TP로 절감, 일부 아키텍처 decode 커널에 deterministic matmul 적용으로 약 3배 성능 향상. Model Runner V1은 deprecated 상태로 v0.32에서 제거 예정입니다. 원문(GitHub 릴리스 페이지)을 직접 확인했습니다. (sources/2026-09/2026-09-14.md)
- llama.cpp v0.4.1 (2026-09-14 태그): Maple 20B-A1B·Tencent Hy 4·Spark2.5 모델 지원 추가, 내부 ggml 라이브러리를 v0.24.0으로 갱신, 구조화된 JSONL 로깅과 서버 자식 프로세스 관리 개선. 원문(GitHub 릴리스 페이지)을 직접 확인했습니다. (sources/2026-09/2026-09-15.md)
- vLLM v0.31.0 (2026-10-05 태그): `vllm preload` 캐시 데몬, 실험적 CRIU 엔진 스냅샷, DeepSeek-V4.1-Flash용 FlashMLA 어텐션 기본화, Model Runner V2의 드래프트 모델 투기적 디코딩(LiLiCorr 드래프터, Gemma4용 DSpark 적응형 검증). 717개 커밋·307명 기여자 참여. 원문(GitHub 릴리스 페이지)을 직접 확인했습니다. (sources/2026-10/2026-10-09.md)
- vLLM v0.32.0 (2026-10-18 태그): Python 3.10 지원 종료·CORS 기본값(`*`→none)·cascade attention 제거 등 breaking change, 신규 구조화 디코딩 엔드포인트 `POST /v1/systemone`, NVFP4 저정밀 KV cache, Model Runner V2의 GPU n-gram speculator·Elastic EP. 814개 커밋·363명 기여자 참여. 원문(GitHub 릴리스 페이지)을 직접 확인했습니다. (sources/2026-10/2026-10-23.md)
- vLLM v0.33.0 (태그 v0.33.0rc3, 2026-11-02): CUDA 13.0 단일화, ROCm 10.0 기본 전환, Medusa·MLP speculator·레거시 Ray compiled-graph executor 제거, `/v1/decisions` 엔드포인트, late chunking 기반 token embedding, NIXL 1.5+ 요구. 927개 커밋·389명 기여자(122명 신규) 참여. 원문(GitHub 릴리스 페이지)을 직접 확인했습니다. (sources/2026-11/2026-11-03.md)
- llama.cpp v0.9.0 (2026-11-04 태그): OCP FP8 E4M3 텐서 타입 지원, `flash_attn_ext_rows` op로 멀티시퀀스 KV 캐시 성능 개선, ggml v0.29.0 갱신(NCCL 기반 멀티노드 텐서 병렬화), Mistral Large 4·Gemma 4 등 신규 모델 지원. 이전 named 릴리스는 v0.8.0. 원문(GitHub 릴리스 페이지)을 직접 확인했습니다. (sources/2026-11/2026-11-05.md)
- llama.cpp v1.0.0 (2026-11-13 태그): semantic versioning 체제로 major 버전 전환, deprecated 함수 35개·`llama_set_warmup`·`defrag_thold` 제거, FP8 KV 캐시, MoE 전문가 host memory 캐시, Kimi-K3.1-Pro 등 신규 모델 지원. 원문(GitHub 릴리스 페이지)을 직접 확인했습니다. (sources/2026-11/2026-11-18.md)
- vLLM v0.34.0 (2026-11-16 태그): KV 캐시 기본값이 워밍업 후 실제 남은 메모리 기준으로 확장, Model Runner V1 제거(V2 단독 GPU 러너로 전환), 기본 block size 16→64·ROCm 7.2 이미지 제공 중단 등 breaking change. 1,061 커밋·기여자 412명(신규 120명) 참여. 원문(GitHub 릴리스 페이지)을 직접 확인했습니다. (sources/2026-11/2026-11-18.md)
- SGLang v1.0.0 (2026-12-04 태그): 0.5 시리즈 정리, 1.x 라인 시작, deprecated 설정 제거(startup 실패/4xx로 처리), `sgl-router` 0.1.0, 실험적 Rust frontend server, GB300 DeepSeek-V4.1-Flash PD serving 처리량 최대 59% 향상(벤더 자체 보고), Kimi-K3.1-Pro 등 신규 모델 12종 지원. 원문(GitHub 릴리스 페이지)을 직접 확인했습니다. (sources/2026-12/2026-12-07.md)
- vLLM v0.35.0 (2026-12-08 태그): GB300/MI300X/Blackwell 처리량 최적화(모두 벤더 자체 보고 수치), Kimi K3.1 Pro 등 day-0 모델 지원, Mamba1·`lm-format-enforcer`·일부 레거시 모델/플래그 제거(breaking), Docker 기본 Python 3.14·CUDA 13.2.1 상향. 원문(GitHub 릴리스 페이지)을 직접 확인했습니다. (sources/2026-12/2026-12-09.md)
- llama.cpp v1.2.0 (2026-12-16 태그): MoE 캐시가 작은 배치에서 그래프 내 조회/채움을 수행하고 decode 시 prefill scratch space를 캐시로 재사용, pinned host experts(`-lm auto`) 지원. `llama-server`에 service mode(소켓 제어 엔드포인트, `/service/*` 라우트) 추가, ggml v1.3.0(PTQ1_0 ternary quantization, Metal/Vulkan 네이티브 FP8, Vulkan 온디맨드 셰이더 컴파일, RPC 프로토콜 v12). 원문(GitHub 릴리스 페이지)을 직접 확인했습니다. (sources/2026-12/2026-12-17.md)
- SGLang v1.0.1 (2026-12-22 태그): `--quantization nvfp4_online` 온라인 양자화, DeepSeek-V4.1-Flash AMD MI355X prefill 약 2배 가속, GLM-5.3 8×B200 처리량 11~19% 향상(모두 벤더 자체 보고), CUDA 13.4 + PyTorch 2.15 전환과 Blackwell·Rubin 통합 NVIDIA 이미지, `sglang serve <model>`(alpha) 하드웨어 자동 감지. 2,256개 PR·485명 기여자 참여. 원문(GitHub 릴리스 페이지)을 직접 확인했습니다. (sources/2026-12/2026-12-23.md)

## Watch Items

- frontier 모델 가격 인하와 tier 재편 (flagship / balanced / fast).
- prompt caching, batch API, context 압축 등 비용 절감 기능.
- 추론 최적화: speculative decoding, quantization, KV cache, serving 스택.
- GPU/가속기 공급과 가격, 클라우드 리전별 가용성.
- self-host vs API의 손익분기, open-weight 모델의 실제 운영 비용.

## Evaluation Questions

- 같은 작업을 같은 품질로 끝내는 데 드는 총비용은 얼마인가? (retry와 human review 포함)
- 가격 인하가 실제 사용 패턴을 바꾸는 임계점은 어디인가?
- reasoning effort와 context 길이를 조절할 때 비용 대비 품질 곡선은 어떤 모양인가?

## Sources

- [vLLM v0.28.0 릴리스](../sources/2026-08/2026-08-27.md#vllm-v0280-릴리스-kimi-k3deepseek-v4-최적화-model-runner-v2-성숙)
- [vLLM v0.29.0 릴리스](../sources/2026-09/2026-09-14.md#vllm-v0290-릴리스--model-runner-v2-기본화-deterministic-matmul로-decode-커널-약-3배-성능-향상)
- [llama.cpp v0.4.1 릴리스](../sources/2026-09/2026-09-15.md#ggml-org-llamacpp-v041-릴리스--maple-20b-a1b·tencent-hy-4·spark25-모델-지원-ggml-v0240으로-갱신)
- [Claude Opus 5.5](../sources/2026-09/2026-09-23.md#anthropic-claude-opus-55-공개--fable-51급-성능을-opus-5-대비-40-낮은-비용에)
- [Anthropic·Barclays 전사 확산 계약](../sources/2026-10/2026-10-02.md#anthropicbarclays-claude-codeclaude-모델-전사-확산-계약-공개--2026년-말-개발자-50-claude-code-도입-목표-기존-colleague-knowledge-assistant-16만명-사용검색-100만건)
- [vLLM v0.31.0 릴리스](../sources/2026-10/2026-10-09.md#vllm-v0310-릴리스--vllm-preload로-재시작-가속-deepseek-v41-flash-성능-최적화-model-runner-v2-드래프트-모델-투기적-디코딩)
- [Claude Opus 5.5 Fast mode GA](../sources/2026-10/2026-10-16.md#claude-developer-platform-릴리스-노트2026-10-15--claude-opus-55-fast-mode-정식-출시베타-해제-compliance-api에-사용자별-커스텀-지침-조회-기능-추가)
- [vLLM v0.32.0 릴리스](../sources/2026-10/2026-10-23.md#vllm-v0320-공개--python-310-지원-종료-cors-기본값-변경-model-runner-v2-확장)
- [vLLM v0.33.0 릴리스](../sources/2026-11/2026-11-03.md#vllm-v0330태그-v0330rc3-배포--cuda-130-단일화-medusa레거시-ray-실행기-제거-등-breaking-change-다수)
- [llama.cpp v0.9.0 릴리스](../sources/2026-11/2026-11-05.md#llamacpp-v090-배포--ocp-fp8-양자화-mistral-large-4gemma-4-지원-ggml-v0290-기반-멀티노드-텐서-병렬화)
- [llama.cpp v1.0.0 릴리스](../sources/2026-11/2026-11-18.md#llamacpp-v100--semantic-versioning-전환-api-breaking-change-다수)
- [vLLM v0.34.0 릴리스](../sources/2026-11/2026-11-18.md#vllm-v0340--2026-11-17-로그의-빈-릴리스-판단-정정-kv-캐시-기본-확장model-runner-v2-전환)
- [SGLang v1.0.0 릴리스](../sources/2026-12/2026-12-07.md)
- [Anthropic API 업데이트 모음 (Sonnet 4.5/Opus 4.8 fast mode retire)](../sources/2026-12/2026-12-07.md)
- [vLLM v0.35.0 릴리스](../sources/2026-12/2026-12-09.md)
- [llama.cpp v1.2.0 릴리스](../sources/2026-12/2026-12-17.md)
- [SGLang v1.0.1 릴리스](../sources/2026-12/2026-12-23.md)

## Open Questions

- 개인 스터디 수준에서 비용을 어떻게 재현 가능하게 측정할 것인가?
- 에이전트 workflow의 비용은 모델 단가보다 harness 설계에 더 좌우되는가?
