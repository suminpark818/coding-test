# Python Coding Test Notes (파이썬 코딩테스트 정리)

## Concepts (개념)
| Concept (개념) | Summary (요약) |
|---|---|
| [Bucket Sort (버킷 정렬)](concepts/bucket-sort.md) | Small integer values → use as list indices, skip sorting<br>값이 작은 정수면 리스트 칸 번호로 → 정렬 없이 O(n) |
| [Hash Map & Counter](concepts/hash-map-counter.md) | Count occurrences / compare frequencies → dict, Counter<br>개수 세기 / 개수 비교 → dict, Counter |
| [Hash Set](concepts/hash-set.md) | Duplicate check / "seen before?" → use a set<br>중복 확인 / 본 적 있는지 → set |
| [Time Complexity (시간복잡도)](concepts/time-complexity.md) | Check input size to see if O(n²) will pass<br>입력 크기 보고 O(n²) 통과 가능한지 판단 |
| [Python Syntax Mistakes (문법 실수 모음)](concepts/python-syntax.md) | `=` vs `==`, indentation, variable names<br>`=` vs `==`, 들여쓰기, 변수 이름 |

## Problems (문제)
| # | Problem (문제) | Key Concept (핵심 개념) | Difficulty (난이도) |
|---|---|---|---|
| 1 | [Two Sum](problems/0001-two-sum.md) | Hash Map | Easy |
| 49 | [Group Anagrams](problems/0049-group-anagrams.md) | Hash Map (grouping) | Medium |
| 217 | [Contains Duplicate](problems/0217-contains-duplicate.md) | Hash Set | Easy |
| 242 | [Valid Anagram](problems/0242-valid-anagram.md) | Hash Map & Counter | Easy |
| 347 | [Top K Frequent Elements](problems/0347-top-k-frequent-elements.md) | Counter, Bucket Sort | Medium |
