# Algorithms & Data Structures Reference

## Complexity quick-pick

| Goal | Structure | Time |
|------|-----------|------|
| Lookup by key | `dict` / `set` | O(1) avg |
| Top-k items | `heapq.nlargest` | O(n log k) |
| Sorted insert | `bisect.insort` | O(log n) |
| Sliding window max | `deque` monotonic | O(n) |
| Union-Find | `DSU` class | O(α(n)) amortized |
| Graph shortest path | Dijkstra + `heapq` | O((V+E) log V) |
| BFS level order | `deque` | O(V+E) |

## Patterns

**Two pointers**: sorted array problems, palindromes, pair sum.
**Sliding window**: substring, subarray with constraint.
**Binary search**: sorted search, search on answer space.
**DFS/BFS**: trees, graphs, connected components, shortest path.
**Dynamic programming**: overlapping subproblems + optimal substructure. Start with memoization, convert to tabulation if needed.
**Greedy**: prove exchange argument first. Never assume greedy without proof.

## Python one-liners worth knowing

```python
from collections import Counter, defaultdict, deque
from heapq import heappush, heappop, nlargest, nsmallest
from itertools import accumulate, combinations, permutations, groupby
from functools import lru_cache, reduce
from bisect import bisect_left, bisect_right, insort
import math, operator
```
