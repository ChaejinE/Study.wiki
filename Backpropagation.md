# Reference
- [딥러닝 backpropagation 역전사](https://youtu.be/3mz-g9s-l1A)

# Backpropagtion
- ax^3 + bx^2 + cx + d -> 미분 -> 3ax^2 + 2bx + c 의 기초적인 미분 방식과 dz/dx = dy/dx * dz/dy의 Chain Rule을 알아야된다.
- 간단한 수식인 Loss Function = (ax - y)^2 이라고 설정했을 때를 예시로 Backpropagation을 알아본다.
- 하나의 데이터에 대해 x = 2, y = 3, a = 3 이라는 값이라는 것을 알고 보자.
- 최소 Loss를 갖게하는 직선을 구하는 것은 dLoss/da를 최소로하는 것을 찾는 것이므로 여기에서도 목표는 dLoss/da를 찾아서 비교하면서 앞에서 Regression에서 적용했던 경사 하강법을 적용하는 것이다.

```
a -
    \
     - ax -
    /      \
x -         \
             \
              - ax - y -> (ax - y)^2 (Loss = 9, dLoss/dLoss = 1 )
             /
         y  -
```
- 먼저 위와 같은 그래프를 생각해보자. Loss = (ax-y)^2
- 기울기 dLd/da를 구하기 위해서는 맨 마지막 dLoss/dLoss 부터 그래프를 거꾸로 Chain Rule을 적용하여 미분해야된다.
  - ax-y = z 라고하면, dL/dz의 값을 구해보자. **dL/dz** = d/dz(z^2) = 2z = 2(ax-y) = 2(3*2-3) = **6** 이다.
  - 이어서, ax를 k라고하면, **dL/dk** = dL/dz * dz/dk = 6 * dz/dk = 6 * (k-y)/dk = 6 * 1 = **6** 
  - 이어서, **dL/da** = dL/dk * dk/da = 6 * dk/da = 6 * d(ax)/da = 6 * x = 6 * 2 = **12**
- 위 과정을 통해 dL/da = 12인 것을 알 수 있게 되는 것이다. 이 값을 통해 경사하강법으로 dL/da가 최소화되는 a를 iterative하게 최적화하여 찾아나가야되는 것이다
---
- 딥러닝에서는 a와 같은 파라미터가 수백만가지다.