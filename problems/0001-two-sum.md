# 1. Two Sum

- **Difficulty (난이도)**: Easy
- **Key concepts (핵심 개념)**: [Hash Map & Counter](../concepts/hash-map-counter.md), [Time Complexity (시간복잡도)](../concepts/time-complexity.md)

## Problem (문제)
Given an array `nums` and an integer `target`, return the **indices** of the two numbers that add up to `target`. Exactly one answer exists, and you may not use the same element twice.

배열 `nums`와 정수 `target`이 주어질 때, 더해서 `target`이 되는 두 수의 **인덱스**를 반환한다. 답은 정확히 하나이고, 같은 원소를 두 번 쓸 수 없다.

```
Input: nums = [2,7,11,15], target = 9  →  Output: [0,1]   (2 + 7)
Input: nums = [3,2,4],     target = 6  →  Output: [1,2]   (2 + 4)
Input: nums = [3,3],       target = 6  →  Output: [0,1]   (3 + 3)
```

## My First Attempt (처음 내 답)
```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        for i in nums:
            for j in nums:
                if i + j == target:
                    x = nums.index(i)
                    y = nums.index(j)
                    output=[]
                    output.append(x)
                    output.append(y)
                    return output
```

Actual results (실제 결과):
| Input | My output (내 답) | Expected (정답) |
|---|---|---|
| `[2,7,11,15], 9` | `[0, 1]` ✅ | `[0, 1]` |
| `[3,2,4], 6` | `[0, 0]` ❌ | `[1, 2]` |
| `[3,3], 6` | `[0, 0]` ❌ | `[0, 1]` |

## What Went Wrong (틀린 점)
- **Same element used twice**: both loops start from the beginning, so `i` and `j` can be the same element (`3 + 3` using index 0 twice)
  - **같은 원소를 두 번 사용**: 두 반복문이 모두 처음부터 돌아서 `i`, `j`가 같은 원소일 수 있음 (인덱스 0의 3을 두 번 씀)
- **`nums.index(x)` returns the FIRST position only**: with `[3,3]`, both `index(3)` calls return `0`
  - **`nums.index(x)`는 첫 번째 위치만 반환**: `[3,3]`에서 `index(3)`은 둘 다 `0`
- Looping by **value** loses the position → loop by **index** when the answer is an index
  - **값**으로 돌면 위치 정보를 잃음 → 답이 인덱스면 **인덱스**로 돌기
- O(n²) nested loops (+ `index` is O(n) itself)
  - 이중 반복문 O(n²) (+ `index`도 O(n))
- Minor: `output = []` + two `append`s can just be `return [x, y]`
  - 사소한 것: `return [x, y]` 한 줄이면 됨

## Fixed Version of My Idea (의도대로 고친 답) — Nested Loops, O(n²)
```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        for i in range(len(nums)):
            for j in range(i + 1, len(nums)):   # start after i → never the same element (i 다음부터 → 같은 원소 X)
                if nums[i] + nums[j] == target:
                    return [i, j]
```

## Better Solution (더 좋은 답안) — Hash Map, O(n)
```python
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        seen = {}                          # value → index (값 → 인덱스)
        for i, x in enumerate(nums):
            need = target - x              # the partner I need (필요한 짝)
            if need in seen:               # have I seen my partner? (짝을 본 적 있나?)
                return [seen[need], i]
            seen[x] = i                    # record myself AFTER checking (확인한 뒤에 나를 기록)
```

Trace (따라가기): `nums = [3,2,4], target = 6`
| i | x | need | seen (before) | Result |
|---|---|---|---|---|
| 0 | 3 | 3 | `{}` | not found → `{3: 0}` |
| 1 | 2 | 4 | `{3: 0}` | not found → `{3: 0, 2: 1}` |
| 2 | 4 | 2 | `{3: 0, 2: 1}` | found! → `[1, 2]` ✅ |

Why check **before** recording? With `[3,2,4], 6`, recording 3 first and then looking for 3 would pair index 0 with itself.

왜 기록 **전에** 확인할까? 먼저 기록하면 `x = 3`일 때 `need = 3`을 자기 자신에서 찾아버림.

## Takeaways (배운 점)
- **"Find a pair that sums to X" → for each x, look up `target - x` in a dict**
  - **"합이 X가 되는 쌍 찾기" → 각 x마다 `target - x`를 dict에서 찾기**
- dict can store **value → index**, not just counts
  - dict는 개수뿐 아니라 **값 → 인덱스**도 저장 가능
- When the answer is an index, use `enumerate` / `range(len())`, not `list.index()`
  - 답이 인덱스면 `list.index()` 말고 `enumerate` / `range(len())`
- Inner loop `range(i + 1, ...)` prevents using the same element twice
  - 안쪽 반복을 `i + 1`부터 → 같은 원소 중복 사용 방지
