# Bucket Sort (버킷 정렬)

## Idea (아이디어)
When the values you want to sort by are **small integers with a known max**, use them as **list indices** instead of sorting.

정렬 기준 값이 **최댓값이 정해진 작은 정수**라면, 정렬하는 대신 그 값을 **리스트 칸 번호**로 쓴다.

Like sorting mail into numbered mailboxes: no comparing, just drop each item into its box.

번호 붙은 우편함에 편지를 넣는 것과 같음: 비교 없이 자기 칸에 넣기만 하면 됨.

## Template (기본 틀)
```python
buckets = [[] for _ in range(MAX + 1)]   # one empty list per possible value (가능한 값마다 빈 리스트)
for item, value in pairs:
    buckets[value].append(item)

for value in range(MAX, -1, -1):          # read from high to low (큰 쪽부터 읽기)
    for item in buckets[value]:
        ...
```

## Watch Out (주의)
- `[[] for _ in range(n)]` ✅ — n separate lists (서로 다른 리스트 n개)
- `[[]] * n` ❌ — the **same** list repeated n times; appending to one changes all
  - **같은** 리스트를 n번 복사한 것 → 하나에 append하면 전부 바뀜
- `range(start, stop, -1)` counts down; `stop` is excluded
  - `range(5, 0, -1)` → 5, 4, 3, 2, 1 (0 제외)

## Complexity (복잡도)
O(n + MAX) — no comparison sort needed. (비교 정렬 없이 O(n + MAX))

## Related Problems (관련 문제)
- [347. Top K Frequent Elements](../problems/0347-top-k-frequent-elements.md): frequency (≤ n) as index
