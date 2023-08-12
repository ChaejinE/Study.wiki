# Reference
- https://youtu.be/g6ZJKSGYxlM

# Overview
- Multi Class Training을 하기 위함.
- Generative Language Model 학습에도 활용되니 알고 있는 것이 중요하다.

# Binary Classification
- 0 과 1을 구분하며, 레이블이 2 개만으로 구분된다.

# Multiclass Classification
<div align="center">

<img width="454" alt="image" src="https://github.com/ChaejinE/DeepLearning/assets/69780812/cbab23d5-aaf8-4487-becc-f5369b06760b">

</div>

- class 간의 연관성은 없다. 독립적이다. 라는 가정을 갖고 시작한다.
- 따라서 수학적으로는 각 basis를 가지는 형태로 생각하여 구성해야한다.
- 즉, 0, 1, 2 라는 Class가 있는 것은 3차원의 공간에서 0은 [1, 0, 0], 1은 [0, 1, 0], 2는 [0, 0, 1]라는 벡터로 표현하면 수학적으로 독립적(관계가없음. 수직관계로 표현)임을 표현할 수 있게된다.