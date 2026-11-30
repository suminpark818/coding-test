# 242. Valid Anagram [Link](https://leetcode.com/problems/valid-anagram?envType=problem-list-v2&envId=22fmu8yh)

- **Difficulty (난이도)**: Easy
- **Key concepts (핵심 개념)**: [Hash Map & Counter](../concepts/hash-map-counter.md), [Time Complexity (시간복잡도)](../concepts/time-complexity.md)

## Problem (문제)
Given two strings `s` and `t`, return `True` if `t` is an anagram of `s`, and `False` otherwise.

두 문자열 `s`, `t`가 주어질 때, `t`가 `s`의 애너그램(같은 글자들을 순서만 바꾼 것)이면 `True`, 아니면 `False`를 반환한다.

```
Input: s = "anagram", t = "nagaram"  →  Output: true
Input: s = "rat",     t = "car"      →  Output: false
```

## My First Attempt (처음 내 답)
```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        for i in range(len(s)):
            for j in range(len(t)):
                if i == j :
                    return True
        return False
```

## What Went Wrong (틀린 점)
- `i`, `j` are **indices (numbers)**, not characters → should compare `s[i]` and `t[j]`
  - `i`, `j`는 **인덱스(숫자)**지 글자가 아님 → 비교하려면 `s[i]`, `t[j]`
- At the very first step `i = 0`, `j = 0` → `0 == 0` → always returns `True` (even for "rat" / "car")
  - 첫 바퀴에서 `i = 0`, `j = 0` → `0 == 0` → 무조건 `True` 반환 ("rat" / "car"도 True)
- Even comparing characters, "one matching character" ≠ anagram. Anagram means **every character appears the same number of times**
  - 글자를 비교해도 "같은 글자 하나 있음" ≠ 애너그램. 애너그램은 **모든 글자의 개수가 같아야** 함
  - e.g. `s = "aab"`, `t = "abb"` → both have `a` and `b`, but counts differ (a:2,b:1 vs a:1,b:2)
- Returning `True` as soon as one thing matches is a common trap → return `True` only after checking **everything**
  - 하나 맞았다고 바로 `True` 반환하는 건 흔한 실수 → `True`는 **전부 확인한 뒤**에

## Solution 1 (풀이 1) — Sort, O(n log n)
```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        return sorted(s) == sorted(t)
```
Same characters in sorted order → identical lists.

정렬하면 같은 글자들은 똑같은 순서가 됨. `sorted("nagaram")` → `['a','a','a','g','m','n','r']`

## Solution 2 (풀이 2) — Count with dict, O(n)
```python
class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        if len(s) != len(t):           # different length → impossible (길이 다르면 불가능)
            return False

        count = {}
        for c in s:
            count[c] = count.get(c, 0) + 1   # +1 for s (s의 글자는 +1)
        for c in t:
            count[c] = count.get(c, 0) - 1   # -1 for t (t의 글자는 -1)

        for v in count.values():
            if v != 0:                 # any leftover → not an anagram (남은 게 있으면 X)
                return False
        return True
```

## Solution 3 (풀이 3) — Counter, O(n)
```python
from collections import Counter

class Solution:
    def isAnagram(self, s: str, t: str) -> bool:
        return Counter(s) == Counter(t)
```
`Counter("anagram")` → `{'a': 3, 'n': 1, 'g': 1, 'r': 1, 'm': 1}`

## Takeaways (배운 점)
- **"Same characters, same counts?" → count with dict / Counter**
  - **"같은 글자가 같은 개수만큼?" → dict / Counter로 개수 세기**
- In `for i in range(len(s))`, `i` is an index; the character is `s[i]`
  - `for i in range(len(s))`의 `i`는 인덱스, 글자는 `s[i]`
- Don't `return True` inside a loop on the first match
  - 반복문 안에서 첫 일치에 바로 `return True` 하지 않기
- Compare with [217](0217-contains-duplicate.md): set answers "seen it?", Counter answers "how many?"
  - 217과 비교: set은 "본 적 있나?", Counter는 "몇 개인가?"
