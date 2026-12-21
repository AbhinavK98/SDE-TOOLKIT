# 2. `for` and `while` Loops (~15 min)

Loops repeat work without copying and pasting code.

---

## `for` Loop with `range()`

**Golden rule:** `range(start, stop)` **includes `start`** and **stops BEFORE `stop`**.

```python
# 0 to 4 (stops before 5)
for i in range(5):
    print(i)                    # 0, 1, 2, 3, 4

# 2 to 5 (stops before 6)
for i in range(2, 6):
    print(i)                    # 2, 3, 4, 5

# Step by 2
for i in range(0, 10, 2):
    print(i)                    # 0, 2, 4, 6, 8

# Backwards (4 down to 0)
for i in range(4, -1, -1):
    print(i)                    # 4, 3, 2, 1, 0
```

---

## 3 Ways to Loop Over a List

```python
nums = [4, 1, 6]

# 1. Value only (cleanest when you don't need index)
for x in nums:
    print(x)                    # 4, 1, 6

# 2. Index only (when you need positions or want to edit nums[i])
for i in range(len(nums)):
    print(i, nums[i])           # (0, 4), (1, 1), (2, 6)

# 3. Both index and value (most common in interviews!)
for i, x in enumerate(nums):
    print(i, x)                 # (0, 4), (1, 1), (2, 6)
```

### Dry Run: Adding All Numbers

```python
nums = [4, 1, 6]
total = 0
for x in nums:
    total += x
print(total)                    # 11
```

| Turn | `x` | `total` before | `total` after (`total + x`) |
| :---: | :---: | :---: | :---: |
| 1 | `4` | `0` | `4` |
| 2 | `1` | `4` | `5` |
| 3 | `6` | `5` | `11` |

---

## `while` Loop

Use `while` when you loop **until a condition becomes False** (you don't know the exact step count ahead of time, or you move two pointers).

### Basic Counter

```python
i = 0
while i < 3:
    print(i)
    i += 1                      # MUST update i, or it loops forever!
# Output: 0, 1, 2
```

### Two Pointers Moving Inward (Classic DSA Pattern)

```python
nums = [10, 20, 30, 40]
left, right = 0, len(nums) - 1

while left < right:
    print(nums[left], nums[right])
    left += 1
    right -= 1
# Output:
# 10 40
# 20 30
```

| Turn | `left` | `right` | `left < right`? | Prints |
| :---: | :---: | :---: | :---: | :--- |
| 1 | `0` | `3` | Yes | `10 40` |
| 2 | `1` | `2` | Yes | `20 30` |
| 3 | `2` | `1` | No → stop! | — |

---

## `break` and `continue`

- `break` — **stop** the entire loop immediately.
- `continue` — **skip** the rest of the current turn and jump to the next one.

```python
for i in range(5):
    if i == 1:
        continue                # skip printing 1
    if i == 4:
        break                   # stop loop when i is 4
    print(i)
# Output: 0, 2, 3
```

---

## Nested Loops (Checking Every Pair)

A loop inside a loop runs `inner` completely for **each** turn of `outer`. This is where **O(n²)** brute force comes from.

```python
nums = [2, 7, 11]
for i in range(len(nums)):
    for j in range(i + 1, len(nums)):   # j starts after i (no self-pairs)
        print(nums[i], nums[j])
# Output:
# 2 7
# 2 11
# 7 11
```

---

## Quick Check (Guess Before Opening)

```python
n = 1
while n < 10:
    n *= 2
    if n == 4:
        continue
    print(n)
```

<details>
<summary>Show answer</summary>

`2`, `8`, `16`.
- Start: `n = 1` (< 10) → becomes `2` → prints `2`.
- `n = 2` (< 10) → becomes `4` → skipped by `continue`.
- `n = 4` (< 10) → becomes `8` → prints `8`.
- `n = 8` (< 10) → becomes `16` → prints `16`.
- `n = 16` (not < 10) → loop stops!

</details>
