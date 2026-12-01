# Credit Card Fraud Detection Using Machine Learning

## 1. Project Overview

본 프로젝트는 신용카드 거래 데이터를 활용하여 머신러닝 기반 사기 거래 탐지 모델을 구축하고, 다양한 가중치 적용 방식에 따른 탐지 성능을 비교하는 것을 목적으로 한다.

특히 데이터 불균형 문제를 해결하기 위한 여러 기법을 비교하고, 금융기관의 실제 운영 환경을 고려한 비용 기반 최적 탐지 전략을 분석하는 것을 최종 목표로 한다.

## 2. Dataset

- Source: [Kaggle - Credit Card Fraud Detection](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- Total Transactions: 284,807
- Normal Transactions: 284,315
- Fraud Transactions: 492
- Target Variable: Class (0 = Normal, 1 = Fraud)

원본 데이터는 GitHub 저장소에 포함하지 않는다. (용량 및 라이센스 책임 회피를 위함)

## 3. Research Questions

1. 신용카드 거래 데이터의 불균형은 머신러닝 성능에 어떤 영향을 미치는가?
2. 가중치와 SMOTE 기법 중 어떤 방식이 사기 탐지에 효과적인가?
3. 금융기관의 예상 손실을 최소화하는 최적 임계값은 무엇인가?
4. 실제 금융기관에 적합한 탐지 전략은 무엇인가?

## 4. Testing Machine Learning Models

- 로지스틱 회귀
- 가중 로지스틱 회귀
- 가중 랜덤 포레스트
- SMOTE 기법 + 로지스틱 회귀

## 5. Experimental Environment

- Google Colab
- Python
- Pandas / NumPy
- Matplotlib / Seaborn
- Scikit-learn
- Imbalanced-learn

## 6. Analysis Results

실험을 완료한 후 다음 결과를 추가한다.

- 모델 성능 비교
- 정밀도-재현율 곡선 확인
- 혼동 행렬 (★)
- 입계값 대비 기대 재무 비용
- 변수의 중요도 해석

## 7. Conclusion

본 프로젝트는 단순히 높은 정확도를 갖는 모델을 선정하는 것보다 사기 거래 미탐지와 정상 거래 오탐지에 따른 비용을 함께 고려하여 금융기관에 적합한 탐지 전략을 도출하는 것이 최종 목적이다.

최종 결론은 실제 실험 결과를 기반으로 작성한다.

## 8. Project Structure

```text
credit-card-fraud-detection/
├── notebooks/
├── results/
│   └── figures/
├── README.md
└── requirements.txt
```

## 9. Limitations

- 분석 데이터는 2013년 유럽 카드 거래에 한정된다.
- PCA 변환 변수의 실제 의미를 직접 해석할 수 없다.
- 비용 함수에 사용된 수치는 실험을 위한 가정값이며 실제 금융기관의 손실 구조와 다를 수 있다.
- 실제 서비스 적용을 위해서는 최신 데이터와 실시간 탐지 환경에 대한 추가 검증이 필요하다.

## etc

처음 다루거나 미숙하여 숙지가 필요한 부분은 ★로 표시하여 집중적으로 학습 예정.
