# DSA Roadmap

DSA interview prep is mostly pattern recognition plus clear communication. Your target is not memorizing solutions. Your target is seeing the shape of the problem quickly, explaining tradeoffs, implementing cleanly, and testing edge cases.

## DSA Dependency Graph

```mermaid
flowchart TD
    A[Big O] --> B[Arrays and Strings]
    B --> C[Hashing]
    B --> D[Two Pointers]
    B --> E[Sliding Window]
    B --> F[Binary Search]
    C --> G[Stacks and Queues]
    G --> H[Monotonic Stack and Queue]
    G --> I[Linked Lists]
    I --> J[Trees]
    J --> K[Recursion and Backtracking]
    J --> L[Heaps]
    K --> M[Graphs]
    M --> N[Topological Sort]
    M --> O[Union Find]
    K --> P[Dynamic Programming]
    F --> P
    L --> Q[Advanced Mixed Problems]
    P --> Q
    O --> Q
```

## Study Method For Every Problem

1. Restate the problem in your own words.
2. Ask about constraints, input size, duplicates, ordering, invalid input, and edge cases.
3. Write the brute force approach.
4. Identify the bottleneck.
5. Choose a pattern.
6. Explain complexity before coding.
7. Code slowly and cleanly.
8. Test with normal, edge, and adversarial cases.
9. After solving, write the pattern in your error log.

## Phase 1: Complexity And Core Containers

### Topics

- Big O for time and space.
- Arrays/lists.
- Strings.
- Hash maps and sets.
- Sorting basics.
- Prefix sums.

### Must Know

- Difference between `O(n)`, `O(n log n)`, and `O(n^2)`.
- When sorting helps.
- When a hash map converts repeated search into constant-time lookup.
- Prefix sum for repeated range queries.

### Practice Problems

- Two Sum
- Contains Duplicate
- Valid Anagram
- Group Anagrams
- Product of Array Except Self
- Top K Frequent Elements
- Encode and Decode Strings
- Longest Consecutive Sequence
- Range Sum Query

### Interview Signals

The interviewer is checking whether you can avoid unnecessary nested loops and use the right data structure.

## Phase 2: Two Pointers, Sliding Window, Binary Search

### Topics

- Opposite-direction two pointers.
- Same-direction two pointers.
- Fixed-size sliding window.
- Variable-size sliding window.
- Binary search on index.
- Binary search on answer.

### Must Know

- Use two pointers when the input is sorted or when tracking a pair/range.
- Use sliding window when you need a best subarray/substring under a condition.
- Use binary search on answer when you can ask, "Can I achieve X?"

### Practice Problems

- Valid Palindrome
- 3Sum
- Container With Most Water
- Best Time to Buy and Sell Stock
- Longest Substring Without Repeating Characters
- Longest Repeating Character Replacement
- Minimum Window Substring
- Binary Search
- Search in Rotated Sorted Array
- Find Minimum in Rotated Sorted Array
- Koko Eating Bananas

## Phase 3: Linked Lists, Stacks, Queues

### Topics

- Pointer manipulation.
- Fast and slow pointers.
- Reversal.
- Stack-based parsing.
- Monotonic stack.
- Queue and deque.

### Practice Problems

- Reverse Linked List
- Merge Two Sorted Lists
- Linked List Cycle
- Reorder List
- Remove Nth Node From End
- LRU Cache
- Valid Parentheses
- Min Stack
- Evaluate Reverse Polish Notation
- Daily Temperatures
- Largest Rectangle in Histogram
- Sliding Window Maximum

### Common Mistakes

- Losing the next pointer during reversal.
- Not handling empty or one-node lists.
- Forgetting that monotonic stack stores candidates, not necessarily final answers.

## Phase 4: Trees And Recursion

### Topics

- DFS preorder, inorder, postorder.
- BFS level order.
- Binary search trees.
- Tree height and diameter.
- Lowest common ancestor.
- Serialization.

### Practice Problems

- Maximum Depth of Binary Tree
- Same Tree
- Invert Binary Tree
- Binary Tree Level Order Traversal
- Validate Binary Search Tree
- Kth Smallest Element in BST
- Lowest Common Ancestor
- Binary Tree Maximum Path Sum
- Serialize and Deserialize Binary Tree

### Interview Signals

The interviewer checks whether you can define a recursive return value clearly. Most tree problems become easier when you can answer: "What should this function return for one node?"

## Phase 5: Graphs

### Topics

- Graph representation: adjacency list, matrix, edge list.
- DFS and BFS.
- Connected components.
- Cycle detection.
- Topological sort.
- Shortest path.
- Union find.

### Practice Problems

- Number of Islands
- Clone Graph
- Max Area of Island
- Pacific Atlantic Water Flow
- Course Schedule
- Course Schedule II
- Rotting Oranges
- Walls and Gates
- Network Delay Time
- Cheapest Flights Within K Stops
- Redundant Connection
- Accounts Merge

### Decision Table

| Problem Clue | Pattern |
|---|---|
| Grid traversal | BFS/DFS |
| Need minimum steps in unweighted graph | BFS |
| Dependencies/prerequisites | Topological sort |
| Dynamic connectivity | Union find |
| Weighted shortest path, non-negative | Dijkstra |
| All paths or combinations | Backtracking |

## Phase 6: Heaps, Intervals, Tries

### Topics

- Min heap and max heap.
- Top K.
- Merge K sorted lists.
- Meeting rooms.
- Interval merging.
- Trie for prefix search.

### Practice Problems

- Kth Largest Element
- K Closest Points to Origin
- Task Scheduler
- Find Median from Data Stream
- Merge Intervals
- Insert Interval
- Non-overlapping Intervals
- Meeting Rooms II
- Implement Trie
- Word Search II

## Phase 7: Backtracking And Dynamic Programming

### Backtracking Topics

- Subsets.
- Permutations.
- Combination sum.
- Board search.
- Constraint pruning.

### DP Topics

- 1D DP.
- 2D DP.
- Knapsack style.
- Longest common subsequence.
- Decision DP.
- Interval DP basics.

### Practice Problems

- Subsets
- Permutations
- Combination Sum
- Word Search
- Palindrome Partitioning
- Climbing Stairs
- House Robber
- Coin Change
- Longest Increasing Subsequence
- Longest Common Subsequence
- Word Break
- Partition Equal Subset Sum
- Unique Paths
- Edit Distance

### DP Formula Template

```text
state:
    What variables describe the subproblem?

choice:
    What options can I take from this state?

transition:
    How does each choice move to a smaller subproblem?

base case:
    What is the answer for the smallest input?

answer:
    Which state contains the final answer?
```

## DSA Milestones

| Level | Target |
|---|---|
| Beginner | 75 easy + 50 medium |
| Intermediate | 100 easy + 200 medium + 25 hard |
| Apply-ready baseline | 75 easy + 225 medium + 25 hard, with recent timed practice |
| Strong interview-ready | 100 easy + 300 medium + 75 hard |

Use the apply-ready baseline as the minimum target for the 12-month plan. Treat the strong interview-ready target as the stretch goal for more selective or DSA-heavy interviews.

## Weekly DSA Routine

| Day | Work |
|---|---|
| Monday | Learn/revise one pattern, solve 2 easy |
| Tuesday | 2 medium |
| Wednesday | 2 medium + review mistakes |
| Thursday | 1 easy + 1 medium timed |
| Friday | 2 medium |
| Saturday | 1 mock interview problem |
| Sunday | Review error log and redo 2 old misses |
