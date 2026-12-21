# HashMap Complement Pattern Notes

## Top Interview Questions

- [Two Sum (#1)](https://leetcode.com/problems/two-sum/)
- [Contains Duplicate (#217)](https://leetcode.com/problems/contains-duplicate/)
- [Two Sum II - Input Array Is Sorted (#167)](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/)

## Easy Way to Understand It (The Party Analogy)

**Complement** just means **"the missing piece."** If two numbers must add up to `10` and you have `3`, the complement is `7` (`10 - 3`).

Imagine you're at a party trying to pair up two guests whose badge numbers add up to `target`:

- **Slow way (no notebook):** Every new guest walks around asking *every* guest already in the room, *"Do we add up to the target?"* That takes **O(n²)** time.
- **HashMap way (a door notebook):** Keep a quick-lookup notebook of `{badge_number: seat_index}`:
  1. A guest walks in wearing badge `x`.
  2. Calculate the partner they need: `need = target - x`.
  3. Check the notebook **first**: *"Is `need` already inside?"*
     - **Yes** → match found! Return `[seen[need], i]`.
     - **No** → write `x: i` in the notebook and wait for the next guest.

- **Why this never misses a pair:** Every valid pair has a *first* person and a *second* person. The first writes their badge down; the second finds them waiting.
- **Why check *before* writing down:** Otherwise a number like `3` (when `target = 6`) would write itself down and immediately pair with **itself** (`[0, 0]`).
- **Time vs. space trade-off:** You spend a little memory for the notebook (**O(n) space**) so you only scan the list once (**O(n) time**).

## Visual summary

```mermaid
graph LR
    subgraph BruteForce["Brute Force O(n²)"]
        B1["Check every pair (i, j)"]
    end
    subgraph Optimal["Hash Map O(n)"]
        O1["For each x: lookup (target - x)"]
        O2["Store x → index in map"]
    end
    BruteForce -->|"Bottleneck: repeated search"| Optimal
```

## Examples (Step-by-Step)

### Example 1: Normal pair (with misses first)

`nums = [4, 1, 6, 3]`, `target = 7`

| Step (`i`) | Value (`x`) | Needs (`7 - x`) | Already in `seen`? | Action |
| :--- | :--- | :--- | :--- | :--- |
| `0` | `4` | `3` | No | Store `{4: 0}` |
| `1` | `1` | `6` | No | Store `{4: 0, 1: 1}` |
| `2` | `6` | `1` | **Yes** (at index `1`) | Return `[1, 2]` (`1 + 6 = 7`) |

### Example 2: Duplicate values & the self-match trap

`nums = [3, 2, 3]`, `target = 6`

| Step (`i`) | Value (`x`) | Needs (`6 - x`) | Already in `seen`? | Action |
| :--- | :--- | :--- | :--- | :--- |
| `0` | `3` | `3` | No *(don't match with self!)* | Store `{3: 0}` |
| `1` | `2` | `4` | No | Store `{3: 0, 2: 1}` |
| `2` | `3` | `3` | **Yes** (at index `0`) | Return `[0, 2]` (`3 + 3 = 6`) |

### Example 3: Negative numbers

`nums = [-2, 8, 5, -1]`, `target = 4`

| Step (`i`) | Value (`x`) | Needs (`4 - x`) | Already in `seen`? | Action |
| :--- | :--- | :--- | :--- | :--- |
| `0` | `-2` | `6` | No | Store `{-2: 0}` |
| `1` | `8` | `-4` | No | Store `{-2: 0, 8: 1}` |
| `2` | `5` | `-1` | No | Store `{-2: 0, 8: 1, 5: 2}` |
| `3` | `-1` | `5` | **Yes** (at index `2`) | Return `[2, 3]` (`5 + (-1) = 4`) |

### Example 4: Same notebook, no subtraction (Contains Duplicate)

`nums = [5, 1, 3, 1]` — just use a `set` and ask *"have I seen `x` before?"*

- `i = 0`, `x = 5`: not in `{}` → add `5` → `{5}`
- `i = 1`, `x = 1`: not in `{5}` → add `1` → `{5, 1}`
- `i = 2`, `x = 3`: not in `{5, 1}` → add `3` → `{5, 1, 3}`
- `i = 3`, `x = 1`: **Yes**, already in `{5, 1, 3}` → return `True`

### Example 5: No pair exists

`nums = [1, 2, 5]`, `target = 10`

- `i = 0`, `x = 1`: need `9` → store `{1: 0}`
- `i = 1`, `x = 2`: need `8` → store `{1: 0, 2: 1}`
- `i = 2`, `x = 5`: need `5` → not in map yet (avoids self-match!) → store `{1: 0, 2: 1, 5: 2}`
- Loop ends → return `[]` (no valid pair found).

### Quick Python Code

```python
seen = {}                                # Door notebook: {number: index}
for index, value in enumerate(nums):     # Walk through the list once
    need = target - value                # Calculate the missing piece
    if need in seen:                     # Check BEFORE writing down (O(1))
        return [seen[need], index]       # Match found!
    seen[value] = index                  # Not found yet → write it down
```

## Revision in 5 minutes

- Clue: pair sum or duplicate check → think hash map.
- Template: `complement = target - x`; check map before insert.
- Dry run: trace map contents after each index.
- Edge cases: same element used twice? negative numbers? empty array?
- Complexity: O(n) time, O(n) space.

## Revision in 1 minute

- Clue → complement = target - x → map lookup → store → O(n)

## Most Important Concepts

- **Invariant:** map holds all values seen *before* current index.
- **Why safe:** you never pair an element with itself (check before insert).
- **Contains Duplicate:** same idea — if value already in set, return true.
- **Two Sum II:** sorted array → two pointers can replace the map.
