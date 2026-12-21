# Python Syntax Mistakes (파이썬 문법 실수 모음)

## `=` vs `==`
```python
x = 3      # assignment — stores a value (대입 — 값을 넣음)
x == 3     # comparison — checks equality → True/False (비교 — 같은지 확인)
```
`if x = 3:` is a syntax error. (`if x = 3:`은 문법 에러.)

## Colon + Indentation, Not Braces (중괄호 대신 콜론 + 들여쓰기)
```python
# ❌ C / Java style (C / Java 스타일)
if (x == 3) {
    ...
}

# ✅ Python (파이썬)
if x == 3:
    ...
```
- Parentheses around conditions are optional
  - 조건 괄호 `( )`는 없어도 됨
- Blocks start after `:` and are defined by **indentation** (usually 4 spaces)
  - 블록은 `:` 다음 줄부터 **들여쓰기**로 구분 (보통 공백 4칸)

## Variable Names (변수 이름)
- Don't use **built-in names** like `list`, `dict`, `set`, `str`, `sum`, `max` as variables
  - `list`, `dict`, `set`, `str`, `sum`, `max` 같은 **내장 이름**을 변수로 쓰지 않기
- `for x in list:` ❌ → check the actual input variable name (`nums`, etc.)
  - 입력 변수 이름(`nums` 등)을 확인
- Using an undefined variable → `NameError`
  - 정의하지 않은 변수 사용 → `NameError`

## Integers Are Not Iterable (정수는 반복할 수 없다)
```python
for numbers in nums:   # numbers is a single int (numbers는 정수 하나)
    for x in numbers:  # ❌ TypeError: 'int' object is not iterable
```

## Loop by Value vs by Index (값으로 돌기 vs 인덱스로 돌기)
```python
for x in nums:                 # values (값)
for i in range(len(nums)):     # indices → nums[i] (인덱스)
for i, x in enumerate(nums):   # both (둘 다)
```
## `list.index(x)` Returns the First Match Only (첫 번째 위치만 반환)
```python
nums = [3, 3]
nums.index(3)    # 0 — always the first one (항상 첫 번째)
```
- Duplicates → wrong index. It's also O(n) (scans the list)
  - 중복 값이 있으면 엉뚱한 인덱스. 게다가 O(n) (리스트를 훑음)
- Need the index? Loop with `enumerate` instead
  - 인덱스가 필요하면 `enumerate`로 돌기
  - 
## Check the LeetCode Language (LeetCode 언어 확인)
If the template looks like `class Solution { public: ... };` it's **C++**, not Python. Switch the dropdown to **Python3**.

템플릿이 `class Solution { public: ... };`이면 **C++**임. 드롭다운에서 **Python3**로 변경.

| Python | C++ / Java |
|---|---|
| `if x == y:` | `if (x == y) { }` |
| `result = []` | `List<String> list = new ArrayList<>();` |
| Case-sensitive: `strs` ≠ `Strs` | (same / 동일) |

## `.` vs `,` (점 vs 쉼표)
```python
count.get(c, 0)   # ✅ dot: call get ON count (count의 get 메서드 호출)
count,get(c, 0)   # ❌ comma: makes a tuple (count, get(...)) → NameError: get
```

## Related Problems (관련 문제)
- [217. Contains Duplicate](../problems/0217-contains-duplicate.md)
- [1. Two Sum](../problems/0001-two-sum.md)
- [49. Group Anagrams](../problems/0049-group-anagrams.md)
- [347. Top K Frequent Elements](../problems/0347-top-k-frequent-elements.md)
