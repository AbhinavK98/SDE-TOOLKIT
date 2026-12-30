# 🔥 3 Approaches: Brute Force → HashMap → O(1) Space Two Pointers | Python3 • C++ • Java

- **Problem:** [#167. Two Sum II - Input Array Is Sorted](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) (Medium)
- **Topic:** Arrays
- **Pattern:** Two pointers on sorted array
- **Published LeetCode Solution:** [View on LeetCode](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/solutions/8664086/3-approaches-brute-force-hashmap-o1-spac-hj24/)
- **Practice Code:** [q03_lc_0167_two_sum_ii.py](../../DSA/2.%20Arrays/01_HashMap_Complement/02_questions/q03_lc_0167_two_sum_ii.py)

---

# Intuition
In [Two Sum (#1)](https://leetcode.com/problems/two-sum/), the array is unsorted, so a Hash Map was needed for fast lookups. Here in **Two Sum II**, the array `numbers` is **already sorted** in non-decreasing order, and the problem asks for **1-indexed** positions using **$$O(1)$$ constant extra space**.

Let's look at three ways to solve it:
1. **Brute Force ($$O(n^2)$$ time, $$O(1)$$ space):** Check every pair `(i, j)` with nested loops. Simple, but ignores the sorted order and is too slow.
2. **Better — Hash Map ($$O(n)$$ time, $$O(n)$$ space):** Store visited numbers in a dictionary/map like in Two Sum #1. Fast in time, **but** it ignores that the array is sorted and uses $$O(n)$$ extra memory.
3. **Optimal — Two Pointers ($$O(n)$$ time, $$O(1)$$ space):** Place one pointer at the start (`left`) and one at the end (`right`). Because the array is sorted, comparing `numbers[left] + numbers[right]` against `target` tells us immediately which pointer to move inward!

# Approach

### 1. Brute Force (Nested Loops)
1. Fix the first index `i` from `0` to `n - 1`.
2. Check every index `j` from `i + 1` to `n - 1`.
3. If `numbers[i] + numbers[j] == target`, return `[i + 1, j + 1]` (1-indexed).

### 2. Better (Hash Map)
1. Create an empty map `seen` storing `value -> 0-based index`.
2. Loop `i` from `0` to `n - 1`:
   - Compute `need = target - numbers[i]`.
   - If `need` is already in `seen`, return `[seen[need] + 1, i + 1]`.
   - Otherwise, save `seen[numbers[i]] = i`.
3. Why isn't this optimal? It takes $$O(n)$$ extra space instead of $$O(1)$$.

### 3. Optimal (Two Pointers on Sorted Array)
1. Initialize `left = 0` (smallest element) and `right = len(numbers) - 1` (largest element).
2. While `left < right`:
   - Compute `current = numbers[left] + numbers[right]`.
   - If `current == target`: return `[left + 1, right + 1]`.
   - If `current < target`: our sum is too small. Since `numbers[right]` is already the largest value available, `numbers[left]` can never reach `target` with anything left of `right` — so move `left += 1` to increase the sum.
   - If `current > target`: our sum is too big. Since `numbers[left]` is already the smallest value available, `numbers[right]` would overshoot `target` with anything right of `left` — so move `right -= 1` to decrease the sum.
3. **Common Student Gotcha (1-Based Indexing):** Unlike Two Sum #1, this problem uses **1-indexed** positions! Always return `[left + 1, right + 1]`, not `[left, right]`.

#### Quick Dry Run (Optimal Approach)
Input: `numbers = [2, 7, 11, 15]`, `target = 9`

| Step | `left` | `right` | `numbers[left] + numbers[right]` | Comparison with `9` | Action |
| :--: | :----: | :-----: | :------------------------------: | :-----------------: | :----- |
| 1 | `0` (`2`) | `3` (`15`) | `2 + 15 = 17` | `17 > 9` (too big) | Move `right -= 1` → `2` |
| 2 | `0` (`2`) | `2` (`11`) | `2 + 11 = 13` | `13 > 9` (too big) | Move `right -= 1` → `1` |
| 3 | `0` (`2`) | `1` (`7`) | `2 + 7 = 9` | `9 == 9` (match!) | Return `[0 + 1, 1 + 1]` = `[1, 2]` |

# Complexity

| Approach | Time Complexity | Space Complexity | Why? |
| :--- | :---: | :---: | :--- |
| **1. Brute Force** | $$O(n^2)$$ | $$O(1)$$ | Nested loops test up to $$n(n-1)/2$$ pairs; no extra data structure. |
| **2. Hash Map** | $$O(n)$$ | $$O(n)$$ | Single pass with $$O(1)$$ average map lookups, but map stores up to `n` elements. |
| **3. Two Pointers** | $$O(n)$$ | $$O(1)$$ | Each pointer moves inward at most `n` steps total; only two index variables used. |

# Code

### 1. Brute Force
```python3 []
class Solution:
    def twoSum(self, numbers: list[int], target: int) -> list[int]:
        n = len(numbers)

        for i in range(n):
            for j in range(i + 1, n):
                if numbers[i] + numbers[j] == target:
                    # Convert 0-based indices to 1-based indexing
                    return [i + 1, j + 1]

        return []
```
```cpp []
class Solution {
public:
    vector<int> twoSum(vector<int>& numbers, int target) {
        int n = numbers.size();

        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                if (numbers[i] + numbers[j] == target) {
                    // Convert 0-based indices to 1-based indexing
                    return {i + 1, j + 1};
                }
            }
        }

        return {};
    }
};
```
```java []
class Solution {
    public int[] twoSum(int[] numbers, int target) {
        int n = numbers.length;

        for (int i = 0; i < n; i++) {
            for (int j = i + 1; j < n; j++) {
                if (numbers[i] + numbers[j] == target) {
                    // Convert 0-based indices to 1-based indexing
                    return new int[]{i + 1, j + 1};
                }
            }
        }

        return new int[]{};
    }
}
```

### 2. Better — Hash Map
```python3 []
class Solution:
    def twoSum(self, numbers: list[int], target: int) -> list[int]:
        seen = {}  # maps value -> 0-based index

        for i in range(len(numbers)):
            need = target - numbers[i]
            if need in seen:
                # Add +1 to both indices for 1-based indexing
                return [seen[need] + 1, i + 1]
            seen[numbers[i]] = i

        return []
```
```cpp []
class Solution {
public:
    vector<int> twoSum(vector<int>& numbers, int target) {
        unordered_map<int, int> seen;  // maps value -> 0-based index

        for (int i = 0; i < (int)numbers.size(); i++) {
            int need = target - numbers[i];
            if (seen.count(need)) {
                // Add +1 to both indices for 1-based indexing
                return {seen[need] + 1, i + 1};
            }
            seen[numbers[i]] = i;
        }

        return {};
    }
};
```
```java []
class Solution {
    public int[] twoSum(int[] numbers, int target) {
        Map<Integer, Integer> seen = new HashMap<>(); // maps value -> 0-based index

        for (int i = 0; i < numbers.length; i++) {
            int need = target - numbers[i];
            if (seen.containsKey(need)) {
                // Add +1 to both indices for 1-based indexing
                return new int[]{seen.get(need) + 1, i + 1};
            }
            seen.put(numbers[i], i);
        }

        return new int[]{};
    }
}
```

### 3. Optimal — Two Pointers
```python3 []
class Solution:
    def twoSum(self, numbers: list[int], target: int) -> list[int]:
        left = 0
        right = len(numbers) - 1

        while left < right:
            current = numbers[left] + numbers[right]
            if current == target:
                # Return 1-based indices
                return [left + 1, right + 1]
            elif current < target:
                left += 1   # sum too small -> move left rightwards for a larger number
            else:
                right -= 1  # sum too big -> move right leftwards for a smaller number

        return []
```
```cpp []
class Solution {
public:
    vector<int> twoSum(vector<int>& numbers, int target) {
        int left = 0;
        int right = (int)numbers.size() - 1;

        while (left < right) {
            int current = numbers[left] + numbers[right];
            if (current == target) {
                // Return 1-based indices
                return {left + 1, right + 1};
            } else if (current < target) {
                left++;   // sum too small -> move left rightwards for a larger number
            } else {
                right--;  // sum too big -> move right leftwards for a smaller number
            }
        }

        return {};
    }
};
```
```java []
class Solution {
    public int[] twoSum(int[] numbers, int target) {
        int left = 0;
        int right = numbers.length - 1;

        while (left < right) {
            int current = numbers[left] + numbers[right];
            if (current == target) {
                // Return 1-based indices
                return new int[]{left + 1, right + 1};
            } else if (current < target) {
                left++;   // sum too small -> move left rightwards for a larger number
            } else {
                right--;  // sum too big -> move right leftwards for a smaller number
            }
        }

        return new int[]{};
    }
}
```
