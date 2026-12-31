---
tags: [plan]
start: 2026-12-11
---
# DSA — 20-Day Revision Plan

Back to [[00 Home]]

Each day follows the same loop:
1. Read the day's **concepts** (notes get written when we reach that day).
2. Solve the problems yourself first. Read the note only if you're stuck for more than 20–25 min.
3. Tick the box and set `status:` in the problem note to `solved` or `revise`.
4. **Spaced revision:** before starting Day N, redo 2–3 problems from Day N−1, N−3 and N−7, using only their one-line ideas.

| Day | Topic | Status |
|---|---|---|
| 1 | Arrays, Strings, Prefix Sum, Kadane, Hashing | notes ✅ |
| 2 | Two Pointers | notes ✅ |
| 3 | Sliding Window | notes ✅ |
| 4 | Binary Search (incl. search on answer) | notes ✅ |
| 5 | Sorting, Intervals & Matrix | notes ✅ |
| 6 | Stack | |
| 7 | Monotonic Stack & Queue / Deque | |
| 8 | Linked List I | |
| 9 | Linked List II + LRU | |
| 10 | Recursion & Backtracking I | |
| 11 | Backtracking II | |
| 12 | Binary Trees I — traversals | |
| 13 | Binary Trees II | |
| 14 | BST & Trie | |
| 15 | Heap / Priority Queue | |
| 16 | Graphs I — BFS / DFS | |
| 17 | Graphs II — Topo Sort, Union-Find, Shortest Paths, MST | |
| 18 | Greedy & Bit Manipulation | |
| 19 | Dynamic Programming I — 1D & Knapsack | |
| 20 | Dynamic Programming II — 2D, Strings, Grids | |

---

## Day 1 — Arrays, Strings, Prefix Sum, Kadane, Hashing ✅
See [[Day 01]].

---

## Day 2 — Two Pointers ✅
Notes: [[Day 02]]
**Concepts:** opposite-end pointers, sorted pair sums, skipping duplicates, Dutch National Flag (3-way partition), left max / right max
- [ ] [Valid Palindrome — #125](https://leetcode.com/problems/valid-palindrome/) — Two Pointers / Strings
- [ ] [Two Sum II — Input Array Is Sorted — #167](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) — Two Pointers
- [ ] [3Sum — #15](https://leetcode.com/problems/3sum/) — Sorting + Two Pointers
- [ ] [Container With Most Water — #11](https://leetcode.com/problems/container-with-most-water/) — Two Pointers / Greedy
- [ ] [Sort Colors — #75](https://leetcode.com/problems/sort-colors/) — Dutch National Flag
- [ ] [Trapping Rain Water — #42](https://leetcode.com/problems/trapping-rain-water/) — Two Pointers / Prefix Max

## Day 3 — Sliding Window ✅
Notes: [[Day 03]]
**Concepts:** fixed vs variable windows, the expand/shrink template, window + frequency map, "at most K" trick
- [ ] [Maximum Average Subarray I — #643](https://leetcode.com/problems/maximum-average-subarray-i/) — Fixed Window
- [ ] [Longest Substring Without Repeating Characters — #3](https://leetcode.com/problems/longest-substring-without-repeating-characters/) — Variable Window / Hashing
- [ ] [Minimum Size Subarray Sum — #209](https://leetcode.com/problems/minimum-size-subarray-sum/) — Variable Window
- [ ] [Max Consecutive Ones III — #1004](https://leetcode.com/problems/max-consecutive-ones-iii/) — Variable Window
- [ ] [Longest Repeating Character Replacement — #424](https://leetcode.com/problems/longest-repeating-character-replacement/) — Window + Frequency
- [ ] [Permutation in String — #567](https://leetcode.com/problems/permutation-in-string/) — Fixed Window + Frequency
- [ ] [Minimum Window Substring — #76](https://leetcode.com/problems/minimum-window-substring/) — Variable Window + Frequency

## Day 4 — Binary Search ✅
Notes: [[Day 04]]
**Concepts:** `lo/hi/mid` templates, lower/upper bound, rotated arrays, binary search on the answer space (monotonic predicate)
- [ ] [Binary Search — #704](https://leetcode.com/problems/binary-search/) — Binary Search
- [ ] [Find First and Last Position of Element — #34](https://leetcode.com/problems/find-first-and-last-position-of-element-in-sorted-array/) — Lower / Upper Bound
- [ ] [Search in Rotated Sorted Array — #33](https://leetcode.com/problems/search-in-rotated-sorted-array/) — Modified Binary Search
- [ ] [Find Minimum in Rotated Sorted Array — #153](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) — Modified Binary Search
- [ ] [Search a 2D Matrix — #74](https://leetcode.com/problems/search-a-2d-matrix/) — Binary Search on 2D
- [ ] [Koko Eating Bananas — #875](https://leetcode.com/problems/koko-eating-bananas/) — Search on Answer
- [ ] [Capacity To Ship Packages Within D Days — #1011](https://leetcode.com/problems/capacity-to-ship-packages-within-d-days/) — Search on Answer
- [ ] [Median of Two Sorted Arrays — #4](https://leetcode.com/problems/median-of-two-sorted-arrays/) — Binary Search on Partition

## Day 5 — Sorting, Intervals & Matrix ✅
Notes: [[Day 05]]
**Concepts:** merge sort, quick sort, counting sort, stability, custom comparators in C++, interval sorting, in-place matrix tricks
- [ ] [Sort an Array — #912](https://leetcode.com/problems/sort-an-array/) — Implement Merge Sort + Quick Sort
- [ ] [Merge Sorted Array — #88](https://leetcode.com/problems/merge-sorted-array/) — Two Pointers from the End
- [ ] [Merge Intervals — #56](https://leetcode.com/problems/merge-intervals/) — Sorting / Intervals
- [ ] [Insert Interval — #57](https://leetcode.com/problems/insert-interval/) — Intervals
- [ ] [Non-overlapping Intervals — #435](https://leetcode.com/problems/non-overlapping-intervals/) — Intervals / Greedy
- [ ] [Rotate Image — #48](https://leetcode.com/problems/rotate-image/) — Matrix (transpose + reverse)
- [ ] [Spiral Matrix — #54](https://leetcode.com/problems/spiral-matrix/) — Matrix Simulation
- [ ] [Set Matrix Zeroes — #73](https://leetcode.com/problems/set-matrix-zeroes/) — Matrix / In-place Markers

## Day 6 — Stack
**Concepts:** LIFO, `std::stack`, matching brackets, expression evaluation, stack of pairs / states
- [ ] [Valid Parentheses — #20](https://leetcode.com/problems/valid-parentheses/) — Stack
- [ ] [Min Stack — #155](https://leetcode.com/problems/min-stack/) — Stack Design
- [ ] [Evaluate Reverse Polish Notation — #150](https://leetcode.com/problems/evaluate-reverse-polish-notation/) — Stack / Expressions
- [ ] [Simplify Path — #71](https://leetcode.com/problems/simplify-path/) — Stack / Strings
- [ ] [Asteroid Collision — #735](https://leetcode.com/problems/asteroid-collision/) — Stack Simulation
- [ ] [Decode String — #394](https://leetcode.com/problems/decode-string/) — Stack / Nested Structure

## Day 7 — Monotonic Stack & Queue / Deque
**Concepts:** next greater / smaller element, monotonic stack template, `std::queue`, `std::deque`, monotonic deque
- [ ] [Next Greater Element I — #496](https://leetcode.com/problems/next-greater-element-i/) — Monotonic Stack
- [ ] [Next Greater Element II — #503](https://leetcode.com/problems/next-greater-element-ii/) — Monotonic Stack (circular)
- [ ] [Daily Temperatures — #739](https://leetcode.com/problems/daily-temperatures/) — Monotonic Stack
- [ ] [Largest Rectangle in Histogram — #84](https://leetcode.com/problems/largest-rectangle-in-histogram/) — Monotonic Stack
- [ ] [Implement Queue using Stacks — #232](https://leetcode.com/problems/implement-queue-using-stacks/) — Queue / Stack Design
- [ ] [Sliding Window Maximum — #239](https://leetcode.com/problems/sliding-window-maximum/) — Monotonic Deque

## Day 8 — Linked List I
**Concepts:** `ListNode*`, dummy head, iterative reversal, fast/slow pointers (Floyd), memory management in C++
- [ ] [Reverse Linked List — #206](https://leetcode.com/problems/reverse-linked-list/) — Linked List
- [ ] [Merge Two Sorted Lists — #21](https://leetcode.com/problems/merge-two-sorted-lists/) — Linked List / Dummy Node
- [ ] [Middle of the Linked List — #876](https://leetcode.com/problems/middle-of-the-linked-list/) — Fast & Slow Pointers
- [ ] [Linked List Cycle — #141](https://leetcode.com/problems/linked-list-cycle/) — Floyd's Cycle Detection
- [ ] [Remove Nth Node From End of List — #19](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) — Two Pointers with a Gap
- [ ] [Palindrome Linked List — #234](https://leetcode.com/problems/palindrome-linked-list/) — Middle + Reverse

## Day 9 — Linked List II + LRU
**Concepts:** cycle start proof, list arithmetic, interleaving, hash map + doubly linked list
- [ ] [Linked List Cycle II — #142](https://leetcode.com/problems/linked-list-cycle-ii/) — Floyd (find start)
- [ ] [Intersection of Two Linked Lists — #160](https://leetcode.com/problems/intersection-of-two-linked-lists/) — Two Pointers
- [ ] [Add Two Numbers — #2](https://leetcode.com/problems/add-two-numbers/) — Linked List / Carry
- [ ] [Reorder List — #143](https://leetcode.com/problems/reorder-list/) — Middle + Reverse + Merge
- [ ] [Copy List with Random Pointer — #138](https://leetcode.com/problems/copy-list-with-random-pointer/) — Hashing / Interleaving
- [ ] [LRU Cache — #146](https://leetcode.com/problems/lru-cache/) — Hash Map + Doubly Linked List
- [ ] [Reverse Nodes in k-Group — #25](https://leetcode.com/problems/reverse-nodes-in-k-group/) — Linked List Reversal

## Day 10 — Recursion & Backtracking I
**Concepts:** recursion tree, base case, pick / not-pick, choose → explore → un-choose, handling duplicates (sort + skip), time complexity of recursion
- [ ] [Subsets — #78](https://leetcode.com/problems/subsets/) — Pick / Not-Pick
- [ ] [Subsets II — #90](https://leetcode.com/problems/subsets-ii/) — Backtracking with Duplicates
- [ ] [Permutations — #46](https://leetcode.com/problems/permutations/) — Backtracking / Swapping
- [ ] [Combination Sum — #39](https://leetcode.com/problems/combination-sum/) — Backtracking (unlimited reuse)
- [ ] [Combination Sum II — #40](https://leetcode.com/problems/combination-sum-ii/) — Backtracking with Duplicates
- [ ] [Generate Parentheses — #22](https://leetcode.com/problems/generate-parentheses/) — Backtracking with Constraints

## Day 11 — Backtracking II
**Concepts:** grid backtracking (mark/unmark), pruning, constraint checking with sets or bitmasks
- [ ] [Letter Combinations of a Phone Number — #17](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) — Backtracking
- [ ] [Palindrome Partitioning — #131](https://leetcode.com/problems/palindrome-partitioning/) — Backtracking / Strings
- [ ] [Word Search — #79](https://leetcode.com/problems/word-search/) — Grid Backtracking
- [ ] [N-Queens — #51](https://leetcode.com/problems/n-queens/) — Backtracking / Constraints
- [ ] [Sudoku Solver — #37](https://leetcode.com/problems/sudoku-solver/) — Backtracking / Constraints

## Day 12 — Binary Trees I (Traversals)
**Concepts:** `TreeNode*`, pre/in/post order (recursive and iterative), level order with a queue, height/depth, recursion on trees
- [ ] [Binary Tree Inorder Traversal — #94](https://leetcode.com/problems/binary-tree-inorder-traversal/) — DFS (recursive + iterative)
- [ ] [Binary Tree Preorder Traversal — #144](https://leetcode.com/problems/binary-tree-preorder-traversal/) — DFS
- [ ] [Binary Tree Postorder Traversal — #145](https://leetcode.com/problems/binary-tree-postorder-traversal/) — DFS
- [ ] [Binary Tree Level Order Traversal — #102](https://leetcode.com/problems/binary-tree-level-order-traversal/) — BFS
- [ ] [Maximum Depth of Binary Tree — #104](https://leetcode.com/problems/maximum-depth-of-binary-tree/) — DFS
- [ ] [Invert Binary Tree — #226](https://leetcode.com/problems/invert-binary-tree/) — DFS
- [ ] [Same Tree — #100](https://leetcode.com/problems/same-tree/) — DFS
- [ ] [Symmetric Tree — #101](https://leetcode.com/problems/symmetric-tree/) — DFS

## Day 13 — Binary Trees II
**Concepts:** returning info bottom-up (height + answer), global answer variable, LCA, building trees from traversals, serialization
- [ ] [Diameter of Binary Tree — #543](https://leetcode.com/problems/diameter-of-binary-tree/) — Bottom-up DFS
- [ ] [Balanced Binary Tree — #110](https://leetcode.com/problems/balanced-binary-tree/) — Bottom-up DFS
- [ ] [Binary Tree Right Side View — #199](https://leetcode.com/problems/binary-tree-right-side-view/) — BFS / DFS
- [ ] [Lowest Common Ancestor of a Binary Tree — #236](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-tree/) — DFS
- [ ] [Construct Binary Tree from Preorder and Inorder — #105](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) — DFS + Hashing
- [ ] [Binary Tree Maximum Path Sum — #124](https://leetcode.com/problems/binary-tree-maximum-path-sum/) — Bottom-up DFS
- [ ] [Serialize and Deserialize Binary Tree — #297](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) — BFS / DFS Design

## Day 14 — BST & Trie
**Concepts:** BST property, inorder = sorted, search/insert/delete, range validation, Trie node structure
- [ ] [Search in a Binary Search Tree — #700](https://leetcode.com/problems/search-in-a-binary-search-tree/) — BST
- [ ] [Insert into a Binary Search Tree — #701](https://leetcode.com/problems/insert-into-a-binary-search-tree/) — BST
- [ ] [Delete Node in a BST — #450](https://leetcode.com/problems/delete-node-in-a-bst/) — BST
- [ ] [Validate Binary Search Tree — #98](https://leetcode.com/problems/validate-binary-search-tree/) — BST / Range DFS
- [ ] [Kth Smallest Element in a BST — #230](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) — Inorder Traversal
- [ ] [Lowest Common Ancestor of a BST — #235](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) — BST
- [ ] [Implement Trie (Prefix Tree) — #208](https://leetcode.com/problems/implement-trie-prefix-tree/) — Trie
- [ ] [Design Add and Search Words Data Structure — #211](https://leetcode.com/problems/design-add-and-search-words-data-structure/) — Trie + DFS

## Day 15 — Heap / Priority Queue
**Concepts:** binary heap internals, `priority_queue` (max by default, `greater<>` for min), custom comparators, top-K pattern, two heaps
- [ ] [Kth Largest Element in an Array — #215](https://leetcode.com/problems/kth-largest-element-in-an-array/) — Min-Heap of size K / Quickselect
- [ ] [Kth Largest Element in a Stream — #703](https://leetcode.com/problems/kth-largest-element-in-a-stream/) — Min-Heap
- [ ] [Top K Frequent Elements — #347](https://leetcode.com/problems/top-k-frequent-elements/) — Heap / Bucket Sort
- [ ] [K Closest Points to Origin — #973](https://leetcode.com/problems/k-closest-points-to-origin/) — Max-Heap
- [ ] [Merge k Sorted Lists — #23](https://leetcode.com/problems/merge-k-sorted-lists/) — Min-Heap / Linked List
- [ ] [Task Scheduler — #621](https://leetcode.com/problems/task-scheduler/) — Heap / Greedy
- [ ] [Find Median from Data Stream — #295](https://leetcode.com/problems/find-median-from-data-stream/) — Two Heaps

## Day 16 — Graphs I (BFS / DFS)
**Concepts:** adjacency list vs matrix, BFS (shortest path in unweighted graphs), DFS, visited arrays, grids as graphs, multi-source BFS, bipartite colouring
- [ ] [Flood Fill — #733](https://leetcode.com/problems/flood-fill/) — DFS / BFS on Grid
- [ ] [Number of Islands — #200](https://leetcode.com/problems/number-of-islands/) — DFS / BFS on Grid
- [ ] [Max Area of Island — #695](https://leetcode.com/problems/max-area-of-island/) — DFS on Grid
- [ ] [Rotting Oranges — #994](https://leetcode.com/problems/rotting-oranges/) — Multi-source BFS
- [ ] [Clone Graph — #133](https://leetcode.com/problems/clone-graph/) — DFS / BFS + Hashing
- [ ] [Pacific Atlantic Water Flow — #417](https://leetcode.com/problems/pacific-atlantic-water-flow/) — Reverse DFS from Borders
- [ ] [Is Graph Bipartite? — #785](https://leetcode.com/problems/is-graph-bipartite/) — BFS Colouring
- [ ] [Word Ladder — #127](https://leetcode.com/problems/word-ladder/) — BFS Shortest Path

## Day 17 — Graphs II (Topo Sort, Union-Find, Shortest Paths, MST)
**Concepts:** Kahn's algorithm + DFS topo sort, cycle detection, DSU (path compression + union by rank), Dijkstra, Bellman-Ford, Floyd-Warshall, Prim / Kruskal
- [ ] [Course Schedule — #207](https://leetcode.com/problems/course-schedule/) — Topological Sort / Cycle Detection
- [ ] [Course Schedule II — #210](https://leetcode.com/problems/course-schedule-ii/) — Topological Sort (Kahn's)
- [ ] [Number of Provinces — #547](https://leetcode.com/problems/number-of-provinces/) — Union-Find / DFS
- [ ] [Redundant Connection — #684](https://leetcode.com/problems/redundant-connection/) — Union-Find
- [ ] [Network Delay Time — #743](https://leetcode.com/problems/network-delay-time/) — Dijkstra
- [ ] [Cheapest Flights Within K Stops — #787](https://leetcode.com/problems/cheapest-flights-within-k-stops/) — Bellman-Ford / BFS
- [ ] [Find the City With the Smallest Number of Neighbors at a Threshold Distance — #1334](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/) — Floyd-Warshall
- [ ] [Min Cost to Connect All Points — #1584](https://leetcode.com/problems/min-cost-to-connect-all-points/) — MST (Prim / Kruskal)

## Day 18 — Greedy & Bit Manipulation
**Concepts:** when greedy works (exchange argument), reach / farthest-jump greedy, XOR properties, `n & (n-1)`, bit masks, `__builtin_popcount`
- [ ] [Jump Game — #55](https://leetcode.com/problems/jump-game/) — Greedy
- [ ] [Jump Game II — #45](https://leetcode.com/problems/jump-game-ii/) — Greedy / BFS Levels
- [ ] [Gas Station — #134](https://leetcode.com/problems/gas-station/) — Greedy
- [ ] [Partition Labels — #763](https://leetcode.com/problems/partition-labels/) — Greedy / Hashing
- [ ] [Single Number — #136](https://leetcode.com/problems/single-number/) — XOR
- [ ] [Missing Number — #268](https://leetcode.com/problems/missing-number/) — XOR / Math
- [ ] [Number of 1 Bits — #191](https://leetcode.com/problems/number-of-1-bits/) — Bit Manipulation
- [ ] [Counting Bits — #338](https://leetcode.com/problems/counting-bits/) — Bits + DP

## Day 19 — Dynamic Programming I (1D & Knapsack)
**Concepts:** recursion → memoisation → tabulation → space optimisation, state + transition, 0/1 vs unbounded knapsack, LIS (O(n²) and O(n log n))
- [ ] [Climbing Stairs — #70](https://leetcode.com/problems/climbing-stairs/) — 1D DP
- [ ] [Min Cost Climbing Stairs — #746](https://leetcode.com/problems/min-cost-climbing-stairs/) — 1D DP
- [ ] [House Robber — #198](https://leetcode.com/problems/house-robber/) — 1D DP (pick / skip)
- [ ] [House Robber II — #213](https://leetcode.com/problems/house-robber-ii/) — 1D DP (circular)
- [ ] [Coin Change — #322](https://leetcode.com/problems/coin-change/) — Unbounded Knapsack
- [ ] [Partition Equal Subset Sum — #416](https://leetcode.com/problems/partition-equal-subset-sum/) — 0/1 Knapsack
- [ ] [Longest Increasing Subsequence — #300](https://leetcode.com/problems/longest-increasing-subsequence/) — DP / Binary Search
- [ ] [Word Break — #139](https://leetcode.com/problems/word-break/) — DP + Hashing

## Day 20 — Dynamic Programming II (2D, Strings, Grids)
**Concepts:** grid DP, two-string DP (`dp[i][j]`), interval / palindrome DP, state-machine DP, how to spot DP
- [ ] [Unique Paths — #62](https://leetcode.com/problems/unique-paths/) — Grid DP
- [ ] [Minimum Path Sum — #64](https://leetcode.com/problems/minimum-path-sum/) — Grid DP
- [ ] [Coin Change II — #518](https://leetcode.com/problems/coin-change-ii/) — Counting Knapsack
- [ ] [Longest Common Subsequence — #1143](https://leetcode.com/problems/longest-common-subsequence/) — Two-String DP
- [ ] [Edit Distance — #72](https://leetcode.com/problems/edit-distance/) — Two-String DP
- [ ] [Longest Palindromic Substring — #5](https://leetcode.com/problems/longest-palindromic-substring/) — Expand Around Center / Interval DP
- [ ] [Best Time to Buy and Sell Stock with Cooldown — #309](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) — State-Machine DP

---

## After Day 20
- Full revision pass: go through `status: revise` problems first
- Not covered here (add if needed): segment tree / Fenwick tree, KMP / Z-algorithm, advanced graph (SCC, bridges), digit / bitmask DP
