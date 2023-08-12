# Reference
- [딥러닝, batch learning, 배치 학습](https://www.youtube.com/watch?v=JIb4qlgF0SQ&t=91s)

# Batch ?
- 딥러닝에서는 사용하는 데이터의 양이 매우 많다. 이는 한번에 컴퓨터 RAM에 올리는 것이 굉장히 어렵다. 따라서 데이터를 **5만장 중 16 장씩, 128장 씩 나눠서** 모델 학습 시, 랜덤한 Batch로 Forward & Backward Pagation + Gradient Decent를 통해 학습/검증/테스트한다.
- 위와 같이 학습하는 방법을 Batch Stochastic Gradient Decent 방법이라고한다.
- Batch는 16장 씩, 128장 씩 나눈 것을 의미하고, Stochastic은 랜덤하게 Batch를 추출하여 붙여진 용어이다.
- 하나의 epoch에 training dataset 전부를 한번을 훑을 수 있게 구현한다.

# Summary
- Batch Learning은 컴퓨팅 리소스를 효율적으로 사용하게해준다. 또한 랜덤성과 부분적 데이터를 통해 localminimum, regularization 특성이라는 장점을 가져갈 수 있다.
