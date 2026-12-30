# 🔥 3 Approaches: Brute Force → Two Pointers → O(n) Hash Map | Super Easy Python3 Guide

- **Problem:** [#1. Two Sum](https://leetcode.com/problems/two-sum/) (Easy)
- **Topic:** Arrays
- **Pattern:** HashMap Complement
- **Published LeetCode Solution:** [View on LeetCode](https://leetcode.com/problems/two-sum/solutions/8662230/python3-brute-force-to-optimal-on-hash-m-013z/)
- **Practice Code:** [q01_lc_0001_two_sum.py](../../DSA/2.%20Arrays/01_HashMap_Complement/02_questions/q01_lc_0001_two_sum.py)

---

# Intuition
Suppose we are currently looking at a number `x` in `nums`. For `x` to form `target`, its partner **must** be `target - x`.

We can solve this at three levels of efficiency:
1. **Brute Force ($$O(n^2)$$):** Check every possible pair `(i, j)`. Easy to think of, but repeating searches makes it slow.
2. **Better — Sorting + Two Pointers ($$O(n \log n)$$):** If the array is sorted, we can place one pointer at the smallest number and one at the largest, adjusting based on their sum. Since sorting shuffles positions, we store `(value, original_index)` pairs first.
3. **Optimal — Hash Map ($$O(n)$$):** Instead of sorting or re-scanning, remember every number we already passed in a dictionary (`seen`), so checking *"Have I already seen `target - x`?"* takes $$O(1)$$ average time.

# Approach

### 1. Brute Force (Nested Loops)
1. Fix the first index `i` from `0` to `n - 1`.
2. Fix the second index `j` from `i + 1` to `n - 1` (starting at `i + 1` avoids checking the same element twice or repeating pairs).
3. If `nums[i] + nums[j] == target`, return `[i, j]`.

### 2. Better (Sorting + Two Pointers)
1. Build a list of `(nums[i], i)` pairs so we never lose the original indices after sorting.
2. Sort the pairs by value.
3. Start with `left = 0` and `right = n - 1`:
   - Compute `current_sum = indexed[left][0] + indexed[right][0]`.
   - If `current_sum == target`, return `[indexed[left][1], indexed[right][1]]`.
   - If `current_sum < target`, move `left += 1` to make the sum larger.
   - If `current_sum > target`, move `right -= 1` to make the sum smaller.

### 3. Optimal (One-Pass Hash Map)
1. Create an empty dictionary `seen` mapping `number -> index`.
2. Loop through `nums` with index `i`:
   - Compute `complement = target - nums[i]`.
   - If `complement` is already in `seen`, return `[seen[complement], i]`.
   - Otherwise, save `seen[nums[i]] = i`.
3. **Why check `seen` *before* inserting `nums[i]`?**
   - It guarantees we never pair an element with itself (e.g. `nums = [3, 2, 4]`, `target = 6`), while still correctly handling real duplicates (e.g. `nums = [3, 3]`, `target = 6`).

#### Quick Dry Run (Optimal Approach)
Input: `nums = [2, 7, 11, 15]`, `target = 9`

| Step | `i` | `nums[i]` | `complement` | `complement in seen`? | Action |
| :--- | :-: | :-------: | :----------: | :-------------------: | :----- |
| 1 | `0` | `2` | `9 - 2 = 7` | No (`seen = {}`) | Store `seen[2] = 0` |
| 2 | `1` | `7` | `9 - 7 = 2` | Yes (`seen[2] = 0`) | Return `[0, 1]` |

# Complexity

| Approach | Time Complexity | Space Complexity | Why? |
| :--- | :---: | :---: | :--- |
| **1. Brute Force** | $$O(n^2)$$ | $$O(1)$$ | Nested loops check up to $$n(n-1)/2$$ pairs; uses no extra memory. |
| **2. Sorting + Two Pointers** | $$O(n \log n)$$ | $$O(n)$$ | Sorting takes $$O(n \log n)$$; storing `(value, index)` pairs takes $$O(n)$$ space. |
| **3. One-Pass Hash Map** | $$O(n)$$ | $$O(n)$$ | Single pass with $$O(1)$$ average dictionary lookups; `seen` stores up to `n` items. |

# Code

### 1. Brute Force
```python3 []
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        n = len(nums)

        for i in range(n):
            # Start j at i + 1 so we never reuse index i or repeat pairs
            for j in range(i + 1, n):
                if nums[i] + nums[j] == target:
                    return [i, j]

        return []
```

### 2. Better — Sorting + Two Pointers
```python3 []
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        # Save (value, original_index) pairs before sorting changes positions
        indexed = [(nums[i], i) for i in range(len(nums))]
        indexed.sort()

        left = 0
        right = len(nums) - 1

        while left < right:
            current_sum = indexed[left][0] + indexed[right][0]
            if current_sum == target:
                return [indexed[left][1], indexed[right][1]]
            elif current_sum < target:
                left += 1   # sum is too small, move left pointer right
            else:
                right -= 1  # sum is too large, move right pointer left

        return []
```

### 3. Optimal — One-Pass Hash Map
```python3 []
class Solution:
    def twoSum(self, nums: list[int], target: int) -> list[int]:
        seen = {}  # maps value -> index for numbers visited so far

        for i in range(len(nums)):
            complement = target - nums[i]

            # If the needed partner was already visited, return both indices
            if complement in seen:
                return [seen[complement], i]

            # Store after checking so we never pair an index with itself
            seen[nums[i]] = i

        return []
```
