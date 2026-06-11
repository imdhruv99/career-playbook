# DSA Study Plan (Secondary Track)

> Goal: comfortable at easy/medium across core patterns; ramp to medium-hard only for List 2 stretch companies.
> Cadence: 3–4 problems/week (Thu block). Bank: `Questions/DSA.json` (graphs etc. already curated).
> Language: Python primary (your strength), Java as backup for FAANG-style rounds.

---

## 8-Week Pattern Rotation (then loop with harder variants)

| Week | Pattern | Core problems | Why it matters for your roles |
|---|---|---|---|
| 1 | Arrays, Hashing, Two Pointers | Two Sum, Group Anagrams, Container With Most Water, Product Except Self | Bread-and-butter screens |
| 2 | Sliding Window, Prefix Sum | Longest Substring No Repeat, Min Window Substring, Subarray Sum=K | Stream/window intuition (maps to Flink windows) |
| 3 | Stack, Queue, Monotonic | Valid Parentheses, Daily Temperatures, Min Stack | Parsing/log problems |
| 4 | Linked List, Fast/Slow | Reverse List, Detect Cycle, Merge K Sorted | Pointer fluency |
| 5 | Trees, BST, Traversals | Level Order, Validate BST, LCA, Serialize/Deserialize | Hierarchies, recursion |
| 6 | Graphs (BFS/DFS/Topo) | Number of Islands, Course Schedule, Clone Graph, Dijkstra | **Your bank's focus**; DAGs ↔ Dagster/Airflow |
| 7 | Heaps, Intervals, Greedy | Top K Elements, Merge Intervals, Task Scheduler | Scheduling/prioritization |
| 8 | DP (1D/2D basics) | Climbing Stairs, House Robber, Coin Change, LCS, Edit Distance | Most-feared; do basics solidly |

> Use `Questions/DSA.json` graph set in Week 6; it already has Python + Java solutions and learning links.

---

## Daily Method (45–60 min/problem)
1. Read; restate; clarify constraints + examples.
2. Brute force first; state time/space.
3. Optimize; identify the pattern; code it.
4. Test edge cases by hand.
5. Re-implement from scratch next day if you struggled (spaced repetition).

## Targets by Application Phase
- **Months 1–2 (List 1, List 3 low-DSA):** easy/medium fluency is enough.
- **Months 3–4 (List 2 warmup, List 4):** consistent medium; 1 hard/week.
- **Months 5–6 (List 2 top, List 5 US):** medium-hard; timed mocks 2×/week.

## Mock Cadence
- 1 timed mock/week from Month 3 (Pramp/peer); 2/week from Month 5.
- Always verbalize reasoning — communication scores as much as correctness.

## SQL + Core CS (lighter, weekend)
- `Questions/SQL_Questions.json`: window functions, joins, aggregation, CTEs (data/ML roles love these).
- `Questions/Core_CS_Questions.json`: OS (processes/threads, scheduling), networking (TCP, DNS — you configured DNS in cloud bringups), DB (indexes, isolation, ACID).
