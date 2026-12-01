---
layout: post
title: "[LLM 3편] 설비 제어와 현장 적용을 위한 LLM 아키텍처 — Structured Output, LangGraph 라우터, SigLIP 2 멀티모달 검색"
subtitle: "자유 문장 출력을 안전한 제어 스키마로 바꾸고, 의도 분기 에이전트와 멀티모달 검색까지 연결하기"
categories: ["LLM & AI Engineering"]
tags: ["StructuredOutput", "Pydantic", "LangGraph", "MultiAgent", "SigLIP2", "VLM", "장비제어AI"]
author: "omm0716"
date: "2026-12-01 12:00:00 +0900"
---

안녕하세요! LLM 엔지니어링 마지막 3편에서는 1·2편의 로컬 서빙과 RAG 위에 **실제 제품·설비 환경에 AI를 안전하게 결합하기 위한 3가지 핵심 아키텍처**(`Structured Output`, `LangGraph`, `SigLIP 2`)를 정리합니다.

---

## 1. 기기 제어의 안전장치: `Structured Output` + Validation + Repair

장비 제어 HMI나 가전·설비 시스템에 LLM을 연결할 때, 자연어 문장을 그대로 실행하면 큰 사고로 이어질 수 있습니다.

> 사용자: *"챔버 A 온도 240도로 맞추고 공정 시작해줘"*<br />
> 일반 LLM 응답: *"네, 알겠습니다! 바로 설정하겠습니다."* → **프로그램은 이 문장으로 기기를 제어할 수 없습니다.**

`05_structured_output.ipynb` 실습에서는 이 문제를 **Pydantic 스키마 기반 구조화 출력**으로 해결합니다.

1. **엄격한 스키마 강제 (`Discriminated Union`)**: LLM이 `device_control`, `diagnosis_request`, `manual_question` 중 정해진 JSON 필드로만 응답하도록 강제합니다.
2. **교차 필드 검증 (`Cross-field Validation`)**: 개별 필드 타입만 맞는다고 끝이 아닙니다. 예를 들어 `action="set_temperature"`인데 `target_value`가 없거나 허용 안전 범위를 벗어나면 Pydantic `@model_validator`가 즉시 에러를 잡아냅니다.
3. **자동 복구 (`Repair` 전략)**: 검증에 실패하면 에러 사유를 LLM에게 피드백해 유효한 JSON으로 재생성하거나, 안전 한계를 넘은 요청은 실행하지 않고 거부합니다.

{: .box-note}
제가 C# WinForms 기반 **ECS 웨이퍼 이송 제어 프로젝트**에서 물리적 충돌을 막기 위해 `IsCylinderAdvanced` 2중 인터록을 걸었던 것과 마찬가지로, **AI 기반 설비 제어에서도 LLM 출력단 앞뒤에 스키마·범위 검증 가드를 두는 것이 핵심 안전 설계**입니다.

---

## 2. 단일 루프를 넘어선 워크플로우 제어: `LangGraph` Router

단순 `ReAct` 에이전트(`Thought → Act → Observation` 반복)는 도구가 적을 때는 편리하지만, 실제 설비 지원 시나리오에서는 경로가 명확히 분리되어야 합니다.

* 안전 위험 / 알람 긴급 상황 → **즉시 담당자 인계(`handoff`)**
* 단순 매뉴얼 질의 → **근거 기반 RAG 답변(`manual_info`)**
* 기기 제어 요청 → **상태 검증 + Structured Output 제어(`device_control`)**
* 고장 증상 문의 → **로그 확인 → 원인 진단 → 티켓 생성(`troubleshooting`)**

`09_langgraph_advanced.ipynb`에서는 `GraphState` 안에 대화 메시지(`messages`)와 구조화된 의도(`intent`)를 함께 관리하고, 첫 단계 **Router 노드**가 사용자 입력을 4가지 경로 중 하나로 정확히 분류해 조건부 엣지(Conditional Edge)로 분기시키는 구조를 구현했습니다.

---

## 3. CNN의 고정 라벨 한계를 넘는 멀티모달 검색: `SigLIP 2`

기존 컴퓨터 비전(예: 웨이퍼맵 불량 CNN 분류)은 학습 데이터에 정의된 고정 클래스(`Center`, `Edge-Loc` 등)만 분류하는 **Task-specific** 방식이었습니다. 반면 **듀얼 인코더 VLM(`CLIP`, `SigLIP 2`)** 은 이미지와 텍스트를 같은 임베딩 벡터 공간에 정렬하여 **Open-Vocabulary(개방형 어휘) 검색과 Zero-shot 분류**를 가능하게 합니다.

### CLIP에서 SigLIP 2로 진화한 핵심 이유 (`Lecture 02` & `10번 실습`)
* **CLIP의 한계**: 배치 내 이미지 $N$개 × 텍스트 $N$개의 유사도 행렬에 전체 **Softmax**를 걸어 정규화하기 때문에 배치 크기와 negative 샘플 수에 민감하고 분산 학습 비용이 큽니다.
* **SigLIP / SigLIP 2의 개선**:
  1. **Sigmoid Loss 교체**: 각 `(image, text)` 쌍을 전체 배치와 무관하게 독립적인 0/1 이진 분류로 학습해 더 안정적이고 큰 배치 학습에 유리합니다.
  2. **3가지 추가 학습 신호**: Captioning loss(이미지→텍스트 보조 태스크), Self-distillation(선생 모델 임베딩 모방), Masked prediction(가려진 패치 복원)을 동시 적용해 **한국어 포함 다국어 지원과 세밀한 Dense feature 품질**을 크게 높였습니다.

`10_siglip2_multimodal_search.ipynb`에서는 `google/siglip2-base-patch16-256` 모델로 이미지 임베딩을 L2 정규화한 뒤 코사인 유사도 내적(`query_feat @ image_feats.T`)만으로 **한국어 자연어 쿼리 → 유사 이미지 Top-K 검색**과 **Zero-shot 분류**를 수행하는 파이프라인을 확인했습니다.

---

## ✨ 3편을 마치며: 반도체 AI 엔지니어링 관점에서의 연결

| 기존 수행 프로젝트 | LLM & 멀티모달 아키텍처 확장 방향 |
| :--- | :--- |
| **ECS 장비 제어 HMI** *(C# / EtherCAT)* | 자연어 제어/점검 요청 → `Structured Output` 검증 파싱 후 안전 범위 내에서만 제어 연동 |
| **AGV 설비 예지보전** *(ML / Shadow 모드)* | 위험 경보 발생 → `LangGraph` 라우터 + 설비 매뉴얼 `Hybrid RAG`로 즉시 트러블슈팅 근거 제시 |
| **웨이퍼맵 결함 비전** *(WM-811K / 특성공학)* | 고정 라벨 분류를 넘어 `SigLIP 2` 듀얼 인코더 기반 유사 불량 패턴 검색 및 설명 확장 |

긴 글 읽어주셔서 감사합니다! 관련 실습 코드 요약과 포트폴리오 전체 구조는 노션 포트폴리오에서도 함께 확인하실 수 있습니다.
