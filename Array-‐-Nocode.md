# Reference
- [Arrays](https://youtube.com/playlist?list=PLDV-cCQnUlIYFOXYzqLoXnEye4WxDa_30)

# Array ?
- 데이터들이 연속적으로 이어져서 Random Access를 지원하는 자료구조다.
- Random Access는 **Index Approach**로 데이터에 바로 접근할 수 있게 해준다.

## Sorting
- 기본적으로 O(nlogn)
- Stable : merge sort
- Unstable : quick, heap
- stable sort는 정렬되더라도 원래 순서를 유지해지지만 unstable sort는 그렇지 않다.

## Search
- O(n)
- 정렬된 경우, binary search : O(logn)

## 2D, N-D

# Binary Search
- 가리키는 index 3가지를 선정한다.
  - left, right, pivot(left + right / 2)
- target이 pivot의 숫자보다 크면 pivot의 오른쪽에 있을 가능성이 높으므로 left를 pivot의 오른쪽으로, 옮긴 후 pivot을 업데이트 해주는데 target이 pivot의 숫자보다 작으면 반대로 하면된다.
- left, right가 서로 위치가 바뀌면서 지나쳐지면, 종료

# [move zeros](https://www.youtube.com/watch?v=9_PnAyVVl8M&list=PLDV-cCQnUlIYFOXYzqLoXnEye4WxDa_30&index=4) - [leetcode](https://leetcode.com/problems/move-zeroes/)
- 0을 오른쪽 끝으로 몰아주는 문제
- bubble swap 시 O(n^2)
- 0과 0이아닌 수를 두개의 index 또는 포인터로 가리키고, 알고리즘을 설계해 swap하는 것이 핵심이다.

# [Find pivot Index](https://youtu.be/6gQm5De94aU) - [leetcode 724](https://leetcode.com/problems/find-pivot-index/description/), [leetcode 209](https://leetcode.com/problems/minimum-size-subarray-sum/)
- sliding 문제, pivot의 왼쪽 합과 오른쪽의 합이 같은 pivot을 찾는 문제
- 보통의 풀이는 O(n^2)
- 오른쪽으로 이동할 때마다 right sum은 처음 전체 sum에서 pivot을 빼주고 left sum은 pivot을 더해주며 비교한다.
- 209번 같은 경우 subarray의 개념을 잘 숙지 못해 꽤나 시간이 걸릴 수 있다. [Subarray, Subsequences, Subset](https://www.geeksforgeeks.org/array-subarray-subsequence-and-subset/)의 개념을 잘 숙지하고 있는게 실수 방지에 좋다.

# [Sort Colors](https://youtu.be/VJWUWolxHu0) - [leetcode 75](https://leetcode.com/problems/sort-colors/description/)
- in-place swap O(n)을 통한 정렬 방법
- Pivot이 되는 포인터를 다루는 퀵정렬과 원리가 유사하다.
- 이동 하는 포인터와 찾고있는 값에 대한 포인터들을 두고, 그 포인터를 기준으로 왼쪽 오른쪽이 그 값들로 채워지도록 하면된다. (Partitioning)

# [Merge Sorted Array](https://youtu.be/V2Pd8DAHXQw) - [leetcode 88](https://leetcode.com/problems/merge-sorted-array/description/)
- 두 어레이를 합쳐서 sorted array를 만드는 문제다.
- 두 어레이의 마지막 포인터들을 통해 미리 확보되어있는 자리에 서로 더 큰 숫자들로 채워나가면 새로운 array를 만들지 않고, merge sorted array를 만들 수 있다.
- index를 통해 접근하는 사고력이 필요하다.
- O(n+m)의 시간 복잡도, O(1)의 공간 복잡도

# [Find Peak Element](https://youtu.be/zChSh4yOOCg) - [leetcode 162](https://leetcode.com/problems/find-peak-element/)
- 보통 주변 값(n-1, n+1)보다 큰 값을 Peak로 정의한다.
- O(n)으로 순회하면서 주변 값에 대한 비교를 통해 찾아내도된다.
- 하지만, O(logn)의 시간 복잡도를 성취할 수 있다. - 배열을 새로운 시각으로 보게하는 문제다.
  - O(logn)은 binary search 개념으로 풀어야만 나올 수 있다.

# [Merge Intervals](https://youtu.be/S9eQ6DIBPqg) - [leetcode 56](https://leetcode.com/problems/merge-intervals/description/)
- Intervals의 첫 번째 숫자로 Sorting 하여 해결 O(nlogn)

# [Shortest Unsorted Continuous Subarray](https://youtu.be/BmLLbuumuww) - [leetcode 581](https://leetcode.com/problems/shortest-unsorted-continuous-subarray/)
- 맨 처음 떠올릴 수 있는 것은 O(nlogn)의 정렬 후 다른 부분의 interval을 구하면 된다.
  - O(nlogn)의 시간 복잡도와 O(n)의 공간 복잡도를 갖는다.
- 주어진 문제를 그래프로 표현하면, O(n)의 시간 복잡도로 해결 가능하다.
  - 그래프로 표현하면, 맨 앞에서 하강 - 상승 하는 변곡점 중 가장 작은 값을(O(N)) 이전 위치에서 어디에 둘 것인지(O(N)), 맨 뒤에서 상승 - 하강 하는 변곡점 중 가장 큰 값(O(N))을 이전 위치에서 어디에 둘 것인지(O(N)) sorting의 interval로 간주할 수 있다.
  - O(N) + O(N) + O(N) + O(N) = 4O(N)의 Time Complexity

# [Find a duplicate number](https://youtu.be/k6rsok-7zNA) - [leetcode 287](https://leetcode.com/problems/find-the-duplicate-number/description/)
- 중복된 숫자가 있으면 그 숫자를 return하는 문제
- O(nlogn) 방법 : sorting(O(nlogn) 후 2개의 서로 인접한 Pointer의 값이 동일한지 확인(O(n))
- O(n) 방법 : 각 Number에 대한 Counting array를 통해 개수 Update 시, Count value가 1 이상인지를 확인하여 찾는다. (Marking 방법)
  - Space Complexity가 O(n)이 된다.
  - Space Complexity가 O(1)이 되면 중급 난이도로 급상승된다.
- Space Complexity가 O(1)인 방법 : 해당 Number에 대한 Index에 -와 같은 것으로 Marking 한다.
  - 예를들어 1, 2, 3, 4, 2 의 array의 경우, 처음에 1 값을 1번 인덱스의 값 2에 -를 곱해서 -2로 만들어주고, 다음 -2에서 절대값으로 2번 Index에 똑같이 적용하여 -3을 만들고,.. 하다보면 4번 Index의 값인 2를 만나 2번 Index를 확인하면, -3이 되어있을 것이므로 2라는 값이 한번 Marking,즉 있었던 값이구나라는 것을 알 수 있다.
- 이 문제는 Array의 값들을 Index로 본다는 기법, -1을 곱하는 marking 방법을 알게 해준다.
- 추가로 그래프문제로 봤을 때에는 Cycle 발생을 통해 알 수 있다.

# [2sum, 3sum, 4sum](https://youtu.be/OYQOe76Zc5I) - [leetcode 1](https://leetcode.com/problems/two-sum/description/), [leetcode 15](https://leetcode.com/problems/3sum/description/), [leetcode 259[primeum]](), [leetcode 16](https://leetcode.com/problems/3sum-closest/description/), [leetcode 18](https://leetcode.com/problems/4sum/description/)
## 2sum
- O(nlogn) 방법 : sorting(O(nlogn) 후 start, end 두 포인터들을 둬서 두 수의 합이 큰지 작은지에 따라 start, end 포인터를 움직임인다.(O(n))
  - sort를 counting sort를 사용하면 O(n)으로 최적화 가능
  - 미리 정렬되어있다면 위 two sum pointer 방법을 이용해 target sum을 찾는 방법이 알맞다.
- target을 찾았을 때에는 시작 인덱스를 증가시키고, 끝 인덱스를 감소 시키는 점을 잊지말자.
## 3sum
- 3개의 pointer를 두고 합이 target sum을 찾는 문제
- O(n^2) : 정렬 후 1개 pointer를 고정하고 2sum을 그대로 적용하면 된다.
- 15번 문제의 경우, 중복 검사를 위해 O(n)을 할애할 필요없이 set을 이용해 O(logn)을 사용하여 최적화 할 수 있다.
## 4sum
- 위 문제들에서 고정되어야하는 포인터, 움직이는 포인터가 적용되는 것은 그대로다. (O(n^3))
---
- Hash를 사용해도되지만, Hash를 사용하지 않는 방법으로서 2sum, 3sum, 4sum 방법이 있다.

# [Rotate Image](https://youtu.be/m340QHYvFXI) - [leetcode 48](https://leetcode.com/problems/rotate-image/description/)
- 시계방향 90도 회전 문제 (Rotation의 탈을 쓴 Index 이해력 문제)
- new matrix에 두는 방식은 공식을 유도하면 된다.
<div align="center">

<img width="1136" alt="image" src="https://github.com/ChaejinE/CodingTest/assets/69780812/90231aec-b48f-4f02-a431-1d2ff9b74608">

</div>

- 빨강은 빨강, 파랑은 파랑, 주황은 주황으로 이동한다.

<div align="center">

<img width="480" alt="image" src="https://github.com/ChaejinE/CodingTest/assets/69780812/01660c84-ac7e-487e-ac12-6148108b315c">

</div>

- 즉, 가로 축을 X, 세로 축을 Y라고하면, 파란색이 Old_Y Index들을 의미하게 되고, 빨간색이 New_X Index들을 의미하게 된다.
- 초록색색은 New_Y Index가 된다.

```
New_X = -Old_Y + 2
New_Y = Old_X
```
- 굳이 식을 만들자면 저런식으로 되는 것이다. 물론, 2중 for 루프로 처리해야면서 New Matrix에 Copy를 해야된다.
- 저기서 const 값인 2는 n - 1 의 값이다. (Index가 0부터시작하므로)
- in-place 문제로 변경되면 어려워진다.

<div align="center">

<img width="478" alt="image" src="https://github.com/ChaejinE/CodingTest/assets/69780812/73016440-bf3e-46e0-b7ae-b181ba5b49b6">

</div>

- 동시에 4 그룹의 픽셀이 Rotation 된다는 점을 이용한다. nxn 일 때, n/2 X (n+1)/2 가 동시에 움직이는 것이 확인된다.

<div align="center">

<img width="1150" alt="image" src="https://github.com/ChaejinE/CodingTest/assets/69780812/1be7dc7a-27aa-4084-bbeb-50c52a8e5ef4">

</div>

- 4x4의 예시를 보아도 그렇다. 물론 코드에서는 tmp를 이용해 첫 번째 값에 대한 memory를 저장해두고, 나머지를 inplace해야된다.