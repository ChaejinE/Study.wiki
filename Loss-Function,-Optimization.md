# Reference
- [딥러닝 loss function과 optimization](https://www.youtube.com/watch?v=744NMv4w87M)

# Loss Function

<div align="center">
<img width="480" alt="image" src="https://github.com/ChaejinE/DeepLearning/assets/69780812/158dc29c-89e8-4322-8d2b-3b0ee2443024">
</div>

- 데이터를 최대한 표현하는 수학적 경계를 찾는 Regression 문제를 떠올려보자.
- Loss를 점과 직선의 거리의 제곱으로하자.
- 수학적 경계 직선을 y = ax + b 라고하면, Loss function은 들어오는 input data x_, output y_ 에 대해 (ax_ + b - y_)^2 으로 정의하여 모든 데이터들에 대해 합계를 구하여 모든 데이터들의 개수 N 만큼 나눠준다. 즉, 1/N * sum((a_x + b - y_)^2) 인 것이다. 이는 예시이지, Loss Function은 다양할 수 있다. 
- 이 데이터 분포에 대해 가장 작은 Loss가 나오는 경계를 찾는 것이 목표다.

<div align="center">
<img width="567" alt="image" src="https://github.com/ChaejinE/DeepLearning/assets/69780812/f9ade65b-27da-460d-8b4d-b26f2acf46d5">
</div>

- ax - y = 0 에 대해 몇가지 경계선을 생각해보자. 어떤게 가장 데이터를 대표하는 경계선일까?
- Loss : 1/N sum((ax - y)^2)
- 위 처럼 파랑, 초록색 선일 경우 Loss가 크므로 최적은 빨간 선이 되는 것이다.

<div align="center">
<img width="566" alt="image" src="https://github.com/ChaejinE/DeepLearning/assets/69780812/1deedce2-efa9-42fd-beaa-f6d4de830ccd">
</div>

- 위는 위의 식 ax - y = 0 에서 a를 0 <= a <= 3 범위에서 Loss를 계산한 그래프이다.
- 즉, Loss를 최소화하는 것이 목표이므로 미적분에서 배운대로 dLoss/da = 0 인 지점이 Loss의 극소점이 된다. 다만, 딥러닝에서는 이렇게 간단하게 수식을 적용하기 어렵다. 왜냐하면 Loss를 구하는데 까지 엄청나게 많은 neuron과 비선형 수식들이 섞이기 때문이다.
- Iterative한 방법
  - 예를들어 a = 3 부터, 가까운 값인 2.99의 값이 어떤지 보고, 둘 중 더 작은 Loss 값을 갖는 a를 new a로 업데이트한다. 이제 2.99 보다 작은 2.98, 살짝 큰 2.999 중 더 작은 Loss인 값을 new a로 업데이트한다.
  - 하지만, 보다 시피 a = 3 쪽에서는 구간이 가파르기 때문에 더 빨리 값을 줄여나가도 될 것 같다. 이러한 아이디어를 적용하면, dLoss/da 의 값을 반영하여 업데이트할 수 있다. new a = a - dLoss/da * (learning rate) 이런 식으로 업데이트할 수 있겠다. 해당 포인트의 기울기를 learning rate와 곱해서 이를 반영해서 더 가파른 경우, 빠르게 값을 줄일 수 있는 것이다.
  - 위의 iterative 방법을 통해 데이터를 대표하는(Fitting), Loss를 최소로 하는 a 값을 계산할 수 있게 된다.
  - learning rate는 hyperparameter로, 너무 크면 널뛰기를 해서 최적 값을 못찾을 수 있다.
  - 너무 작으면, 최적의 a를 찾는데, 아주 오랜 시간이 걸린다.
