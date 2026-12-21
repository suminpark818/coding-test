# 49. Group Anagrams

- **Difficulty (난이도)**: Medium
- **Key concepts (핵심 개념)**: [Hash Map & Counter](../concepts/hash-map-counter.md), [Python Syntax Mistakes](../concepts/python-syntax.md)
- **Builds on (이어지는 문제)**: [242. Valid Anagram](0242-valid-anagram.md)

## Problem (문제)
Given an array of strings `strs`, group the anagrams together. Any order is fine.

문자열 배열 `strs`가 주어질 때, 애너그램끼리 묶어서 반환한다. 순서는 상관없다.

```
Input: ["eat","tea","tan","ate","nat","bat"]
Output: [["bat"],["nat","tan"],["ate","eat","tea"]]

Input: [""]   → Output: [[""]]
Input: ["a"]  → Output: [["a"]]
```

## My First Attempt (처음 내 답)
```cpp
class Solution {
public:
    vector<vector<string>> groupAnagrams(vector<string>& strs) {
        for a in range(len(strs)):
            for b in range(a+1,len(Strs)):
                c = "".join(sorted(a))
                d = "".join(sorted(b))
                if c == d
                    List<String> newList = new ArrayList<>();
                    newList.add(c,d)
    }
};
```

## What Went Wrong (틀린 점)
- **Three languages mixed**: C++ template (`class Solution { public: ... }`), Python body, Java list (`List<String> ... new ArrayList<>()`) → switch LeetCode's language dropdown to **Python3**
  - **세 언어가 섞임**: C++ 틀 + 파이썬 본문 + 자바 리스트 → LeetCode 언어 선택을 **Python3**로 바꾸기
- `Strs` ≠ `strs` (Python is case-sensitive / 대소문자 구분)
- `a`, `b` are **indices** → `sorted(a)` sorts a number. Should be `sorted(strs[a])`
  - `a`, `b`는 **인덱스** → 문자열은 `strs[a]`
- Missing `:` after `if c == d` (`if` 뒤 콜론 빠짐)
- Adds the **sorted** strings `c, d` instead of the originals (원본이 아니라 정렬된 문자열을 넣음)
- No `return` (반환문 없음)
- **Logic**: pair comparison can't build groups
  - `"eat","tea","ate"` → 3 separate pairs, not one group (한 그룹이 아니라 쌍 3개가 됨)
  - `"bat"` has no pair → never added anywhere (짝 없는 "bat"은 아예 빠짐)
  - O(n² · k log k) (이중 반복 + 매번 정렬)

## Key Idea (핵심 아이디어)
Anagrams become **identical** when sorted → use the sorted string as a **group label (key)**.

애너그램은 정렬하면 **똑같아진다** → 정렬한 문자열을 **그룹 이름표(key)**로 쓴다.

```
"eat" → "aet"      "tan" → "ant"      "bat" → "abt"
"tea" → "aet"      "nat" → "ant"
"ate" → "aet"
```

## Solution 1 (풀이 1) — Sorted Key, O(n · k log k)
```python
from collections import defaultdict

class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        groups = defaultdict(list)          # key → list of words (이름표 → 단어 목록)
        for s in strs:
            key = "".join(sorted(s))        # "eat" → "aet"
            groups[key].append(s)           # put original word in its group (원본을 그룹에)
        return list(groups.values())
```

Trace (따라가기):
| s | key | groups after |
|---|---|---|
| eat | aet | `{aet: [eat]}` |
| tea | aet | `{aet: [eat, tea]}` |
| tan | ant | `{aet: [eat, tea], ant: [tan]}` |
| ate | aet | `{aet: [eat, tea, ate], ant: [tan]}` |
| nat | ant | `{aet: [...], ant: [tan, nat]}` |
| bat | abt | `{aet: [...], ant: [...], abt: [bat]}` |

## Solution 2 (풀이 2) — Count Key, O(n · k)
```python
from collections import defaultdict

class Solution:
    def groupAnagrams(self, strs: list[str]) -> list[list[str]]:
        groups = defaultdict(list)
        for s in strs:
            count = [0] * 26                        # a~z counts (a~z 개수)
            for c in s:
                count[ord(c) - ord('a')] += 1       # 'a'→0, 'b'→1, ...
            groups[tuple(count)].append(s)          # list can't be a key → tuple (리스트는 키 불가 → 튜플)
        return list(groups.values())
```
No sorting → faster when words are long. 정렬 안 함 → 단어가 길 때 더 빠름.

## Why `"".join(sorted(s))`? (왜 join을 하나?)
- `sorted("eat")` returns a **list** `['a','e','t']`
- A list **can't be a dict key** → `TypeError: unhashable type: 'list'`
  - 리스트는 dict 키가 될 수 없음
- `"".join(...)` → string `"aet"`, or `tuple(...)` → both work as keys
  - 문자열이나 튜플로 바꾸면 키로 사용 가능

## Takeaways (배운 점)
- **"Group things that are the same in some way" → dict of `key → list`**
  - **"어떤 기준으로 같은 것끼리 묶기" → `이름표 → 리스트` dict**
- Pick a key that is **identical for all members** of a group (sorted string / letter counts)
  - 같은 그룹이면 **똑같이 나오는 값**을 키로 (정렬 문자열 / 글자 개수)
- `defaultdict(list)` creates an empty list automatically for a new key
  - 새 키면 빈 리스트를 자동으로 만들어줌
- Check the language dropdown on LeetCode before coding!
  - 코딩 전에 LeetCode 언어 설정 확인!
