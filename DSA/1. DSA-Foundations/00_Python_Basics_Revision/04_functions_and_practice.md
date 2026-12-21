# 4. Functions, Common Bugs & Warm-Ups (~15–20 min)

## Writing Functions (`def`)

- `return` **gives a value back** and **exits the function immediately**.
- `print` only shows text on screen — it does **not** return a result (`None`).

```python
def add(a, b):
    return a + b

ans = add(3, 5)
print(ans)                      # 8
```

### Early Return & Multiple Return Values

```python
def find_first_even(nums):
    for i, x in enumerate(nums):
        if x % 2 == 0:
            return i, x         # exits right away with both values
    return -1, None             # only reached if the loop never returned

idx, val = find_first_even([3, 7, 4, 2])
print(idx, val)                 # 2 4
```

---

## Top 6 Beginner Bugs to Avoid

| Bug | Wrong | Right |
| :--- | :--- | :--- |
| Assignment in `if` | `if x = 5:` | `if x == 5:` |
| Skipping last item | `range(len(nums) - 1)` | `range(len(nums))` |
| Infinite `while` loop | `while i < n:` (forgot `i += 1`) | Always move closer to stopping! |
| Empty set mistake | `seen = {}` then `seen.add(1)` | `seen = set()` then `seen.add(1)` |
| Returning too early | `for x in nums: if ...: return True; else: return False` | Put `return False` **outside** the loop |
| Accidental shared list | `b = a` (editing `b` edits `a` too!) | `b = a.copy()` or `b = a[:]` |

---

## 5 Quick Hands-On Exercises (~10–15 min)

Try writing each function before clicking **Show solution**.

### Warm-Up 1: Sum of a List
Write `total_sum(nums)` returning the sum of all numbers (without using built-in `sum()`).
- Example: `[2, 5, 3]` → `10`

<details>
<summary>Show solution</summary>

```python
def total_sum(nums):
    total = 0
    for x in nums:
        total += x
    return total
```

</details>

### Warm-Up 2: Find Maximum
Write `find_max(nums)` returning the largest number in a non-empty list (must work for negative numbers too!).
- Example: `[-5, -2, -9]` → `-2`

<details>
<summary>Show solution</summary>

```python
def find_max(nums):
    best = nums[0]              # NOT 0 — otherwise all-negative lists break!
    for x in nums[1:]:
        if x > best:
            best = x
    return best
```

</details>

### Warm-Up 3: Sum of Digits (`while` loop)
Write `digit_sum(n)` for a non-negative integer `n`.
- Example: `1234` → `10` (`1 + 2 + 3 + 4`)
- Hint: `n % 10` grabs the last digit; `n // 10` drops the last digit.

<details>
<summary>Show solution</summary>

```python
def digit_sum(n):
    total = 0
    while n > 0:
        total += n % 10         # take last digit
        n //= 10                # remove last digit
    return total
```

</details>

### Warm-Up 4: Count Frequency (`dict`)
Write `count_items(nums)` returning how many times each number appears.
- Example: `[1, 2, 1, 3, 2, 1]` → `{1: 3, 2: 2, 3: 1}`

<details>
<summary>Show solution</summary>

```python
def count_items(nums):
    counts = {}
    for x in nums:
        counts[x] = counts.get(x, 0) + 1
    return counts
```

</details>

### Warm-Up 5: Two Sum (Connects to HashMap Complement!)
Write `two_sum(nums, target)` returning the indices of two numbers that add up to `target`, or `[]` if none exist.
- Example: `nums = [4, 1, 6, 3]`, `target = 7` → `[1, 2]`

<details>
<summary>Show solution</summary>

```python
def two_sum(nums, target):
    seen = {}
    for i, x in enumerate(nums):
        need = target - x
        if need in seen:
            return [seen[need], i]
        seen[x] = i
    return []
```

</details>

---

**Done!** You just refreshed everything you need to start DSA. Next stop: [How To Think In DSA](../01_How_To_Think_In_DSA/README.md) or [HashMap Complement Notes](../../2.%20Arrays/01_HashMap_Complement/03_notes.md).
