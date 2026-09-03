---
layout: post
title: "[13강] 실전 반도체 데이터 분석 (1) SECOM 데이터셋 EDA와 통계적 신호 선별"
subtitle: "1,567개 샘플과 590개 센서 데이터 분석: 결측치·상수 센서 정제부터 Cohen's d 효과크기 기반 핵심 신호 추출까지"
categories: ["Machine Learning"]
tags: ["머신러닝", "Machine Learning", "반도체데이터분석", "SECOM", "EDA", "결측치처리", "Cohens_d", "효과크기", "시각화"]
author: "omm0716"
date: "2026-07-01 09:00:00 +0900"
---

안녕하세요! 머신러닝 실전 프로젝트 시리즈 **13강**입니다. 

지난 11강과 12강에서는 신용카드 사기 탐지 데이터 및 합성 타겟 데이터를 활용하여 분류 모델과 앙상블 기법을 다루었습니다. 이번 시간부터는 actual 반도체 제조 공정에서 수집된 대표적인 벤치마크 데이터셋인 **SECOM(Semiconductor Manufacturing Data)** 데이터셋을 바탕으로, **탐색적 데이터 분석(EDA)** 및 **통계적 신호 선별**을 수행하는 전 과정을 튜토리얼 형태로 학습해 보겠습니다.

---

## 📋 목차

1. [SECOM 데이터셋 및 문제 정의](#1-secom-데이터셋-및-문제-정의)
2. [미션 1 · 데이터 로드 및 기초 탐색](#2-미션-1--데이터-로드-및-기초-탐색)
3. [미션 2 · 결측치(Missing Values) 진단 및 정제](#3-미션-2--결측치missing-values-진단-및-정제)
4. [미션 3 · 단일값(Zero Variance) 상분 센서 제거](#4-미션-3--단일값zero-variance-상분-센서-제거)
5. [미션 4 · 중앙값(Median) 대체 기법을 통한 결측 임퓨테이션](#5-미션-4--중앙값median-대체-기법을-통한-결측-임퓨테이션)
6. [미션 5 · 통계적 신호 선별 (Cohen's d 효과크기)](#6-미션-5--통계적-신호-선별-cohens-d-효과크기)
7. [미션 6 · 시간축 및 월별 불량률 추이 분석](#7-미션-6--시간축-및-월별-불량률-추이-분석)
8. [미션 7 & 8 · 현장 관점 결론 및 핵심 요약](#8-미션-7--8--현장-관점-결론-및-핵심-요약)

---

## 1. SECOM 데이터셋 및 문제 정의

반도체 공정은 수백 개 이상의 복잡한 단계로 구성되어 있으며, 공정 진행 중 수천 개의 센서(온도, 압력, 가스 유량, RF Power 등)가 실시간 데이터를 수집합니다. 

본 실습에 사용하는 **SECOM 데이터셋**은 1,567개의 웨이퍼(또는 공정 단위 sample)와 590개의 공정 센서 신호(`SIG_001` ~ `SIG_590`), 그리고 실시간 타겟 레이블(`label`: 0 = 양품, 1 = 불량)로 이루어져 있습니다.

### 💡 데이터셋 기본 사양

- **웨이퍼(샘플) 수**: 1,567 개
- **센서 신호 수**: 590 개 (`SIG_001` ~ `SIG_590`)
- **타겟 레이블 분포**:
  - 정상(양품, `0`): 1,463 개 (93.36%)
  - 이상(불량, `1`): 104 개 (6.64%)
- **특징**: 높은 차원(High Dimension), 극심한 불균형(Class Imbalance), 센서 결측치 및 고정 센서 존재

---

## 2. 미션 1 · 데이터 로드 및 기초 탐색

우선 필요한 라이브러리를 임포트하고, 데이터셋(`secom_equipment.csv`, `signal_metadata.csv`)을 불러옵니다.

> ⚠️ **주의사항**: `timestamp` 컬럼은 반드시 `parse_dates=['timestamp']` 옵션을 사용하여 Datetime 객체로 로드해야 추후 시계열 변환(`.dt.to_period()`) 시 오류가 발생하지 않습니다.

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.font_manager as fm
from pathlib import Path

# 한글 폰트 및 마이너스 기호 설정
plt.rcParams['font.family'] = 'Malgun Gothic'
plt.rcParams['axes.unicode_minus'] = False
pd.set_option('display.max_columns', 30)

DATA = Path('./data/secom')

# 데이터 로드
df = pd.read_csv(DATA / 'secom_equipment.csv', encoding='utf-8-sig', parse_dates=['timestamp'])
meta = pd.read_csv(DATA / 'signal_metadata.csv', encoding='utf-8-sig')

print('df 형태  :', df.shape)
print('meta 형태:', meta.shape)

n_fail = int(df['label'].sum())
fail_rate = df['label'].mean() * 100
print(f'불량 {n_fail}건 / 전체 {len(df)}장 = {fail_rate:.2f}%')
```

### 💡 실행 결과

```text
df 형태  : (1567, 594)
meta 형태: (590, 13)
불량 104건 / 전체 1567장 = 6.64%
```

전체 1,567장 중 불량은 불과 104건(**6.64%**)에 불과합니다. 이 불량률 6.64%라는 숫자는 불량이 매우 희소(Rare event)하다는 것을 의미하며, 2주차 머신러닝 분류 모델 평가 시 **정확도 착시**를 파악하는 중요한 핵심 지표가 됩니다.

---

## 3. 미션 2 · 결측치(Missing Values) 진단 및 정제

반도체 장비 센서 데이터는 센서 고장, 통신 오류, 모듈 점검 등의 사유로 수많은 결측치(`NaN`)를 포함합니다.

```python
# SIG_로 시작하는 센서 컬럼 추출
sig_cols = [c for c in df.columns if c.startswith('SIG_')]
miss = df[sig_cols].isna().mean()

print('결측 비율 상위 10개 (%)')
print((miss.sort_values(ascending=False).head(10) * 100).round(2).to_string())

# 50% 초과 결측 센서 추출
high_missing = miss[miss > 0.5].index.tolist()
print('\n결측치 50% 초과 센서 개수:', len(high_missing), '개')
```

### 💡 실행 결과

```text
결측 비율 상위 10개 (%)
SIG_293    91.19
SIG_294    91.19
SIG_159    91.19
SIG_158    91.19
SIG_493    85.58
SIG_086    85.58
SIG_359    85.58
SIG_221    85.58
SIG_245    64.96
SIG_518    64.96

결측치 50% 초과 센서 개수: 28 개
```

결측 비율이 90%가 넘는 센서들은 정상적인 센서값을 측정하지 못한 상태입니다. 분석에 유의미한 정보가 없으므로 **결측 비율 50% 초과 센서 28개**를 1차 삭제 대상으로 선정합니다.

> 💬 **현장 노하우**: 50%라는 임계값은 절대적인 규칙이 아니라 분석가의 선택입니다. 이 기준을 30%로 낮추면 제거되는 센서 수가 늘어나며 후속 분석 결과가 달라집니다. 데이터 전처리 기준 하나가 최종 결론에 영향을 준다는 점을 인지해야 합니다.

---

## 4. 미션 3 · 단일값(Zero Variance) 상분 센서 제거

값이 전혀 변하지 않고 하나의 값만 가지는 센서(예: 항상 `0`이거나 상수인 센서)는 양품과 불량을 구분하는 데 아무런 유용한 정보(Variance)를 제공하지 못합니다.

```python
# 유니크한 값의 개수(dropna=True 기준)가 1 이하인 상수 센서 찾기
const_cols = [c for c in sig_cols if df[c].nunique(dropna=True) <= 1]
print('단일값(상수) 센서 개수:', len(const_cols), '개')

# 50% 이상 결측 센서(28개)와 상수 센서(116개) 합집합 구하기
drop_cols = sorted(set(high_missing) | set(const_cols))
keep_cols = [c for c in sig_cols if c not in drop_cols]

print(f'총 {len(sig_cols)}개 센서 중 {len(drop_cols)}개 제거 -> {len(keep_cols)}개 센서 유지')
```

### 💡 실행 결과

```text
단일값(상수) 센서 개수: 116 개
총 590개 센서 중 144개 제거 -> 446개 센서 유지
```

- 결측 비율 50% 초과 센서: 28개
- 상수(Zero Variance) 센서: 116개
- **최종 정제**: 중복을 포함한 144개 무의미한 센서를 제거하고, **446개 센서**를 유지합니다.

---

## 5. 미션 4 · 중앙값(Median) 대체 기법을 통한 결측 임퓨테이션

유지하기로 결정한 446개 센서 내부에도 소량의 결측치가 잔존합니다. 평균(Mean)은 이상치(Outlier)에 민감하므로, 공정 센서 데이터 정제 시에는 **중앙값(Median)** 대체를 많이 활용합니다.

```python
# 유지 센서 446개의 결측치를 각 센서의 중앙값으로 채우기
X = df[keep_cols].fillna(df[keep_cols].median())

print('남은 결측치 총 개수:', int(X.isna().sum().sum()))
print('최종 피처 행렬 X 크기:', X.shape)
```

### 💡 실행 결과

```text
남은 결측치 총 개수: 0 개
최종 피처 행렬 X 크기: (1567, 446)
```

---

## 6. 미션 5 · 통계적 신호 선별 (Cohen's d 효과크기)

446개 센서 중 불량(`label=1`)과 정상(`label=0`) 웨이퍼 간 수치적 차이가 가장 극명한 센서 Top 10을 선별하기 위해 **Cohen's d 효과크기(Effect Size)**를 산출합니다.

### 📐 Cohen's d 공식

\[
d = \frac{\bar{X}_{fail} - \bar{X}_{pass}}{s_{pooled}}
\]

\[
s_{pooled} = \sqrt{\frac{(n_1 - 1)s_1^2 + (n_2 - 1)s_2^2}{n_1 + n_2 - 2}}
\]

```python
# 통계적 효과크기(Cohen's d) 계산 함수
def calc_cohens_d(x_pass, x_fail):
    n1, n2 = len(x_pass), len(x_fail)
    s1, s2 = np.var(x_pass, ddof=1), np.var(x_fail, ddof=1)
    
    # 두 집단의 분산이 모두 0이면 d = 0
    if s1 == 0 and s2 == 0:
        return 0.0
    
    s_pooled = np.sqrt(((n1 - 1) * s1 + (n2 - 1) * s2) / (n1 + n2 - 2))
    if s_pooled == 0:
        return 0.0
    
    return (np.mean(x_fail) - np.mean(x_pass)) / s_pooled

# 각 센서별 Cohen's d 절댓값 산출
pass_mask = (df['label'] == 0)
fail_mask = (df['label'] == 1)

cohen_dict = {}
for col in keep_cols:
    d_val = calc_cohens_d(X.loc[pass_mask, col], X.loc[fail_mask, col])
    cohen_dict[col] = abs(d_val)

cohen_s = pd.Series(cohen_dict).sort_values(ascending=False)

print('=== 통계적 효과크기(Cohen\'s d) Top 10 센서 ===')
print(cohen_s.head(10).round(4).to_string())
```

### 💡 실행 결과

```text
=== 통계적 효과크기(Cohen's d) Top 10 센서 ===
SIG_060    0.6265
SIG_104    0.6073
SIG_511    0.5288
SIG_349    0.4851
SIG_432    0.4612
SIG_435    0.4608
SIG_431    0.4578
SIG_022    0.4411
SIG_436    0.4352
SIG_029    0.4219
```

- **1위 센서 `SIG_060`**: Cohen's d 값이 **0.6265**로, 정상과 불량 그룹 간 표준편차 기준 약 0.63배의 명확한 수치적 차이를 보입니다.
- **2위 `SIG_104` (0.6073)**, **3위 `SIG_511` (0.5288)** 등의 센서가 공정 이상 감지의 주요 후보로 부각됩니다.

---

## 7. 미션 6 · 시간축 및 월별 불량률 추이 분석

웨이퍼 투입 시간(`timestamp`)을 월(Month) 단위로 그룹화하여 기간별 불량률 변화를 시각화합니다.

```python
# 월별 기간 파생변수 생성
month = df['timestamp'].dt.to_period('M').rename('month')
df_monthly = pd.concat([df, month], axis=1)

# 월별 전체 웨이퍼 수, 불량 수, 불량률 계산
monthly = df_monthly.groupby('month')['label'].agg(전체='size', 불량='sum', 불량률='mean')
monthly['불량률(%)'] = (monthly['불량률'] * 100).round(2)
print(monthly[['전체', '불량', '불량률(%)']].to_string())

# 월별 불량률 추이 시각화
fig, ax = plt.subplots(figsize=(8, 4.5))
ax.plot(monthly.index.astype(str), monthly['불량률(%)'], marker='o', color='#E45756', linewidth=2.5)
ax.set_title('SECOM 장비 월별 불량률 추이 (2008년)', fontsize=14, fontweight='bold', pad=12)
ax.set_xlabel('년-월')
ax.set_ylabel('불량률 (%)')
ax.grid(True, alpha=0.3)

for i, txt in enumerate(monthly['불량률(%)']):
    ax.annotate(f'{txt}%', (monthly.index.astype(str)[i], monthly['불량률(%)'].iloc[i] + 0.5), ha='center')

plt.tight_layout()
plt.show()
```

### 💡 실행 결과

```text
          전체  불량  불량률(%)
month                    
2008-07   63   14    22.22
2008-08  555   51     9.19
2008-09  590   17     2.88
2008-10  359   22     6.13
```

### 📈 인사이트

- **2008년 7월 불량률 22.22%**: 불량률이 매우 높아 보이지만, 전체 수집 표본 크기가 **63장**에 불과합니다.
- **표본 크기(Sample Size)의 중요성**: 표본 수가 적은 시기에는 웨이퍼 몇 장의 불량만으로도 전체 비율이 크게 출렁일 수 있습니다. 따라서 현장 데이터를 해석할 때에는 단순 비율뿐만 아니라 **전체 수집 표본 수**를 함께 인용하는 식견이 필요합니다.

---

## 8. 미션 7 & 8 · 현장 관점 결론 및 핵심 요약

### 📝 요약 정리 표

| 번호 | 미션 내용 | 핵심 수치 및 결론 |
|---|---|---|
| **미션 1** | 데이터 로드 및 구조 파악 | 총 1,567행, 590개 센서, 불량 104건 (**6.64%**) |
| **미션 2** | 결측치 진단 | 결측 비율 50% 초과 센서 **28개** 삭제 대상 선정 |
| **미션 3** | 단일값 센서 정제 | 유니크 값 1개 이하 상수 센서 **116개** 삭제 (총 **144개** 정제) |
| **미션 4** | 결측 임퓨테이션 | 446개 센서 유지, 중앙값(Median) 채우기로 결측치 0개 달성 |
| **미션 5** | 통계적 신호 선별 | Cohen's d Top 1: **`SIG_060` (0.6265)**, 2위 `SIG_104`, 3위 `SIG_511` |
| **미션 6** | 월별 불량률 추이 | 7월(22.22%, 63장) ~ 9월(2.88%, 590장) 등 표본 크기 고려 분석 |

---

다음 **14강**에서는 오늘 수집·정제한 446개 유효 센서 데이터를 바탕으로, **머신러닝 전처리 파이프라인**을 자동화하고 **클래스 불균형(`class_weight='balanced'`)** 문제를 극복하기 위한 머신러닝 분류 모델 비교 실습을 이어 나가겠습니다. 🚀
