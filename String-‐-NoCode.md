# [KMP, Robin-Kurp](https://youtu.be/UcjK_k5PLHI) - [leetcode 28](https://leetcode.com/problems/find-the-index-of-the-first-occurrence-in-a-string), [leetcode 796](https://leetcode.com/problems/rotate-string/description/)
- String Matching 은 O(n)의 시간복잡도이다.

## KMP
- 문자가 반복되는 패턴을 알아내자 !
- Index를 저장하면서 해당 Index 전까지 **반복**된다는 정보를 담는다.
```
a a a a b
0 1 2 3 0
```
- example 1
```
a b c a b d
0 0 0 1 2 0
```
- example 2
- 어느 Index 전까지 반복된다는 정보를 통해 반복되는 부분을 제외하고 탐색하여 탐색하는 시간 복잡도를 줄인다.

```
a b c a b d
0 0 0 1 2 0
```
- Pattern 구하기

```
d a b c a b k a b c d a b d
a b c a b d        (1) # mismatch
  a b c a b d      (2) # mismatch : d - k, k 이전 원소b의 Pattern Index = 2 
      a b c a b d  (3) # 2번 Index부터 다시 매칭
```

## Robin-Kurp(Rolling-Hash)
- 먼저, Input의 Hash를 구한다. Input의 size와 동일한 Window로 Sliding Matching을 한다.
- Sliding Window를 Hashing 비교 및 Hash 충돌을 대비한 매칭으로 해결한다.

# [Palindrome](https://youtu.be/Yjgmw3rMof4) - [leetcode 125](https://leetcode.com/problems/valid-palindrome/description/), [leetcode 680](https://leetcode.com/problems/valid-palindrome-ii/description/)
- 앞에서나 뒤에서 읽어도 같은 것
- 스페이스(' '), ?와 같은 특수문자에 대해 필터링해야하면, 문자열의 [아스키코드](https://ko.wikipedia.org/wiki/ASCII)를 아는 것이 중요할 수 있다.
- 보통 투 포인터의 String Matching으로 해결되며 꼬아놓았을 때, 어떻게 해야 String Matching으로 만들어서 풀어낼지에대한 아이디어를 찾아야된다.

