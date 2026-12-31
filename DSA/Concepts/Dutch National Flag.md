---
tags: [concept]
---
# Dutch National Flag (3-way partition)

Back to [[00 Home]] · Special case of [[Two Pointers]] · Day: [[Day 02]]

## Core idea
Sort an array that holds only **three kinds of values** (0/1/2, or less/equal/greater than a pivot) in **one pass, O(1) space**. Proposed by Dijkstra.

Three pointers split the array into four regions:
```
[0 .. low-1]   = 0s        (done)
[low .. mid-1] = 1s        (done)
[mid .. high]  = unknown   (still to process)
[high+1 .. n-1]= 2s        (done)
```

## Template
```cpp
int low = 0, mid = 0, high = (int)nums.size() - 1;
while (mid <= high) {
    if (nums[mid] == 0)      swap(nums[low++], nums[mid++]);
    else if (nums[mid] == 1) mid++;
    else                     swap(nums[mid], nums[high--]);   // no mid++ here!
}
```

## Why there's no `mid++` after swapping with `high`
The value that comes back from `high` hasn't been looked at yet, so `mid` must check it.
When we swap with `low`, the value that comes back is already known to be a 1 (or it's the same element), so `mid++` is safe.

## Where else it appears
- 3-way **quicksort** partitioning (handles many duplicates well) → [[LC 912 - Sort an Array]], [[Sorting]]
- Partitioning around a pivot: `< p`, `== p`, `> p`

## Problems
- [[LC 75 - Sort Colors]]
