# 347. Top K Frequent Elements

- **Difficulty (난이도)**: Medium
- **Key concepts (핵심 개념)**: [Hash Map & Counter](../concepts/hash-map-counter.md), [Bucket Sort (버킷 정렬)](../concepts/bucket-sort.md), [Time Complexity](../concepts/time-complexity.md)
- **Builds on (이어지는 문제)**: [242. Valid Anagram](0242-valid-anagram.md) (counting / 개수 세기)

## Problem (문제)
Given an integer array `nums` and an integer `k`, return the `k` most frequent elements, in any order.
Follow-up: time complexity must be better than O(n log n).

정수 배열 `nums`와 정수 `k`가 주어질 때, 가장 많이 나온 원소 `k`개를 반환한다. 순서는 상관없다.
후속 질문: O(n log n)보다 빨라야 한다.

```
Input: nums = [1,1,1,2,2,3], k = 2              →  Output: [1,2]
Input: nums = [1], k = 1                        →  Output: [1]
Input: nums = [1,2,1,2,1,2,3,1,3,2], k = 2      →  Output: [1,2]
```

## My First Attempts (처음 내 답)
Attempt 1 (시도 1, unfinished / 미완성):
```python
class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        count={}
        for c in list:
            count[c]=count,get(c,0)+1
```

Attempt 2 (시도 2):
```python
from collections import Counter

class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        c = Counter(nums)
        a = c.most_common(1)
        return [a,k]
```
Actual output for `[1,1,1,2,2,3], k=2` (실제 결과): `[[(1, 3)], 2]` ❌ (expected `[1, 2]`)

## What Went Wrong (틀린 점)
Attempt 1:
- `for c in list` → `nums` (same mistake as #217! / 217번과 같은 실수!)
- `count,get` → `count.get` (comma vs dot / 쉼표가 아니라 점)
- Counting is only step 1; still need to pick the top k (개수 세기는 1단계일 뿐, 상위 k개를 골라야 함)

Attempt 2:
- `most_common(1)` → only the top **1**. Should be `most_common(k)`
  - `most_common(1)`은 상위 **1개**만 → `most_common(k)`
- `most_common` returns **(value, count) tuples**: `[(1, 3), (2, 2)]` → need values only
  - `most_common`은 **(값, 개수) 튜플** 리스트를 돌려줌 → 값만 꺼내야 함
- `return [a, k]` puts the whole list and `k` itself into a new list → `[[(1, 3)], 2]`
  - `k`는 "몇 개"라는 뜻이지 답에 넣는 값이 아님

## Solution 1 (풀이 1) — Counter.most_common, O(n log k)
```python
from collections import Counter

class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        count = Counter(nums)                          # {1: 3, 2: 2, 3: 1}
        return [x for x, f in count.most_common(k)]    # [(1,3),(2,2)] → [1, 2]
```
`[x for x, f in ...]` = list comprehension: take `x` from each `(x, f)` pair.

리스트 컴프리헨션: 각 `(값, 개수)` 쌍에서 값 `x`만 꺼내서 새 리스트로.

## Solution 2 (풀이 2) — Sort by Count, O(n log n)
```python
from collections import Counter

class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        count = Counter(nums)
        ordered = sorted(count, key=lambda x: count[x], reverse=True)  # by count, high → low
        return ordered[:k]
```
Easy to read, but does **not** meet the follow-up (O(n log n) is not *better* than O(n log n)).

읽기 쉽지만 후속 조건(O(n log n)보다 빠르게)은 **만족하지 못함**.

## Solution 3 (풀이 3) — Bucket Sort, O(n) ⭐
```python
from collections import Counter

class Solution:
    def topKFrequent(self, nums: list[int], k: int) -> list[int]:
        count = Counter(nums)
        buckets = [[] for _ in range(len(nums) + 1)]   # index = frequency (칸 번호 = 등장 횟수)
        for x, f in count.items():
            buckets[f].append(x)                       # put x in the "f times" bucket

        result = []
        for f in range(len(buckets) - 1, 0, -1):       # from most frequent down (많은 쪽부터)
            for x in buckets[f]:
                result.append(x)
                if len(result) == k:
                    return result
```

Trace (따라가기): `nums = [1,1,1,2,2,3], k = 2`
```
count   = {1: 3, 2: 2, 3: 1}
buckets = [ [], [3], [2], [1], [], [], [] ]
  index:    0    1    2    3   4   5   6
```
| f (high → low) | bucket | result |
|---|---|---|
| 6, 5, 4 | `[]` | `[]` |
| 3 | `[1]` | `[1]` |
| 2 | `[2]` | `[1, 2]` → len == k → return ✅ |

Why size `len(nums) + 1`? A number can appear at most `n` times → indices `0 ~ n`.

왜 크기가 `n + 1`? 한 숫자는 최대 n번 나올 수 있음 → 칸 0 ~ n 필요.

## Takeaways (배운 점)
- **"Top k most frequent" → count first (Counter), then pick**
  - **"가장 많이 나온 k개" → 먼저 세고(Counter), 그 다음 고르기**
- `most_common(k)` returns `(value, count)` tuples → extract with `[x for x, f in ...]`
  - `most_common(k)`는 `(값, 개수)` 튜플 → 값만 꺼내기
- Counts are bounded by n → use counts as **list indices** (bucket sort) to avoid sorting
  - 개수는 최대 n → 개수를 **리스트 칸 번호**로 쓰면 정렬 없이 O(n)
- Read the parameters: `k` tells *how many*, it's not part of the answer
  - `k`는 "몇 개"를 알려주는 값이지 정답에 넣는 값이 아님
