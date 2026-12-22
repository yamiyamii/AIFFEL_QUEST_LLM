# AIFFEL Campus Online Code Peer Review Templete
- 코더 : 이영미
- 리뷰어 : 김윤지

# PRT(Peer Review Template)
- [x]  **1. 주어진 문제를 해결하는 완성된 코드가 제출되었나요?**
    - 프로젝트 1 Test MSE **2880.18**로 기준 3,000 이하를 달성했습니다.
    - 프로젝트 2 RMSE **100.09**로 기준 150 이하를 달성했습니다.
    - 연·월·일·시·분·초 countplot 6개와 temp, humidity 예측 시각화도 모두 있습니다.

- [x]  **2. 핵심 코드에 주석 또는 doc string이 잘 달려 있어 이해가 되었나요?**
    - 핵심은 프로젝트 1의 `gradient` 함수와 프로젝트 2의 `pd.get_dummies` 부분이라고 생각합니다.
    - 거의 모든 줄에 한글 주석이 있어 흐름을 따라가기 쉬웠습니다. 특히 get_dummies 셀은 "범주형을 더미 변수로 변환", "4개 열만 0과 1로 쪼개기"처럼 왜 하는지가 잘 보였습니다.
    - `gradient` 함수의 dW, db 줄에는 주석이 없어서, MSE를 미분한 식이라는 설명이 한 줄 있으면 더 좋겠습니다. 함수에 docstring을 달면 더 명확할 것 같아요.

- [x]  **3. 에러 디버깅 기록이나 새로운 시도, 추가 실험이 있나요?**
    - 추가 실험이 인상적이었습니다. weekday, weather, workingday, holiday를 더하고 hour, weekday, weather, month를 원핫 인코딩해서 RMSE를 **100**까지 낮췄습니다. 7개 특성만 썼을 때(약 141)보다 크게 좋아졌습니다.
    - casual, registered를 빼서 데이터 누수도 잘 막으셨습니다.
    - 학습률을 0.01로 정한 이유나 시도한 값들이 기록되어 있으면 더 좋겠습니다.

- [ ]  **4. 회고를 잘 작성했나요?**
    - 배운 점, 아쉬운 점, 느낀 점을 적은 회고 셀은 찾지 못했습니다.
    - 원핫 인코딩으로 RMSE가 얼마나 줄었는지를 회고에 적으면 좋은 기록이 될 것 같습니다.

- [ ]  **5. 코드가 간결하고 효율적인가요?**
    - `model` 함수의 for문은 `X @ W + b` 한 줄로 바꾸면 더 짧고 빠릅니다.
    - 특성을 표준화하지 않아서 100,000번(12.7초)을 돌려야 수렴했습니다. 표준화하면 학습률을 키워 몇천 번이면 수렴합니다.
    - 100번마다 출력해서 로그가 1,000줄이 됩니다. 10,000번마다 출력하면 읽기 쉬워요.
    - `np.random.rand`로 초기화할 때 seed가 없어 실행마다 결과가 조금 달라질 수 있습니다.
    - 프로젝트 2 그래프 셀에 `plt.show()`가 없어 `<matplotlib.legend.Legend ...>` 텍스트가 함께 출력됩니다.

# 회고(참고 링크 및 코드 개선)
```
# 리뷰어 회고
# 원핫 인코딩으로 hour를 범주로 바꾸니 RMSE가 141에서 100으로 줄어드는 걸 보고,
# 같은 선형회귀라도 특성을 어떻게 만드느냐가 성능을 크게 좌우한다는 걸 배웠습니다.

# 참고 링크
# pandas.get_dummies: https://pandas.pydata.org/docs/reference/api/pandas.get_dummies.html

# 개선 제안 코드 (프로젝트 1)
np.random.seed(42)                       # 결과 재현을 위해 seed 고정

X_mean = X_train.mean(axis=0)            # 표준화: train 통계만 사용
X_std = X_train.std(axis=0)
X_train_s = (X_train - X_mean) / X_std
X_test_s = (X_test - X_mean) / X_std

def model(X, W, b):
    """다중 선형회귀 예측값 = X와 W의 내적 + b"""
    return X @ W + b                     # for문 대신 행렬곱 한 줄
```
