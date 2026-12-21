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
c.most_common(2)         # [('a', 3), ('n', 1)] → list of (value, count) tuples
[x for x, f in c.most_common(2)]   # ['a', 'n'] values only (값만)
for x, f in c.items():   # loop over (value, count) pairs (값, 개수 쌍으로 돌기)
    ...
Counter("ab") == Counter("ba")   # True
```

## Pattern: Value → Index (패턴: 값 → 인덱스)
A dict can remember **where** a value was seen, not just how many.

dict는 개수뿐 아니라 값을 **어디서** 봤는지도 기억할 수 있다.
```python
seen = {}
for i, x in enumerate(nums):
    if target - x in seen:          # partner already seen? (짝을 이미 봤나?)
        return [seen[target - x], i]
    seen[x] = i                     # remember my position (내 위치 기록)
```

## Pattern: Grouping with `defaultdict(list)` (패턴: 묶기)
Key = what members of a group share; value = list of members.

키 = 같은 그룹이 공유하는 값, 값 = 그룹 멤버 리스트.
```python
from collections import defaultdict

groups = defaultdict(list)      # missing key → [] automatically (없는 키 → 자동으로 [])
for s in ["eat", "tea", "tan"]:
    groups["".join(sorted(s))].append(s)
# {'aet': ['eat', 'tea'], 'ant': ['tan']}
```
Plain dict version (일반 dict 버전): `groups.setdefault(key, []).append(s)`

## What Can Be a Key? (키가 될 수 있는 것)
| Type | Key OK? |
|---|---|
| `int`, `str`, `tuple` | ✅ |
| `list`, `dict`, `set` | ❌ `TypeError: unhashable type` |

Need a list as a key? Convert it: `tuple(lst)` or `"".join(lst)`

리스트를 키로 쓰려면 튜플이나 문자열로 변환.

## dict vs set
| | set | dict / Counter |
|---|---|---|
| Stores (저장) | values only<br>값만 | value → count<br>값 → 개수 |
| Question (질문) | seen before?<br>본 적 있나? | how many?<br>몇 개? |
| Lookup (조회) | O(1) | O(1) |

## Related Problems (관련 문제)
- [242. Valid Anagram](../problems/0242-valid-anagram.md)
- [1. Two Sum](../problems/0001-two-sum.md)
- [49. Group Anagrams](../problems/0049-group-anagrams.md)
- [347. Top K Frequent Elements](../problems/0347-top-k-frequent-elements.md)
