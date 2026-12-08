# Hash Map (`dict`) & `Counter`

## When to Use (언제 쓰나)
- Counting how many times each value appears (각 값의 개수 세기)
- Comparing frequencies of two collections (두 묶음의 개수 비교)
- Need "how many?", not just "seen?" → dict instead of [set](hash-set.md)
  - "본 적 있나?"가 아니라 "몇 개?"가 필요하면 set 대신 dict

## Counting with dict (dict로 개수 세기)
```python
count = {}
for c in "anagram":
    count[c] = count.get(c, 0) + 1   # get: returns 0 if key missing (키 없으면 0)
# {'a': 3, 'n': 1, 'g': 1, 'r': 1, 'm': 1}
```
`count[c] += 1` alone raises `KeyError` for a new key → use `.get(c, 0)`

`count[c] += 1`만 쓰면 처음 보는 키에서 `KeyError` → `.get(c, 0)` 사용

## `Counter` — Shortcut (지름길)
```python
from collections import Counter

c = Counter("anagram")   # {'a': 3, 'n': 1, ...}
c['a']                   # 3
c['z']                   # 0 (missing key → 0, no error / 없는 키도 에러 X)
c.most_common(1)         # [('a', 3)] most frequent (가장 많은 것)
Counter("ab") == Counter("ba")   # True
```

## dict vs set
| | set | dict / Counter |
|---|---|---|
| Stores (저장) | values only<br>값만 | value → count<br>값 → 개수 |
| Question (질문) | seen before?<br>본 적 있나? | how many?<br>몇 개? |
| Lookup (조회) | O(1) | O(1) |

## Related Problems (관련 문제)
- [242. Valid Anagram](../problems/0242-valid-anagram.md)
- [1. Two Sum](../problems/0001-two-sum.md)
