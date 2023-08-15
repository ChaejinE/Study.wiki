# [Bubble Sorting](https://youtu.be/s3FdRKHTp_o)
- Sorting의 핵심아이디어가 코딩 테스트의 직관적 느낌에 도움을 준다.
  - Sorting을 아는게 중요한게 아님.

```
9 3 5 7 1
3 9 5 7 1
3 5 9 7 1
3 5 7 9 1
3 5 7 1 9
```
- Bubble로 두 수를 가뒀다고 생각각하여 처음에는 9, 3을 비교하여 앞의 숫자보다 뒤의 숫자가 더 작은 경우 Swap 해준다.

```
3 5 7 1 9 (3, 5)
3 5 7 1 9 (5, 7)
3 5 1 7 9 (7, 1 - Swap !)
```
- 큰 숫자들이 점점 뒤로 넘어간다.
- Time Complexity : O(n^2) avg
- **Stable Sorting**이다.
  - Sorting에서 Stable이냐 아니냐는 중요한 속성이다.
  - 같은 기준에서 값들이 정렬 순서가 유지되지 않는 것을 말한다.

# [Insertion Sorting](https://youtu.be/TyF-UHnoqw4)
```
9 3 5 7 1 (3 ? - 9앞에)
3 9 5 7 1 (5 ? - 3, 9 사이)
3 5 9 7 1 (7 ? - 5, 9 사이)
3 5 7 9 1
1 3 5 7 9
```
- 두번째 원소부터 자신이 앞의 원소들 중 어디로 들어가야하는지 O(n)으로 탐색하여 판단 후 삽입한다.
- TimeComplexity : O(n^2)
- Stable

# [Selection Sorting](https://youtu.be/AWEevNhJVjs)
```
3 5 9 1 7
1 5 9 3 7
1 3 9 5 7
1 3 5 9 7
1 3 5 7 9
```
- 원소를 순회하면서 해당 번째에 들어가야할 숫자를 찾는 알고리즘이다.
- 첫 번째자리에 올 숫자는 가장 작은 값 1 을 찾아 Swap (3, 1)
- 두 번째자리에 올 숫자는 5, 9, 3, 7 중에 가장 작은 값 3 을 찾아 Swap (5, 3)
- 이렇게 n 번째 자리에 올 숫자를 Swap 해준 다음 범위에서 찾아 Selection하여 Swap 한다.
- Time Complexity : O(n^2)
- Unstable

```
7a 7b 5a 5b 3c
Selection Sorting !
3c 5a 5b 7b 7a
```
- 7a 7b가 7b 7a로 기존 정렬이 유지되지 않아 Stable하지않다.

# [MergeSort]()
- Recursive Implementation이 더 쉽다.

```
7 3 1 | 5 6 4 2
7 | 3 1 | 5 6 | 4 2
7 | 3 | 1 | 5 | 6 | 4 | 2
7 | 1   3 | 5   6 | 2   4
1   3   7 | 2   4   5   6
1   2   3   4   5   6   7
```
- Recursive하게 반으로 나눠나가면 원소가 1개가 될 때까지 쪼개진다.
- 두 섹션마다 Merge 시, Two Pointer를 통해 Merge 해 나간다.
- Time Complexity : O(nlogn)
- Stable

# [Quick Select](https://youtu.be/n4zBdbVaMgE)
- n 번째로 큰 수 찾기
  - 전체 정렬 후 뒤에서 2번째 return O(nlogn)
  - Heap 사용 시 O(nlogk)
- pivot을 두고 그 보다 작은 값들을 좌측에 몰아두고, 큰 값들을 우측에 몰아둔다.

```
3 5 9 1 2 4 7

1 2 3 |4| 5 7 9
```
- 뒤에서 두번째 값으로 pivot이 4가된다.
- Partitioning 개념이다.

```
3 5 9 1 2 4 7
3 5 9 1 2 7 4 (4, 7 Swap)
3 2 9 1 5 7 4 (2, 5 Swap)
```
- pivot으로 잡은 4를 맨 마지막과 Swap
- pointer 2개를 두고, 맨 앞, 맨 뒤로 각각 배치한다.
- 맨 앞 포인터는 pivot보다 작으면 증가 크면 stop
- 맨 뒤 포인터는 Pivot보다 크면 감소 작으면 stop
- 둘 다 stop일 때 Swap 이후 반복
- 포인터들이 엇갈리면 Break 한다.
- 이를 수행하면 엇갈린 지점을 기준으로 좌측에는 Pivot보다 작은 값이, 우측에는 Pivot보다 큰 값들이 위치하게 되며 맨 뒤 포인터와 Pivot을 Swap 해주면 된다.
- 만약 2번째로 큰수를 알게되는 것이라면, 오른쪽 부분을 Partioning을 반복하면, 최종 Pivot이 구하고자하는 것이 될 것이다.
- Worst : O(n^2), Best : O(n), Avg : O(n)

# [Quick Sort](https://youtu.be/slL5GQNHYx8)
- Partitioning을 통한 Sorting
  - Partitioning : ```smaller``` < Pivot < ```bigger```

```
7 3 4 2 5 1
7 1 4 2 5 3 (Pivot을 3으로 잡고 맨 마지막 원소와 Swap)
p1      p2

[2 1] 3 [7 5 4]
[1 2] 3 [4 5 7]
```
- p1이 pivot보다 작으면 오른쪽으로 이동, p2가 pivot보다 크면 왼쪽으로 이동하면서 그렇지 않은 경우 멈춰서 둘다 멈춰있으면 p1, p2를 swap 한다. 이는 p1, p2가 엇갈릴 때까지 반복되며 엇갈리면 p1과 pivot은 swap한다.
- 마지막으로 swap한 Index를 기준으로 왼쪽은 Pivot보다 작은 값들, 오른쪽은 Pivot보다 큰 값들이 모여있을 것이다.
- 각 Pivot의 왼쪽 오른쪽을 Recursive하게 위 방식으로 Partitioning을 진행하면 정렬이 된다. 이게 Quick Sort다.

```
[ 7 3 4 2 5 1 ]
[ ...       7 ]
[ ...     5 7 ]
...
```
- Worst Case : Pivot을 계속 잘 못 잡는 경우
- Pivot을 마지막으로 Swap해서 위치시키면 Partitioning이 안될 수 있다.
- 이러면 Worst Case는 O(n^2)의 Time Complexity가 된다.

```
[ 7 3 4 2 5 1 ]
[ [...] 4 [...] ]
...
```
- Best Case : Pivot을 잘 잡아서 절반 Size로 Partitioning이 되는 경우
- Time Complexity : O(nlogn), n번의 Partitioning Procedure(Sliding + Swap), logn 번의 Partitioning Process 수행
- **Quick 정렬은 Unstable하다.**