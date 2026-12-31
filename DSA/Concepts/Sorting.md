---
tags: [concept]
---
# Sorting

Back to [[00 Home]] · Works on [[Array]] · Day: [[Day 05]]

## Why it matters
Sorting is often **step 1** that makes everything else easy: two pointers ([[LC 15 - 3Sum]]), intervals ([[Intervals]]), greedy, binary search, and grouping duplicates together.
Any sort that works by **comparing** elements needs at least **Ω(n log n)** comparisons.

## Algorithm cheat sheet
| Algorithm | Best | Avg | Worst | Space | Stable | Note |
|---|---|---|---|---|---|---|
| Bubble | n | n² | n² | 1 | ✅ | swap neighbours, early exit if no swaps |
| Selection | n² | n² | n² | 1 | ❌ | pick the min each pass, fewest swaps |
| Insertion | n | n² | n² | 1 | ✅ | great for **nearly sorted** / small n |
| **Merge** | n log n | n log n | n log n | n | ✅ | divide, sort halves, merge |
| **Quick** | n log n | n log n | n² | log n | ❌ | partition around a pivot, use a **random** pivot |
| Heap | n log n | n log n | n log n | 1 | ❌ | Day 15 |
| Counting | n+k | n+k | n+k | k | ✅ | small value range `k` |

**Stable** = equal elements keep their original order. That matters when you sort by one key after already sorting by another.

## Merge sort: the idea
1. Split in half, 2. sort each half recursively, 3. **merge** the two sorted halves with two pointers.
Recurrence `T(n) = 2T(n/2) + O(n)` → O(n log n).
**Also used for:** counting inversions (while merging, when `a[j] < a[i]`, add `mid - i + 1`), merging k lists, and external sorting.

## Quick sort: the idea
1. Pick a pivot, 2. **partition** the array into `< pivot | == pivot | > pivot`, 3. recurse on each side.
- A bad pivot (always first or last element on a sorted array) gives O(n²) → **pick it at random**.
- With many duplicates, use a **3-way partition** ([[Dutch National Flag]]).
- **Quickselect** (Day 15, LC 215): recurse into only one side → O(n) average for the k-th element.

## C++ sorting
```cpp
sort(v.begin(), v.end());                       // ascending, introsort, NOT stable
sort(v.begin(), v.end(), greater<int>());       // descending
stable_sort(v.begin(), v.end(), cmp);           // stable (merge sort based)

// custom comparator: return true if a should come BEFORE b
sort(v.begin(), v.end(), [](const vector<int>& a, const vector<int>& b) {
    return a[1] < b[1];                         // by end time
});

// pairs / vectors compare lexicographically by default
vector<pair<int,int>> p; sort(p.begin(), p.end());   // by first, then second
```

## Comparator traps
- The comparator must be a **strict weak ordering**. Use `<`, **never `<=`**. With `<=`, `std::sort` can crash or misbehave when elements are equal.
- Take parameters by `const&` (`const vector<int>& a`). Copying vectors inside the comparator is slow.
- `std::sort` is **not stable**. Use `stable_sort` if you need ties kept in order.

## Problems
- [[LC 912 - Sort an Array]] (implement merge sort + quick sort)
- [[LC 88 - Merge Sorted Array]] (the merge step)
- Sorting as preprocessing: [[LC 56 - Merge Intervals]], [[LC 435 - Non-overlapping Intervals]], [[LC 15 - 3Sum]], [[LC 49 - Group Anagrams]]
- Counting sort: [[LC 75 - Sort Colors]]
