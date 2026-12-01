---
layout: post
title: "[LLM 1편] 온디바이스 LLM 추론 엔진 비교(vLLM vs llama.cpp)와 GGUF 양자화 — Perplexity 대신 KL Divergence를 재야 하는 이유"
subtitle: "보안이 중요한 제조·반도체 현장을 위한 로컬 LLM 서빙 아키텍처와 양자화 품질 정량 평가 기준"
categories: ["LLM & AI Engineering"]
tags: ["LLM", "On-Device", "llama.cpp", "vLLM", "GGUF", "Quantization", "KLDivergence", "반도체AI"]
author: "omm0716"
date: "2026-12-01 10:00:00 +0900"
---

안녕하세요! 이번 글부터는 **2학기 반도체장비데이터분석 과정(LLM Research Lab)** 에서 학습하고 직접 실험한 **실전 LLM 엔지니어링 이론과 아키텍처**를 3편에 걸쳐 정리해 보려고 합니다.

{: .box-note}
**왜 반도체·제조 현장에서 '로컬 LLM과 양자화'가 중요할까요?**<br />
반도체 팹(Fab)이나 제조 라인의 설비 로그, 공정 레시피, 트러블슈팅 매뉴얼은 핵심 보안 자산입니다. 외부 클라우드 API로 사내 데이터를 전송하기 어려운 폐쇄망/온프레미스 환경에서는 **내부 GPU 또는 엣지 장비에서 직접 모델을 띄우는 로컬 서빙(On-Device/On-Premise)** 과 **메모리·지연시간을 줄이는 양자화(Quantization)** 가 필수적입니다.

---

## 1. 목적에 따른 추론 엔진 선택 (`Transformers` vs `vLLM` vs `llama.cpp`)

로컬에서 LLM을 구동한다고 해서 모두 같은 엔진을 쓰지는 않습니다. 연구·클라우드 다중 서빙·엣지 배포 등 목적에 따라 최적의 추론 엔진이 다릅니다.

| 비교 항목 | `Transformers` (Hugging Face) | `vLLM` | `llama.cpp` |
| :--- | :--- | :--- | :--- |
| **핵심 강점** | Logit 직접 접근, 연구·벤치마크 표준 | 다중 사용자 Throughput 극대화 | GGUF 네이티브 양자화 + 엣지/로컬 배포 |
| **주요 사용처** | 실험실, 디코딩 전략·확률 검증 | GPU 클라우드/사내 다중 서빙 | 노트북, 데스크톱, 엣지 디바이스 |
| **양자화 지원** | 가능하지만 상대적으로 무거움 | 부분 지원 (AWQ 등) | **네이티브 지원 (`GGUF`)** |
| **가속/하드웨어** | GPU 위주 | GPU 전용 | **CPU + GPU + Metal 하이브리드** |

* **연구·디코딩 검증(`01_transformer_decoding`)**: 토큰별 확률(Logit)을 직접 뜯어보고 `Greedy`, `Beam Search`, `Sampling(Temperature, Top-k, Top-p)` 차이를 검증할 때는 `Transformers`가 유리합니다.
* **다중 사용자 사내 서빙**: 여러 엔지니어가 동시에 질의를 던지는 서버 환경이라면 동적 배칭(Continuous Batching)과 어텐션 메모리 최적화에 강한 `vLLM`이 표준입니다.
* **경량 로컬 서빙(`03_local_llm_server`)**: 단일 워크스테이션이나 엣지 PC에서 가중치(`Q4_K_M` 등)와 멀티모달 프로젝터(`mmproj`)를 가볍게 띄울 때는 C/C++ 기반 `llama.cpp`(`llama-server`)가 가장 실용적입니다.

---

## 2. 왜 양자화(Quantization)를 할까? 진짜 병목은 '메모리 대역폭'

단순히 디스크 용량을 아끼려고 양자화를 하는 것이 아닙니다. **추론 시 토큰 하나를 생성할 때마다 모델 가중치 전체를 메모리에서 GPU 연산기로 읽어와야 하기 때문**입니다.

70B 모델 하나를 기준으로 정밀도에 따른 요구 스펙을 비교하면 차이가 극명합니다.

* `fp32`: 280 GB (A100 4장 필요)
* `fp16 / bf16`: 140 GB (A100 2장 필요)
* `INT8`: 70 GB (A100 1장)
* `INT4`: **35 GB** (이론상 `fp16` 대비 메모리 대역폭 이동량 1/4 감소 → **최대 4배 빠른 토큰 생성 & 동시 사용자 수 확대**)

---

## 3. Outlier 함정과 Modern 4-bit 양자화 (`GGUF`, `AWQ`, `GPTQ`)

단순히 실수를 정수로 반올림(`q = round(x / scale) + zero_point`)하면 치명적인 문제가 생깁니다. 한 텐서 안에 `[0.14, -0.32, 0.21, 256.0, ...]`처럼 **큰 Outlier(256.0) 하나가 섞여 있으면 `scale`이 폭증하여 나머지 정상 가중치들이 전부 `0`으로 뭉개지기 때문**입니다.

이를 해결하기 위해 현대 PTQ(Post-Training Quantization) 기법들은 **더 작은 단위로 `scale`을 쪼개거나(`Per-group`: 32~64개 단위)** 중요한 가중치를 보존하는 전략을 취합니다.

| 포맷 | 양자화 원리 | Calibration 필요 여부 | 주 사용처 및 선택 가이드 |
| :--- | :--- | :---: | :--- |
| **GGUF** | Per-group + **Mixed Precision** | 선택 (`imatrix`) | `llama.cpp` / 엣지 / 빠른 프로토타이핑 (`Q5_K_M` 기본 권장) |
| **AWQ** | Activation 크기가 큰 중요 채널 scaling 보존 | **필수** | `vLLM` GPU 서빙 표준 (INT4 정확도 + Throughput 확보) |
| **GPTQ** | 손실의 이차 미분(Hessian) 기반 오차 보정 | **필수** | GPU 4-bit 정밀 양자화 (변환 시간 수 시간 소요) |

### GGUF `Q4_K_M` 이름 해부하기
`Q4_K_M`은 평균 약 4.85 bits/weight를 사용하지만 모든 층을 똑같이 4-bit로 깎지 않습니다.
* **Mixed Precision 트릭**: 추론 품질에 민감한 **Attention Output 등은 Q5/Q6 정밀도를 유지**하고, 상대적으로 덜 민감한 FFN 일부만 Q3까지 압축해 **"중요한 곳에 비트를 더 쓰고, 덜 중요한 곳에서 아끼는"** 균형을 맞춥니다.

---

## 4. 품질 측정: 왜 Perplexity가 아니라 KL Divergence(KLD)인가?

`04_quantization_experiment.ipynb` 실습에서는 `Qwen3.5-4B` GGUF 모델의 여러 variant(`Q8_0` 기준 vs `Q4_K_M`, `Q3_K_M`)를 로컬 `llama-server`에 올려 품질 저하를 직접 정량 측정했습니다.

이때 흔히 쓰는 **Perplexity 대신 KL Divergence(KLD)를 측정하는 이유**가 핵심입니다.
* **Perplexity**는 모델이 정답 토큰에 부여한 확률(confidence)만 봅니다. 즉, 1등 예측(top-1)은 같지만 2~10등 후보 분포(long tail)가 망가진 경우를 놓치기 쉽습니다.
* **KL Divergence**는 원본(`fp16` 또는 `Q8_0`) 모델의 **전체 next-token 확률 분포와 양자화 모델의 확률 분포 사이의 거리(nats)** 를 직접 비교합니다. 따라서 작은 비트 압축에서도 문맥 생성의 미세한 뉘앙스 손실까지 정밀하게 포착할 수 있습니다.

{: .box-success}
**엔지니어링 결론 (양자화 선택 기준)**<br />
1. 엣지/로컬 배포의 안전한 기본값은 **`GGUF Q5_K_M`** 또는 **`Q4_K_M`** (Sweet spot)<br />
2. VRAM이 빠듯해 **`Q3_K_M` 이하 초저비트**로 내려가야 할 때는 감으로 고르지 말고, 반드시 **`KLD vs Disk Size` 곡선을 그려 품질 급락 지점 이전의 양자화를 선택**해야 합니다.

다음 2편에서는 로컬·클라우드 LLM을 실제 사내 지식과 연결하는 **RAG(Retrieval-Augmented Generation) 설계와 6가지 실패 디버깅 체크리스트**를 정리하겠습니다!
