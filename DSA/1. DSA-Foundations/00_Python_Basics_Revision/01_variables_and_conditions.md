# 1. Variables, Math & Conditions (~10 min)

## Initializing Variables

In Python, you just write `name = value` — no type keyword needed.

```python
count = 0                  # integer (whole number)
price = 19.5               # float (decimal)
name = "Alex"              # string (text)
found = False              # boolean (True or False — capital T / F)
result = None              # "no value yet"

nums = []                  # empty list
seen = {}                  # empty dictionary (HashMap)
unique = set()             # empty set (NOT {}!)

smallest = float("inf")    # positive infinity (useful for finding a min)
largest = float("-inf")    # negative infinity (useful for finding a max)
```

### Handy Assignment Shortcuts

```python
# Assign multiple variables on one line
left, right = 0, 5

# Swap two variables (no temp variable needed!)
a, b = 10, 20
a, b = b, a                # now a is 20, b is 10

# Update a variable using itself
count = 0
count += 1                 # same as: count = count + 1  -> count is 1
count *= 3                 # same as: count = count * 3  -> count is 3
```

---

## Essential Math & Comparisons

| Operator | Meaning | Example | Result |
| :---: | :--- | :--- | :--- |
| `+`, `-`, `*` | Add, subtract, multiply | `3 * 4` | `12` |
| `/` | Normal division (always float) | `7 / 2` | `3.5` |
| `//` | Integer (floor) division | `7 // 2` | `3` |
| `%` | Remainder (modulo) | `7 % 2` | `1` |
| `**` | Power | `2 ** 3` | `8` |

> **Interview tip:** Use `x % 2 == 0` to check if `x` is even, and `//` for midpoints like `mid = (left + right) // 2`. Note that for negative numbers, `//` rounds *down*: `-5 // 2` is `-3`.

### Printing Clearly with f-strings

```python
i = 2
val = 7
print(f"index={i}, value={val}")    # index=2, value=7
```

---

## Conditions (`if / elif / else`)

Use `==` to **compare** and `=` to **assign**. Indent the body by **4 spaces**.

```python
score = 72

if score >= 90:
    print("A")
elif score >= 60:
    print("Pass")
else:
    print("Retry")
# Output: Pass
```

### Combining Conditions

- `and` — both must be true: `if age >= 18 and has_id:`
- `or` — at least one true: `if x == 0 or x == 1:`
- `not` — flips True/False: `if not found:`
- **Chained comparisons** (Python superpower): `if 0 <= i < len(nums):`

---

## Quick Check (Guess Before Opening)

```python
x = 13
a = x // 5
b = x % 5
if a == 2 and b > 2:
    print(f"Hit: {a}, {b}")
else:
    print("Miss")
```

<details>
<summary>Show answer</summary>

`Hit: 2, 3` — because `13 // 5 = 2` (quotient) and `13 % 5 = 3` (remainder), and both conditions are true.

</details>
