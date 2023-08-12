# Reference
- https://youtu.be/fqDjqJp6EZ8

# Cross Entropy
- Multi Class Classification의 Loss Function
- Binary에서는 Sigmoid를 Activation Function으로 사용후 Binary Cross Entropy를 사용했다.

<div align="center">

<img width="444" alt="image" src="https://github.com/ChaejinE/DeepLearning/assets/69780812/5a4182e5-37f8-4939-be2c-655b697b054c">

</div>

- Binary Classification과 다르게 output의 neuron이 여러개이며 -무한대 ~ 무한대의 값(확률 값)을 갖을 수 있다.
- 이 때, 확률 값으로 나타내기 위해서 Softmax 라는 Activation Function을 이용한다.

<div align="center">

<img width="289" alt="image" src="https://github.com/ChaejinE/DeepLearning/assets/69780812/ac07ecb3-c988-47c8-ad2f-fc749b0aa0e4">

</div>

- 위는 **Softmax Function**의 정의이며 **Exponential은 모든 값을 양수로 바꾼다는 의미**다.

<div align="center">

![image](https://github.com/ChaejinE/DeepLearning/assets/69780812/fa53e81b-55bc-4470-9a5a-b97f20031de7)

</div>

- 위는 Cross Entropy의 정의지만, 구체적으로 딥러닝에서 계산되는 것은 해당 one-hotencoded label과 logit에 log를 취한 값을 곱하여 해당 레이블에 대한 확률값을 구해 batch에 대한 평균을 내어 Loss를 계산한다. 

<div align="center">

| About 0 logit | About 1 logit | About 2 logit |
| --- | --- | --- |
| -0.5 | 2 | 1 |
| ... | ... | ... |

</div>

- output neuron에서 logts이 위와 같다고 해보자.

<div align="center">

| About 0 exp | About 1 exp | About 2 exp |
| --- | --- | --- |
| 1.6 | 7.4 | 2.1 |
| ... | ... | ... |

</div>

- exponential을 취해준 값은 모두 위와 같이 양수가 된다.

<div align="center">

| About 0 softmax | About 1 softmax | About 2 softmax |
| --- | --- | --- |
| 0.14 | 0.67 | 0.19 |
| ... | ... | ... |

</div>

- Softmax의 정의대로 exp 값에 모든 값의 합으로 나눠주면 모든 값의 합이 1인 확률 값으로 나타내어진다.

<div align="center">

| About 0 onehot | About 1 onehot | About 2 onehot |
| --- | --- | --- |
| 0 | 0.67 | 0 |
| ... | ... | ... |

</div>

- 만약 위 Input 데이터에 대한 ground truth가 1 Class여서 [0, 1, 0]의 원핫인코딩을 갖게 된다면 위 처럼 계산이되어 Summation한 것이 최종 Output이 되고, Loss Function의 Input이 될 것이다.
- Loss Function에 대한 Output의 mean 값이 현재 학습에 대한 Loss가 된다.

```python

def custom_cross_entropy_loss(output, ont_hot_label):
    exp_output = torch.exp(output)
    total = torch.sum(exp_output, dim=1, keepdim=True)
    softmax_output = exp_output/total
    log_prob = - torch.log(softmax_output)
    nll = (log_prob * ont_hot_label).sum(dim=1)
    return torch.mean(nll)
```
- one-hot encoding에 대한 pytorch code다.
- 다만, custom을 만들기 보다는 Pytorch에서 제공하는 cross entropy loss를 사용하는 것이 안전하고 빠르다. 예를들어, exp 계산 시 매우 큰 값에 대해 Inf 값이 나올 텐데, 이에 대해 예외 처리를 잘 해놓고, 기법들이 잘 되어있으므로 믿고 쓰자.

```python
import torch.nn as nn

loss_fn = nn.CrossEntropyLoss()
```


# Multi Class Classification
- Binary Classification과 매우 유사하며 output neuron이 여러개이고, Softmax를 사용한다는 점이 큰 차이점이다.
