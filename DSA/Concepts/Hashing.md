---
tags: [concept]
---
# Hashing

Back to [[00 Home]] · Uses [[Hash Map]], [[Hash Set]]

## Core idea
Trade **space for time**. Store what you've already seen in a hash map or set so later lookups cost **O(1)** on average, not an O(n) scan.

## When to reach for it
- "Have I seen X before?" → [[Hash Set]]
- "Where / how many times have I seen X?" → [[Hash Map]] (value → index / count)
- "Find a pair that sums to target": look up `target - x` while you scan
- "Group things that are equivalent": map a **canonical key** to a list
- "Count subarrays with sum K": map each prefix sum to how many times it occurred ([[Prefix Sum]] + hashing)

## Templates
```cpp
// seen-before check
unordered_set<int> seen;
for (int x : nums) {
    if (seen.count(x)) { /* duplicate */ }
    seen.insert(x);
}

// complement lookup (store index)
unordered_map<int, int> idx;
for (int i = 0; i < nums.size(); i++) {
    if (idx.count(target - nums[i])) return {idx[target - nums[i]], i};
    idx[nums[i]] = i;
}

// counting
unordered_map<int, int> cnt;
for (int x : nums) cnt[x]++;      // missing key starts at 0
```

## Traps
- Check before you insert, or an element can pair with itself (Two Sum).
- `map[key]` **inserts** a default 0 when the key is missing. To only check, use `count()` or `find()`.
- `unordered_map` can't hash `vector` or `pair` by default. Use a `string` key, an ordered `map`, or a custom hash.
- Hackers on Codeforces can trigger anti-hash O(n) worst cases. That doesn't matter on LeetCode.
- Hashing is O(1) on average; the worst case is O(n), which interviewers rarely ask about.
- `unordered_*` = hash table, O(1) average. `map`/`set` = red-black tree, O(log n), but sorted.

## Problems
- [[LC 1 - Two Sum]]
- [[LC 217 - Contains Duplicate]]
- [[LC 169 - Majority Element]]
- [[LC 242 - Valid Anagram]]
- [[LC 49 - Group Anagrams]]
- [[LC 560 - Subarray Sum Equals K]]
- [[LC 128 - Longest Consecutive Sequence]]
- [[LC 3 - Longest Substring Without Repeating Characters]] (last-seen index map)
