# 3. Lists, Dicts, Sets & Strings (~15 min)

These 4 types show up in almost every DSA problem.

| Type | Syntax | Ordered? | Can Modify? | Duplicates? | `x in container` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **List** | `[1, 2]` | Yes | Yes | Yes | **O(n)** (slow scan) |
| **Dict (HashMap)** | `{"a": 1}` | Yes | Yes | Keys unique | **O(1)** (instant) |
| **Set** | `{1, 2}` / `set()` | No | Yes | No | **O(1)** (instant) |
| **String** | `"abc"` | Yes | **No** | Yes | O(n) |

---

## 1. Lists (`[]`)

```python
nums = [10, 20, 30, 40]

# Indexing (starts at 0; -1 is the last item)
first = nums[0]                 # 10
last = nums[-1]                 # 40
size = len(nums)                # 4

# Slicing [start : stop] (stop is excluded!)
part = nums[1:3]                # [20, 30]
rev = nums[::-1]                # [40, 30, 20, 10] (new reversed list)

# Adding & removing at the end (O(1))
nums.append(50)                 # [10, 20, 30, 40, 50]
removed = nums.pop()            # removed = 50, nums = [10, 20, 30, 40]

# Editing & sorting
nums[0] = 99                    # [99, 20, 30, 40]
new_sorted = sorted(nums)       # returns a NEW sorted list; nums unchanged
nums.sort()                     # sorts nums IN PLACE (returns None!)

# Quick list comprehension (optional shortcut)
squares = [x * x for x in [1, 2, 3]]   # [1, 4, 9]
```

---

## 2. Dictionaries / HashMaps (`{}`)

Store `key -> value` pairs for **instant O(1) lookup by key**.

```python
seen = {}                       # empty dict
seen[4] = 0                     # insert: {4: 0}
seen[1] = 1                     # insert: {4: 0, 1: 1}
seen[4] = 99                    # update existing key: {4: 99, 1: 1}

# Check if a key exists (FAST: O(1)!)
if 4 in seen:
    print(seen[4])              # 99

# Safe read with a default value (avoids KeyError!)
val = seen.get(7, -1)           # -1 (since 7 is not in seen)

# Classic frequency counter
counts = {}
for x in [1, 2, 1]:
    counts[x] = counts.get(x, 0) + 1
# counts is {1: 2, 2: 1}

# Loop over keys and values
for key, value in counts.items():
    print(key, "->", value)
```

---

## 3. Sets (`set()`)

Like a dict with **keys only** — perfect for *"have I seen this value before?"*

> **Watch out:** `{}` creates an empty **dict**, NOT an empty set. Always write `set()`.

```python
visited = set()
visited.add(5)                  # {5}
visited.add(5)                  # still {5} (duplicates ignored!)
visited.add(2)                  # {5, 2}

print(5 in visited)             # True  (O(1))
visited.discard(5)              # removes 5 safely (no error if missing)
print(len(visited))             # 1

# Remove duplicates from a list in one line
unique = list(set([1, 2, 2, 3]))
```

---

## 4. Strings (`""`)

Strings behave like read-only lists of characters.

```python
s = "hello"
print(s[0], s[-1], len(s))      # h o 5
print(s[1:4])                   # ell
print(s[::-1])                  # olleh

# Strings are IMMUTABLE — you cannot do: s[0] = "H" (TypeError!)
# Build a list of characters and join them instead:
chars = list(s)                 # ['h', 'e', 'l', 'l', 'o']
chars[0] = "H"
fixed = "".join(chars)          # "Hello"

# Common helpers
words = "a b c".split()         # ["a", "b", "c"]
lower = "AbC".lower()           # "abc"
```

---

## Which One Should I Pick?

| Goal | Pick |
| :--- | :--- |
| Keep items in order / access by index | `list` |
| Map `value -> index` or count frequencies | `dict` |
| Check duplicates / "seen before?" | `set` |
| Read or build text | `str` (+ `list` + `"".join`) |
