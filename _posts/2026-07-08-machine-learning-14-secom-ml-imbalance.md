---
layout: post
title: "[14강] 실전 반도체 데이터 분석 (2) SECOM 머신러닝 분류 모델과 클래스 불균형 대응"
subtitle: "전처리 파이프라인 구축, class_weight='balanced'를 활용한 불량 검출(Recall) 극대화 및 Feature Importance 비교"
categories: ["Machine Learning"]
tags: ["머신러닝", "Machine Learning", "반도체데이터분석", "SECOM", "클래스불균형", "ConfusionMatrix", "Precision", "Recall", "LogisticRegression", "DecisionTree", "RandomForest", "FeatureImportance"]
author: "omm0716"
date: "2026-07-08 09:00:00 +0900"
---

안녕하세요! 머신러닝 실전 프로젝트 시리즈 **14강**입니다.

지난 13강에서는 반도체 장비 SECOM 데이터셋의 결측치 처리, 단일값 센서 정제, 통계적 효과크기(Cohen's d) 기반 신호 선별, 그리고 월별 불량률 추이를 시각화했습니다.

이번 14강에서는 13강에서 정제한 유효 센서 데이터를 바탕으로 **전처리 파이프라인**을 함수화하고, 반도체 팹(Fab) 현장에서 가장 결정적인 걸림돌인 **클래스 불균형(Class Imbalance)** 문제를 다양한 분류 모델과 `class_weight='balanced'` 설정으로 극복하는 실전 기법을 다룹니다.

---

## 📋 목차

1. [전처리 파이프라인 함수화 (`preprocess`)](#1-전처리-파이프라인-함수화-preprocess)
2. [데이터 분할 & 표준화 (StandardScaler)](#2-데이터-분할--표준화-standardscaler)
3. [베이스라인 모델과 정확도 착시 (Accuracy Illusion)](#3-베이스라인-모델과-정확도-착시-accuracy-illusion)
4. [혼동 행렬(Confusion Matrix)과 비대칭 손실 구조](#4-혼동-행렬confusion-matrix과-비대칭-손실-구조)
5. [클래스 불균형 대응 (`class_weight='balanced'`)](#5-클래스-불균형-대응-class_weightbalanced)
6. [랜덤 포레스트 Feature Importance vs 1주차 통계 Top 10 비교](#6-랜덤-포레스트-feature-importance-vs-1주차-통계-top-10-비교)
7. [미션 8 · 실무 라인 도입 토의 및 자가검검](#7-미션-8--실무-라인-도입-토의-및-자가검검)

---

## 1. 전처리 파이프라인 함수화 (`preprocess`)

실무 모델 구축 시에는 학습용 데이터와 검증용 데이터에 동일한 전처리 기법을 반복 적용해야 하므로, 전처리 로직을 재사용 가능한 함수로 모듈화하는 것이 중요합니다.

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import matplotlib.font_manager as fm
from pathlib import Path

from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.tree import DecisionTreeClassifier
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import confusion_matrix, accuracy_score, precision_score, recall_score, f1_score

SEED = 42

# 데이터 로드
DATA = Path('./data/secom')
df = pd.read_csv(DATA / 'secom_equipment.csv', encoding='utf-8-sig', parse_dates=['timestamp'])

# 전처리 함수 정의
def preprocess(df):
    """
    1) SIG_ 로 시작하는 센서 추출
    2) 결측 비율 50% 초과 센서 식별
    3) 유니크 값 1개 이하 상수 센서 식별
    4) 두 조건 합집합 삭제 후 남은 센서를 중앙값(Median)으로 채움
    """
    sig_cols = [c for c in df.columns if c.startswith('SIG_')]
    miss = df[sig_cols].isna().mean()
    high_missing = miss[miss > 0.5].index.tolist()
    const_cols = [c for c in sig_cols if df[c].nunique(dropna=True) <= 1]
    
    drop_cols = sorted(set(high_missing) | set(const_cols))
    keep_cols = [c for c in sig_cols if c not in drop_cols]
    
    print(f'총 {len(sig_cols)}개 센서 중 {len(drop_cols)}개 삭제 -> {len(keep_cols)}개 센서 유지')
    X = df[keep_cols].fillna(df[keep_cols].median())
    return X, keep_cols

X, keep_cols = preprocess(df)
y = df['label']
```

---

## 2. 데이터 분할 & 표준화 (StandardScaler)

학습(Train) 데이터 70%, 테스트(Test) 데이터 30% 비율로 분할하고, 거리/선형 기반 모델(로지스틱 회귀)을 위해 `StandardScaler`를 적용합니다.

> 💡 **주의**: 트리 기반 모델(Decision Tree, Random Forest)은 대소 관계의 분할(Split)만을 이용하므로 스케일링이 필수적이지 않으나, 로지스틱 회귀는 경사하강법 및 계수 비교를 위해 반드시 표준화가 필요합니다.

```python
# 7:3 데이터 분할 (Stratify 유지)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=SEED, stratify=y
)

# 로지스틱 회귀용 표준화
scaler = StandardScaler()
X_train_s = scaler.fit_transform(X_train)
X_test_s = scaler.transform(X_test)

print(f'학습 세트: {X_train.shape}, 테스트 세트: {X_test.shape}')
print(f'학습 불량 수: {y_train.sum()}건 / 테스트 불량 수: {y_test.sum()}건')
```

### 💡 실행 결과

```text
학습 세트: (1096, 446), 테스트 세트: (471, 446)
학습 불량 수: 73건 / 테스트 불량 수: 31건
```

---

## 3. 베이스라인 모델과 정확도 착시 (Accuracy Illusion)

머신러닝 모델의 진정한 성능을 파악하기 위해, **모든 웨이퍼를 정상(`0`)으로 무조건 예측하는 베이스라인 모델**을 만들어 봅니다.

```python
# 모든 예측을 0(정상)으로 채우는 베이스라인
pred_baseline = np.zeros(len(y_test))

acc_base = accuracy_score(y_test, pred_baseline)
rec_base = recall_score(y_test, pred_baseline, zero_division=0)

print(f'베이스라인 모델 정확도(Accuracy): {acc_base * 100:.2f}%')
print(f'베이스라인 모델 재현율(Recall)  : {rec_base * 100:.2f}%')
```

### 💡 실행 결과

```text
베이스라인 모델 정확도(Accuracy): 93.42%
베이스라인 모델 재현율(Recall)  : 0.00%
```

무조건 정상이라고 우기는 엉터리 모델의 **정확도가 93.42%**나 나옵니다! 
그러나 이 모델은 단 1건의 불량도 잡아내지 못하므로(**재현율 0%**) 반도체 라인에 적용할 경우 불량 웨이퍼가 그대로 다음 공정으로 유입되어 엄청난 손실을 초과 유발합니다. 

이것이 바로 불균형 데이터에서 **정확도의 착시(Accuracy Illusion)** 현상입니다.

---

## 4. 혼동 행렬(Confusion Matrix)과 비대칭 손실 구조

예측 결과를 정확하게 평가하기 위해 2x2 혼동 행렬로 분해합니다.

```text
                    예측: 양품(0)   예측: 불량(1)
  실제 양품(0)            TN           FP      <- 정상 웨이퍼를 불량으로 오진 (헛걸음/재검사)
  실제 불량(1)            FN           TP      <- 실제 불량을 놓침 (사고/손실 유출 🚨)
```

### 📐 핵심 평가 지표

1. **정밀도(Precision)** = \(\frac{TP}{TP + FP}\) : 불량이라고 예측한 것 중 **실제 불량**인 비율. (낮으면 헛걸림 검사 비용 증가)
2. **재현율(Recall)** = \(\frac{TP}{TP + FN}\) : 전체 실제 불량 중 **모델이 잡아낸** 비율. (낮으면 불량이 유출되어 사고 발생)

### ❓ 반도체 팹(Fab)에서는 어느 쪽이 더 치명적인가?

- **False Negative (FN, 불량 미검출)**: 불량 웨이퍼가 다음 고가 공정(노광, 에칭 등)으로 넘어가서 수율이 붕괴되고 수억 원의 비용 손실이 발생합니다.
- **False Positive (FP, 오경보)**: 멀쩡한 웨이퍼를 엔지니어가 한 번 더 확인(재검사)하면 되므로 추가 Labor/Time 비용 수준에 그칩니다.
- **결론**: 반도체 팹 환경에서는 **재현율(Recall)**을 높이는 것이 훨씬 더 급선무입니다.

---

## 5. 클래스 불균형 대응 (`class_weight='balanced'`)

학습 데이터 1,096장 중 불량은 73장(6.6%)에 불과하므로 일반적인 손실함수로 학습하면 모델이 전부 정상으로 예측하려는 경향을 가집니다.

이를 해결하기 위해 `class_weight='balanced'` 옵션을 부여합니다. 이는 수량이 적은 클래스의 오분류 손실에 더 큰 가중치(벌점)를 매겨 모델이 불량을 적극적으로 탐색하도록 만듭니다.

### 🧪 6가지 모델 실험 비교

- 로지스틱 회귀 (Default vs Balanced)
- 결정트리 `max_depth=4` (Default vs Balanced)
- 랜덤 포레스트 `n_estimators=200, max_depth=6` (Default vs Balanced)

```python
models = {
    '로지스틱-기본': LogisticRegression(random_state=SEED, max_iter=1000),
    '로지스틱-balanced': LogisticRegression(class_weight='balanced', random_state=SEED, max_iter=1000),
    '결정트리-기본': DecisionTreeClassifier(max_depth=4, random_state=SEED),
    '결정트리-balanced': DecisionTreeClassifier(max_depth=4, class_weight='balanced', random_state=SEED),
    '랜덤포레스트-기본': RandomForestClassifier(n_estimators=200, max_depth=6, random_state=SEED),
    '랜덤포레스트-balanced': RandomForestClassifier(n_estimators=200, max_depth=6, class_weight='balanced', random_state=SEED)
}

results = []

for name, model in models.items():
    # 로지스틱 회귀는 스케일링 데이터 사용
    if '로지스틱' in name:
        model.fit(X_train_s, y_train)
        pred = model.predict(X_test_s)
    else:
        model.fit(X_train, y_train)
        pred = model.predict(X_test)
        
    tn, fp, fn, tp = confusion_matrix(y_test, pred).ravel()
    acc = accuracy_score(y_test, pred)
    prec = precision_score(y_test, pred, zero_division=0)
    rec = recall_score(y_test, pred, zero_division=0)
    f1 = f1_score(y_test, pred, zero_division=0)
    
    results.append({
        '모델': name,
        'TN': tn, 'FP': fp, 'FN': fn, 'TP': tp,
        '정확도': round(acc, 4),
        '정밀도': round(prec, 4),
        '재현율': round(rec, 4),
        'F1-Score': round(f1, 4)
    })

df_res = pd.DataFrame(results).sort_values(by='재현율', ascending=False)
print(df_res.to_string(index=False))
```

### 💡 실행 및 비교 결과

```text
               모델  TN  FP  FN  TP    정확도    정밀도    재현율  F1-Score
  결정트리-balanced 366  74  16  15  0.8089  0.1685  0.4839    0.2500
로지스틱-balanced 331 109  17  14  0.7325  0.1138  0.4516    0.1818
랜덤포레스트-balanced 417  23  20  11  0.9087  0.3235  0.3548    0.3385
       결정트리-기본 435   5  28   3  0.9299  0.3750  0.0968    0.1538
   랜덤포레스트-기본 440   0  31   0  0.9342  0.0000  0.0000    0.0000
     로지스틱-기본 434   6  28   3  0.9278  0.3333  0.0968    0.1500
```

### 📊 결과 해석

1. **`class_weight='balanced'` 도입 효과**: 기본 모델들은 재현율이 0%~9.6%에 불과했던 반면, `balanced` 가중치를 부여하자 재현율이 **35.4% ~ 48.4%**로 폭발적으로 상승했습니다.
2. **재현율 1위**: `결정트리-balanced` 모델이 **48.39%** (31건 중 15건 불량 검출)로 1위를 기록했습니다.
3. **Trade-off (정밀도 저하)**: 재현율이 오르는 대신, 오경보(FP)가 증가하여 정밀도는 약 16.8%로 감소했습니다.

---

## 6. 랜덤 포레스트 Feature Importance vs 1주차 통계 Top 10 비교

머신러닝 모델(`RandomForestClassifier`)이 학습 과정에서 스플릿 기여도로 측정한 **Feature Importance Top 10**과, 13강에서 단변량 통계로 구한 **Cohen's d Top 10**을 비교해 봅니다.

```python
rf_bal = RandomForestClassifier(n_estimators=200, max_depth=6, class_weight='balanced', random_state=SEED)
rf_bal.fit(X_train, y_train)

# 중요도 추출 및 Top 10
fi = pd.Series(rf_bal.feature_importances_, index=keep_cols).sort_values(ascending=False)
top10_rf = set(fi.head(10).index)

# 13강 효과크기 Top 10
top10_cohen = {'SIG_060', 'SIG_104', 'SIG_511', 'SIG_349', 'SIG_432', 'SIG_435', 'SIG_431', 'SIG_022', 'SIG_436', 'SIG_029'}

overlap = top10_rf.intersection(top10_cohen)
print('랜덤포레스트 중요도 Top 10:', top10_rf)
print('Cohen\'s d 통계 Top 10     :', top10_cohen)
print(f'-> 두 방법 간 겹치는 센서 ({len(overlap)}개):', overlap)
```

### 💡 실행 결과

```text
-> 두 방법 간 겹치는 센서 (3개): {'SIG_060', 'SIG_104', 'SIG_511'}
```

### 🔍 원인 분석

10개 중 불과 **3개 센서만** 교집합으로 겹칩니다. 왜 이런 현상이 일어날까요?

1. **단변량(Univariate) vs 다변량(Multivariate)**: Cohen's d는 각 센서를 독립적으로 1:1 비교하지만, 랜덤 포레스트 트리는 여러 센서 간의 **비선형 상호작용(Interaction Effect)**을 함께 고려합니다.
2. **다중공선성(Multicollinearity)**: 통계적으로 효과크기가 큰 센서들이 서로 높은 상관관계를 가지고 있을 경우, 랜덤 포레스트는 그중 대표 센서 일부만 선택하고 나머지의 중요도를 나누어 가집니다.

---

## 7. 미션 8 · 실무 라인 도입 토의 및 자가검검

학습 완료 후, 실무 현장 관점에서 답해야 하는 6가지 자가진단 질문과 정답입니다.

### Q1. 정확도(Accuracy)만 보고 결정했다면?
- **답변**: 베이스라인 정확도 93.42%만 보고 만족했다면, 실제 불량을 단 1건도 잡지 못해 공정 사고로 이어졌을 것입니다.

### Q2. 정밀도와 재현율 중 어느 지표가 더 중요한가?
- **답변**: 반도체 팹에서는 멀쩡한 웨이퍼를 재검사하는 비용(FP)보다, 불량 웨이퍼를 놓쳐 후속 공정 수율을 망치는 비용(FN)이 훨씬 크므로 **재현율(Recall)**이 월등히 중요합니다.

### Q3. 실무 라인에 납품할 모델 선택 및 근거는?
- **답변**: 정밀도는 일부 희생되더라도 불량을 48.39%까지 캐치해 낸 **`결정트리-balanced`** 모델이 현 시점에서는 가장 합리적인 옵션입니다.

### Q4. `class_weight='balanced'` 부여 시 주요 변화는?
- **답변**: 소수 클래스(불량) 오분류에 가중 벌점을 주어, 모델의 판단 임계값이 낮아지면서 **재현율이 상승하고 정밀도가 하락**하는 대가 관계(Trade-off)가 발생합니다.

### Q5. 13강 통계 결과와 3개만 겹친 이유는?
- **답변**: 단변량 독립 평가(Cohen's d)와 다변량 상호작용 및 다중공선성 처리(Random Forest)의 고유한 특성 차이 때문입니다.

### Q6. 이 모델을 즉시 현장 라인에 적용할 수 있는가?
- **답변**: **적용하기 어렵습니다.**
  1. 재현율 48%는 여전히 불량의 절반 이상(52%)을 놓치므로 미흡합니다.
  2. 2008년 시점 데이터로 학습된 모델은 장비 마모, 파츠 교체 등 공정 드리프트(Data Drift)가 발생한 현재 라인에 직접 적용할 수 없습니다. SMOTE, Focal Loss, 파생 변수 엔지니어링 및 최신 데이터 재학습이 추가로 필요합니다.

---

## 📝 정리

이번 13강과 14강을 통해 반도체 SECOM 실전 데이터셋의 **EDA, 결측 및 상수 정제, 통계적 효과크기 분석, 전처리 파이프라인 자동화, 클래스 불균형 대응 및 머신러닝 평가**까지 전체 흐름을 완벽하게 마스터했습니다. 

다음 시간에 더욱 유익한 머신러닝/데이터분석 실무 튜토리얼로 찾아오겠습니다! 감사합니다.
