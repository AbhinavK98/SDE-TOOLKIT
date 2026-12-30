# 🔥 3 Approaches: Brute Force → Sorting → O(n) HashSet | Super Easy Python3 Guide

- **Problem:** [#217. Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) (Easy)
- **Topic:** Arrays
- **Pattern:** HashMap/HashSet lookup
- **Published LeetCode Solution:** [View on LeetCode](https://leetcode.com/problems/contains-duplicate/solutions/8664071/3-approaches-brute-force-sorting-on-hash-f4ia)
- **Practice Code:** [q02_lc_0217_contains_duplicate.py](../../DSA/2.%20Arrays/01_HashMap_Complement/02_questions/q02_lc_0217_contains_duplicate.py)

---

# Intuition
We just want to know one thing: **have we seen any number in `nums` more than once?**

We can build up from the simplest idea to the fastest solution in three clear steps:
1. **Brute Force ($$O(n^2)$$):** Pick each number and compare it with every number that comes after it. Easy to think of, but repeating comparisons makes it slow on large arrays.
2. **Better — Sorting ($$O(n \log n)$$):** If we sort the array first, any duplicate values are guaranteed to sit right next to each other. Then we only need one pass checking adjacent neighbors.
3. **Optimal — HashSet ($$O(n)$$):** Instead of sorting, keep a `set` (`seen`) of numbers we already visited. Checking *"Is this number already in `seen`?"* takes $$O(1)$$ average time, so we catch the first duplicate in a single pass.

# Approach

### 1. Brute Force (Nested Loops)
1. Fix the first index `i` from `0` to `n - 1`.
2. Check every later index `j` from `i + 1` to `n - 1` (starting at `i + 1` ensures we never compare an element with itself).
3. If `nums[i] == nums[j]`, return `True` immediately.
4. If no pair matches after all checks, return `False`.

### 2. Better (Sorting + Adjacent Check)
1. Create a sorted copy `sorted_nums = sorted(nums)` (or sort in-place if modifying the input is allowed).
2. Loop `i` from `0` to `n - 2` (`range(len(sorted_nums) - 1)`):
   - Compare `sorted_nums[i]` with its neighbor `sorted_nums[i + 1]`.
   - If they match, return `True`.
3. **Common Gotcha (`IndexError`):** Never loop to `n` (`range(n)`) when indexing `sorted_nums[i + 1]` — on the last element (`i = n - 1`), `i + 1` goes out of bounds! Always use `range(n - 1)` (or loop `range(1, n)` and compare `i` with `i - 1`).
4. If the loop finishes with no adjacent match, return `False`.

### 3. Optimal (One-Pass HashSet)
1. Initialize an empty `set` called `seen`.
2. Iterate through each `num` in `nums`:
   - If `num` is already in `seen`, we found a duplicate — return `True` right away.
   - Otherwise, add `num` to `seen`.
3. If we reach the end without hitting a match, return `False`.
4. **Why a loop instead of `len(set(nums)) != len(nums)`?** Both are $$O(n)$$, but the loop can **exit early** the moment it spots the first duplicate instead of scanning the entire array every time.

#### Quick Dry Run (Optimal Approach)
Input: `nums = [1, 2, 3, 1]`

| Step | `num` | `num in seen`? | `seen` after step | Action |
| :--: | :---: | :------------: | :---------------- | :----- |
| 1 | `1` | No (`{}`) | `{1}` | Add `1` |
| 2 | `2` | No (`{1}`) | `{1, 2}` | Add `2` |
| 3 | `3` | No (`{1, 2}`) | `{1, 2, 3}` | Add `3` |
| 4 | `1` | **Yes** (`{1, 2, 3}`) | — | Return `True` |

# Complexity

| Approach | Time Complexity | Space Complexity | Why? |
| :--- | :---: | :---: | :--- |
| **1. Brute Force** | $$O(n^2)$$ | $$O(1)$$ | Nested loops compare up to $$n(n-1)/2$$ pairs; uses no extra data structures. |
| **2. Sorting** | $$O(n \log n)$$ | $$O(n)$$ | Sorting takes $$O(n \log n)$$; `sorted(nums)` creates an $$O(n)$$ copy (and Python's Timsort uses $$O(n)$$ auxiliary space). |
| **3. One-Pass HashSet** | $$O(n)$$ | $$O(n)$$ | Single pass with $$O(1)$$ average set lookups; `seen` stores up to `n` unique elements. |

# Code

### 1. Brute Force
```python3 []
class Solution:
    def containsDuplicate(self, nums: list[int]) -> bool:
        n = len(nums)

        for i in range(n):
            # Start j at i + 1 so we don't compare an index with itself
            for j in range(i + 1, n):
                if nums[i] == nums[j]:
                    return True

        return False
```

### 2. Better — Sorting
```python3 []
class Solution:
    def containsDuplicate(self, nums: list[int]) -> bool:
        sorted_nums = sorted(nums)

        # Stop at len - 1 so sorted_nums[i + 1] never goes out of bounds
        for i in range(len(sorted_nums) - 1):
            if sorted_nums[i] == sorted_nums[i + 1]:
                return True

        return False
```

### 3. Optimal — One-Pass HashSet
```python3 []
class Solution:
    def containsDuplicate(self, nums: list[int]) -> bool:
        seen = set()

        for num in nums:
            # Early exit as soon as we spot a repeated value
            if num in seen:
                return True
            seen.add(num)

        return False
```
