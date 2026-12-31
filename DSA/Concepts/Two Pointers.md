---
tags: [concept]
---
# Two Pointers

Back to [[00 Home]] · Works on [[Array]], [[String]] · Days: [[Day 01]], [[Day 02]]

## Core idea
Use two indices instead of nested loops, which turns O(n²) into O(n) and usually needs O(1) extra space.
Each step **discards** at least one candidate for good, which is why a single pass is enough.

## Variants
| Variant | Pointers | Typical use |
|---|---|---|
| **Read / write** (same direction) | `read` scans, `write` marks the next kept slot | in-place filtering / compaction |
| **Opposite ends** | `l = 0`, `r = n-1`, moving inward | sorted pair sums, palindromes, containers |
| **Fix one + two pointers** | loop `i`, then opposite ends on the rest | 3Sum, 4Sum |
| **Three pointers** | `low`, `mid`, `high` | 3-way partition ([[Dutch National Flag]]) |
| **Fast / slow** | one moves 2×, the other 1× | linked-list middle / cycle (Day 8) |
| **Sliding window** | both move forward, bounding a window | subarray/substring → [[Sliding Window]] |

---

## 1. Read / write template
```cpp
int write = 0;
for (int read = 0; read < nums.size(); read++) {
    if (keep(nums[read]))
        nums[write++] = nums[read];   // or swap(...), to preserve the rest
}
return write;   // new length
```

## 2. Opposite-ends template
```cpp
int l = 0, r = (int)nums.size() - 1;
while (l < r) {
    if (/* found */) { ...; }
    else if (/* need bigger */) l++;
    else r--;
}
```

### Why moving one pointer is safe (the key proof)
- **Sorted pair sum** ([[LC 167 - Two Sum II]]): if `a[l] + a[r] < target`, then `a[l]` plus **any** element at or left of `r` is also too small. `a[l]` can never be in an answer, so drop it with `l++`.
- **Container** ([[LC 11 - Container With Most Water]]): the shorter wall caps the height. Pairing it with any inner wall only shrinks the width, so the shorter wall can never do better. Drop it.
- **Trapping water** ([[LC 42 - Trapping Rain Water]]): the side with the smaller wall has its water level decided by its own running max, because a taller wall is guaranteed on the other side.

## 3. Fix one, then two pointers (k-Sum)
Sort the array. For each `i`, run the opposite-ends search on `i+1 .. n-1`. That's O(n²) for 3Sum and O(n³) for 4Sum.
**Skip duplicates** both for `i` and after each found triple.

## Checklist when you see a problem
- Is the array **sorted**, or can I sort it? (Sorting loses the original indices.)
- Am I looking for a **pair / triplet** with some sum? → opposite ends
- Does it need to be **in place**? → read/write or swap-based
- Palindrome / symmetric? → opposite ends

## Problems
- Read/write: [[LC 26 - Remove Duplicates from Sorted Array]], [[LC 283 - Move Zeroes]]
- Opposite ends: [[LC 125 - Valid Palindrome]], [[LC 167 - Two Sum II]], [[LC 11 - Container With Most Water]], [[LC 42 - Trapping Rain Water]]
- Fix one + two pointers: [[LC 15 - 3Sum]]
- Three pointers: [[LC 75 - Sort Colors]]
- Merging from the end: [[LC 88 - Merge Sorted Array]]
