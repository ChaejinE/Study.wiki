# Reference
- https://youtu.be/dk3vuivXvE8
- https://youtu.be/p5gyEOa4xUI

# Overview
- 딥러닝에서 중요한 문제
- 기본적으로 Perceptron을 여러 Layer로 둬서 Neural Network를 구성하고, Loss를 지정해 Optimize하기 위한 변수를 설정하면 된다.

# Network 구성 그림 & seudo 형태로 톺아보기 ([Code](https://github.com/NoCodeProgram/deepLearning/blob/main/nn/classification_b.ipynb))
<div align="center">

<img width="415" alt="image" src="https://github.com/ChaejinE/DeepLearning/assets/69780812/ddee5ba6-b207-492f-a62e-43237f5e9b0e">

</div>

- Input x, y가 임의의 Batch로 있다고 하면, Input의 Matrix의 shape은 (Batch, 2)가 된다.
- 여기에서 연산의 과정을 톺아보면, 초록색 박스와 보라색 박스로 나뉠 수 있다.
- 먼저, 초록색 박스의 연산과정을 톺아보자. x와 y는 다음 layer와 weight를 통해 연결되며, red weight, blue weight, green weight로 각각의 Neuron이 다음 layer의 Neuron들과 연결되어 있을 것이다. 이 때, Input 다음 layer 를 통히 계산되는 weight는 아래와 같을 것이다.

<div align="center">

| red_weight | blue_weight | green_weight |
| --- | --- | --- |
| w_for_x | w_for_x | w_for_x |
| w_for_y | w_for_y | w_for_y |

| red neuron | blue neuron | green neuron |
| --- | --- | --- |
| bias_r | bias_b | bias_g |

</div>
- 즉, 계산을 위한 weight의 matrix의 shape은 (2, 3)이 되고, bias는 broad casting으로 계산되므로 (1, 3)이 된다.

<div align="center">

<img width="1060" alt="image" src="https://github.com/ChaejinE/DeepLearning/assets/69780812/273017e0-0a17-4a45-9bdc-a02076b6a8a3">

</div>
- 초록색 박스에서는 이렇게 Input(Batch, 2) @ Weights (2, 3) + Bias (1, 3)이라는 연산이 진행되며 그 결과의 shape은 (Batch, 3)이 된다. 또한, Activation Function이 적용되어도 (Batch, 3)으로 동일한 shape으로 activate되는 정도의 차이로 값만 달라진다.
- 이제 그 다음 보라색 박스에서의 연산을 톺아보자. 이 초록색 박스 안에서의 결과가 보라색에서의 Input matrix가 된다. (Batch, 3)

<div align="center">

| 2nd Input 1 | 2nd Input 2 | 2nd Input 3 |
| --- | --- | --- |
| Activated Value 1 batch1 | Activated Value 2 batch1 | Activated Value 3 batch1 |
| Activated Value 1 batch2 | Activated Value 2 batch2 | Activated Value 3 batch2 |
| ... | ... | .... |

</div>
---

- 이제 마지막 하나의 Neuron 과의 연관성만 남았으므로 자주색, 회색, 노랑색 weight로 표현해보면 아래와 같다.

<div align="center">

| weight name | value |
| --- | --- |
| light_purple weight | w_for_Activated Value 1 |
| gray weight | w_for_Activated Value 2 |
| yellow weight | w_for_Activated Value 3 |

| last neuron |
| --- | 
| bias |

</div>

- Weights는 shape이 전치가 되어있는데, 이는 Input matrix와의 matrix 연산을 위해 적용된 것이다.

<div align="center">

<img width="1147" alt="image" src="https://github.com/ChaejinE/DeepLearning/assets/69780812/7e072cd4-0fdb-4346-b2e0-e41d4c365f52">

</div>

- 초록색 박스와의 연산과 마찬가지로 진행하면, Inputs(Batch, 3) @ Weights(3, 1) + Bias (1, 1) 연산을 통해 최종적으로 (Batch, 1) 의 결과를 얻게 된다. 마지막 shape이 의미하는 바는 계속해서 진행한다.

# Classifier Loss 학습 ([PyTorch Code](https://github.com/NoCodeProgram/deepLearning/blob/main/nn/classification_b_nn.ipynb))
- 위에서 연산 과정을 톺아보았고, Overview에서 변수를 정해서 Optimize하면된다고 하였는데, 딥러닝에서는 위의 Weights, Bais에 대해 Loss를 정의하고, Optimization하면 되는 것이다.
- Classification에서 가장 간단한 문제는 1(True)이냐 0(False)이냐인데, 이는 확률적인 값으로 나와줘야한다. 여기서 확률적인 값은 얼마나 1인 것이냐에대한 척도로, 0 <= P(X) <= 1의 범위를 갖는다. 즉, 확률값이 나오도록 Convert 과정이 필요한 것이다.
- 대표적으로 Sigmoid가 있다.

<div align="center">

<img width="343" alt="image" src="https://github.com/ChaejinE/DeepLearning/assets/69780812/d9504e16-d392-4789-87aa-96315769d4cc">

<img width="217" alt="image" src="https://github.com/ChaejinE/DeepLearning/assets/69780812/5b462022-758f-4983-ac9c-a8fbf31b1e0f">

</div>

- Sigmoid는 그래프를 보면, 0 아니면 1의 값을 나타내준다는 특징이 중요하다.
- 따라서, 0 아니면 1의 대한 확률적인 의미로서의 변환기로 사용할 수 있다는 뜻이다.

- Loss는 일종의 Panelty로서 틀렸으면 더 많은 Loss를, 맞았으면 적은 Loss를 부여하도록 설계해야된다. 0, 1을 나누는 대표적은 Loss는 ```-log(P(X))``` 함수가 있다.

<div align="center">

<img width="528" alt="image" src="https://github.com/ChaejinE/DeepLearning/assets/69780812/77996aff-b34c-4a5e-90d7-92421d402eca">

</div>
- 보통 log 함수는 왼쪽의 형태인데, -를 붙이면 x절편을 기준으로 swap되므로, 오른쪽과 같은 형태가 된다. 특히나 0 ~ 1 범위로 Convert해주는 Sigmoid와 위 -log 함수를 Loss함수로 정의하여 사용하면 확률이 낮으면 큰 Loss를, 확률이 높으면 0에 가까운 Loss를 부여하여 최적화를 위해 알맞은 의미로서 사용될 수 있다.
- 그렇다면, Loss는 1이 되는 경우에 대한 Loss, 0이 되는 경우에 대한 Loss의 합이 최종 Loss가 될 것이다.
- ```-Y_for1(log(P_for1)) + (-Y_for0(log(P_for0))``` 이것이 1과 0이 되는 경우에 대한 Loss로써 사용될 수 있는 것이다.
- 통상적으로 ```-[Y*(log(P)) + (1-Y)*log(1-P)]``` 이라하는 것이 Binary Cross Enropy Loss에 대한 수식인데, 이것이 위에서 말한 것과 같은 의미이며 표현만 다른 것이다.
  - 여기서 사용한 Y가 1이 되는 것으로써에 대한 값이며, P도 Y가 1이 되기 위한 확률 이므로 1에서 - 한 것이 0에대한 것이다. Binary 확률 이므로 0을위한 확률 + 1을위한 확률 = 1 이기 때문이다.

<div align="center">

<img width="611" alt="image" src="https://github.com/ChaejinE/DeepLearning/assets/69780812/1f169467-2ae7-46c7-8a40-7d035cdf2469">

</div>
- 그런데, 보통 Batch 형태로 계산 중이므로 위 Loss는 모든 batch에 대해 Mean 값을 얻어서 사용한다. 