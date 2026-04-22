# Complete LeetCode Patterns Guide

## Table of Contents
1. [Two Pointers](#two-pointers)
2. [Sliding Window](#sliding-window)
3. [Binary Search](#binary-search)
4. [Depth-First Search (DFS)](#dfs)
5. [Breadth-First Search (BFS)](#bfs)
6. [Dynamic Programming](#dynamic-programming)
7. [Greedy](#greedy)
8. [Graph](#graph)
9. [Trie](#trie)
10. [Union-Find (Disjoint Set)](#union-find)
11. [Backtracking](#backtracking)
12. [Bit Manipulation](#bit-manipulation)
13. [Math & Number Theory](#math--number-theory)
14. [Design](#design)
15. [Intervals](#intervals)
16. [Stack](#stack)
17. [Heap (Priority Queue)](#heap)
18. [HashMap & HashSet](#hashmap--hashset)
19. [Linked List](#linked-list)
20. [Matrix](#matrix)

---

## Two Pointers

**When to use:** Arrays or linked lists where you need to compare elements from different positions.

**Key idea:** Use two pointers moving at different speeds or from opposite ends to avoid nested loops.

### Common Scenarios:
- Sorted array problems
- Partition problems
- Container problems
- Palindrome checking

### Templates:

```python
# Pattern 1: Same direction, different speeds
left, right = 0, 0
while right < n:
    if condition:
        left += 1
    right += 1

# Pattern 2: Opposite directions
left, right = 0, n - 1
while left < right:
    if condition:
        left += 1
    else:
        right -= 1
```

### Example Problems:
- Two Sum II (sorted array)
- 3Sum, 4Sum
- Container With Most Water
- Trapping Rain Water
- Remove Duplicates from Sorted Array
- Merge Sorted Array

---

## Sliding Window

**When to use:** Finding subarrays/substrings with specific properties (max/min length, sum, character count).

**Key idea:** Maintain a window that expands and contracts, tracking relevant data as you go.

### Common Scenarios:
- Maximum/minimum subarray
- String matching problems
- Character count problems
- K-element problems

### Template:

```python
def slidingWindow(s):
    window = {}
    left = 0
    result = 0
    
    for right in range(len(s)):
        # Add right element to window
        window[s[right]] = window.get(s[right], 0) + 1
        
        # Shrink window if invalid
        while left < right and not isValid(window):
            window[s[left]] -= 1
            if window[s[left]] == 0:
                del window[s[left]]
            left += 1
        
        # Update result
        result = max(result, right - left + 1)
    
    return result
```

### Example Problems:
- Longest Substring Without Repeating Characters
- Minimum Window Substring
- Longest Substring with At Most K Distinct Characters
- Max Consecutive Ones III
- Fruit Into Baskets

---

## Binary Search

**When to use:** Sorted arrays, finding target or boundary positions, or when you can eliminate half of search space.

**Key idea:** Divide search space in half each iteration (O(log n)).

### Common Scenarios:
- Finding exact match
- Finding first/last occurrence
- Finding peak
- Rotated sorted array
- Search space reduction

### Template:

```python
# Standard binary search
def binarySearch(nums, target):
    left, right = 0, len(nums) - 1
    
    while left <= right:
        mid = left + (right - left) // 2
        if nums[mid] == target:
            return mid
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return -1

# Finding left boundary
def findFirst(nums, target):
    left, right = 0, len(nums) - 1
    result = -1
    
    while left <= right:
        mid = left + (right - left) // 2
        if nums[mid] == target:
            result = mid
            right = mid - 1  # Keep searching left
        elif nums[mid] < target:
            left = mid + 1
        else:
            right = mid - 1
    
    return result
```

### Example Problems:
- Binary Search
- First Bad Version
- Search in Rotated Sorted Array
- Find Peak Element
- Search Insert Position
- Median of Two Sorted Arrays

---

## Depth-First Search (DFS)

**When to use:** Trees, graphs, permutations, combinations, or when you need to explore all paths.

**Key idea:** Recursively explore as far as possible, then backtrack.

### Common Scenarios:
- Tree traversal
- Graph connectivity
- Permutations and combinations
- Path finding
- Connected components

### Template:

```python
# Recursive DFS
def dfs(node, visited=set()):
    if node in visited:
        return
    visited.add(node)
    
    for neighbor in node.neighbors:
        dfs(neighbor, visited)

# Iterative DFS with stack
def dfs_iterative(start):
    stack = [start]
    visited = set()
    
    while stack:
        node = stack.pop()
        if node in visited:
            continue
        visited.add(node)
        
        for neighbor in node.neighbors:
            if neighbor not in visited:
                stack.append(neighbor)

# DFS for trees (preorder)
def dfs(root):
    if not root:
        return
    
    # Process current node
    process(root.val)
    
    # Recurse on children
    dfs(root.left)
    dfs(root.right)
```

### Example Problems:
- Inorder/Preorder/Postorder Traversal
- Path Sum
- Number of Islands
- Clone Graph
- Course Schedule (cycle detection)

---

## Breadth-First Search (BFS)

**When to use:** Level-order traversal, shortest path in unweighted graphs, or when you need to explore level-by-level.

**Key idea:** Use a queue to explore nodes level by level.

### Common Scenarios:
- Level-order tree traversal
- Shortest path in unweighted graphs
- Connected components
- Word ladder problems
- Bipartite checking

### Template:

```python
from collections import deque

def bfs(root):
    if not root:
        return
    
    queue = deque([root])
    visited = {root}
    
    while queue:
        node = queue.popleft()
        process(node.val)
        
        for neighbor in node.neighbors:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

# Multi-source BFS
def bfs_multi_source(sources):
    queue = deque(sources)
    visited = set(sources)
    distance = {s: 0 for s in sources}
    
    while queue:
        node = queue.popleft()
        
        for neighbor in node.neighbors:
            if neighbor not in visited:
                visited.add(neighbor)
                distance[neighbor] = distance[node] + 1
                queue.append(neighbor)
    
    return distance
```

### Example Problems:
- Level Order Traversal
- Shortest Path in Binary Matrix
- Word Ladder
- Rotting Oranges
- Walls and Gates

---

## Dynamic Programming

**When to use:** Optimization problems with overlapping subproblems and optimal substructure.

**Key idea:** Build solutions to larger problems from solutions to smaller problems.

### Common Scenarios:
- Optimization (max/min)
- Counting problems
- Fibonacci-like sequences
- Partition problems
- State transition

### Templates:

```python
# 1D DP
def dp_1d(n):
    dp = [0] * (n + 1)
    dp[0] = base_case
    
    for i in range(1, n + 1):
        dp[i] = f(dp[i-1], dp[i-2], ...)
    
    return dp[n]

# 2D DP
def dp_2d(m, n):
    dp = [[0] * (n + 1) for _ in range(m + 1)]
    
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            dp[i][j] = f(dp[i-1][j], dp[i][j-1], ...)
    
    return dp[m][n]

# Space-optimized DP (convert 2D to 1D)
def dp_optimized(m, n):
    dp = [0] * (n + 1)
    
    for i in range(1, m + 1):
        for j in range(1, n + 1):
            dp[j] = f(dp[j], dp[j-1])
    
    return dp[n]

# Memoization (top-down DP)
def solve(n, memo={}):
    if n in memo:
        return memo[n]
    
    if n == base_case:
        return base_value
    
    result = solve(n-1, memo) + solve(n-2, memo)
    memo[n] = result
    return result
```

### Common DP Types:

**Fibonacci-like:** 
- Climbing Stairs
- Min Cost Climbing Stairs

**Knapsack:**
- 0/1 Knapsack
- Unbounded Knapsack
- Coin Change

**String:**
- Edit Distance
- Longest Common Subsequence
- Longest Palindromic Subsequence

**Grid:**
- Unique Paths
- Minimum Path Sum
- Dungeon Game

**State Machine:**
- Best Time to Buy and Sell Stock (I-IV)
- House Robber I & II

---

## Greedy

**When to use:** When a locally optimal choice leads to a globally optimal solution.

**Key idea:** Make the best choice at each step without reconsidering previous choices.

### Common Scenarios:
- Activity selection
- Interval scheduling
- Huffman coding
- Dijkstra's algorithm
- Minimum spanning tree

### Example Problems:
- Jump Game
- Greedy Approach to Jump Game II
- Gas Station
- Candy
- Interval Scheduling Problems

---

## Graph

**When to use:** Problems involving networks, connectivity, paths, or relationships.

**Key idea:** Represent connections and traverse/analyze them.

### Representations:

```python
# Adjacency List
graph = {
    1: [2, 3],
    2: [1, 3],
    3: [1, 2]
}

# Edge List
edges = [(1,2), (2,3), (1,3)]

# Adjacency Matrix
matrix = [
    [0, 1, 1],
    [1, 0, 1],
    [1, 1, 0]
]
```

### Common Problems:
- Graph traversal (DFS/BFS)
- Cycle detection
- Topological sort
- Shortest path (Dijkstra, Bellman-Ford)
- Strongly connected components
- Bipartite checking
- Critical connections

### Example Problems:
- Clone Graph
- Course Schedule
- Alien Dictionary
- Network Delay Time
- Critical Connections in a Network

---

## Trie (Prefix Tree)

**When to use:** Prefix matching, autocomplete, word search, or storing strings efficiently.

**Key idea:** Tree-based structure where each node represents a character.

### Template:

```python
class TrieNode:
    def __init__(self):
        self.children = {}
        self.is_end = False

class Trie:
    def __init__(self):
        self.root = TrieNode()
    
    def insert(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                node.children[char] = TrieNode()
            node = node.children[char]
        node.is_end = True
    
    def search(self, word):
        node = self.root
        for char in word:
            if char not in node.children:
                return False
            node = node.children[char]
        return node.is_end
    
    def startsWith(self, prefix):
        node = self.root
        for char in prefix:
            if char not in node.children:
                return False
            node = node.children[char]
        return True
```

### Example Problems:
- Implement Trie
- Word Search II
- Autocomplete System
- Replace Words

---

## Union-Find (Disjoint Set Union)

**When to use:** Finding connected components, cycle detection, or checking if elements belong to same set.

**Key idea:** Efficiently union and find sets with path compression and union by rank.

### Template:

```python
class UnionFind:
    def __init__(self, n):
        self.parent = list(range(n))
        self.rank = [0] * n
    
    def find(self, x):
        if self.parent[x] != x:
            self.parent[x] = self.find(self.parent[x])  # Path compression
        return self.parent[x]
    
    def union(self, x, y):
        px, py = self.find(x), self.find(y)
        if px == py:
            return False
        
        # Union by rank
        if self.rank[px] < self.rank[py]:
            px, py = py, px
        
        self.parent[py] = px
        if self.rank[px] == self.rank[py]:
            self.rank[px] += 1
        
        return True
    
    def connected(self, x, y):
        return self.find(x) == self.find(y)
```

### Example Problems:
- Number of Islands
- Number of Connected Components in an Undirected Graph
- Redundant Connection
- Accounts Merge

---

## Backtracking

**When to use:** Finding all solutions, permutations, combinations, or constraint satisfaction.

**Key idea:** Build solution incrementally, abandon when no valid solution possible.

### Template:

```python
def backtrack(current_solution, options):
    if is_complete(current_solution):
        result.append(current_solution[:])
        return
    
    for option in options:
        if is_valid(current_solution, option):
            current_solution.append(option)
            backtrack(current_solution, remaining_options)
            current_solution.pop()

# Permutations
def permute(nums):
    result = []
    def backtrack(path, remaining):
        if not remaining:
            result.append(path)
            return
        for i in range(len(remaining)):
            backtrack(path + [remaining[i]], remaining[:i] + remaining[i+1:])
    backtrack([], nums)
    return result

# Combinations
def combine(n, k):
    result = []
    def backtrack(path, start):
        if len(path) == k:
            result.append(path[:])
            return
        for i in range(start, n + 1):
            path.append(i)
            backtrack(path, i + 1)
            path.pop()
    backtrack([], 1)
    return result
```

### Example Problems:
- Permutations
- Combinations
- N-Queens
- Word Search
- Sudoku Solver
- Generate Parentheses

---

## Bit Manipulation

**When to use:** Optimizing space/time, counting bits, or XOR problems.

**Key idea:** Use bitwise operations for efficiency.

### Common Operations:

```python
# Basic operations
1 << n           # 2^n
x & (1 << i)     # Check if i-th bit is set
x | (1 << i)     # Set i-th bit
x & ~(1 << i)    # Clear i-th bit
x ^ (1 << i)     # Toggle i-th bit

# Useful tricks
x & -x           # Isolate lowest set bit
x & (x - 1)      # Clear lowest set bit
x ^ (x - 1)      # Get lowest set bit + lower zeros
bin(x).count('1')# Count set bits

# Check if power of 2
def is_power_of_2(x):
    return x > 0 and x & (x - 1) == 0
```

### Example Problems:
- Single Number (I, II, III)
- Number of 1 Bits
- Bitwise AND of Number Range
- Maximum Product of Word Lengths

---

## Math & Number Theory

**When to use:** Prime numbers, GCD/LCM, combinatorics, or mathematical properties.

**Key idea:** Use mathematical insights to optimize solutions.

### Common Algorithms:

```python
# GCD
def gcd(a, b):
    while b:
        a, b = b, a % b
    return a

# LCM
def lcm(a, b):
    return a * b // gcd(a, b)

# Prime checking
def is_prime(n):
    if n < 2:
        return False
    if n == 2:
        return True
    if n % 2 == 0:
        return False
    for i in range(3, int(n**0.5) + 1, 2):
        if n % i == 0:
            return False
    return True

# Sieve of Eratosthenes
def sieve(n):
    is_prime = [True] * (n + 1)
    is_prime[0] = is_prime[1] = False
    
    for i in range(2, int(n**0.5) + 1):
        if is_prime[i]:
            for j in range(i*i, n + 1, i):
                is_prime[j] = False
    
    return [i for i in range(n + 1) if is_prime[i]]
```

### Example Problems:
- Majority Element
- Happy Number
- Ugly Number
- Prime Numbers

---

## Design

**When to use:** Building data structures, caching systems, or implementing complex systems.

**Key idea:** Design efficient, maintainable systems.

### Common Patterns:

```python
# LRU Cache
from collections import OrderedDict

class LRUCache:
    def __init__(self, capacity):
        self.cache = OrderedDict()
        self.capacity = capacity
    
    def get(self, key):
        if key not in self.cache:
            return -1
        self.cache.move_to_end(key)
        return self.cache[key]
    
    def put(self, key, value):
        if key in self.cache:
            self.cache.move_to_end(key)
        self.cache[key] = value
        if len(self.cache) > self.capacity:
            self.cache.popitem(last=False)

# Min Heap with custom comparator
import heapq

class MedianFinder:
    def __init__(self):
        self.small = []  # Max heap (negate values)
        self.large = []  # Min heap
    
    def addNum(self, num):
        heapq.heappush(self.small, -num)
        
        if self.small and self.large and (-self.small[0] > self.large[0]):
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)
        
        if len(self.small) > len(self.large) + 1:
            val = -heapq.heappop(self.small)
            heapq.heappush(self.large, val)
        
        if len(self.large) > len(self.small):
            val = heapq.heappop(self.large)
            heapq.heappush(self.small, -val)
```

### Example Problems:
- LRU Cache
- LFU Cache
- Design HashSet/HashMap
- Design SearchAutocompleteSystem
- Design Tic-Tac-Toe

---

## Intervals

**When to use:** Problems involving ranges, scheduling, or overlapping events.

**Key idea:** Sort and merge or track active intervals.

### Template:

```python
# Merge intervals
def merge(intervals):
    if not intervals:
        return []
    
    intervals.sort()
    merged = [intervals[0]]
    
    for current in intervals[1:]:
        last = merged[-1]
        if current[0] <= last[1]:
            merged[-1] = (last[0], max(last[1], current[1]))
        else:
            merged.append(current)
    
    return merged

# Insert interval
def insert(intervals, new_interval):
    result = []
    for interval in intervals:
        if interval[1] < new_interval[0]:
            result.append(interval)
        elif interval[0] > new_interval[1]:
            result.append(new_interval)
            new_interval = interval
        else:
            new_interval = (min(interval[0], new_interval[0]), 
                          max(interval[1], new_interval[1]))
    result.append(new_interval)
    return result
```

### Example Problems:
- Merge Intervals
- Insert Interval
- Non-overlapping Intervals
- Meeting Rooms

---

## Stack

**When to use:** LIFO problems, expression evaluation, or nested structure matching.

**Key idea:** Use stack to track state and backtrack.

### Common Uses:

```python
# Monotonic stack
def nextGreaterElement(nums):
    stack = []
    result = [-1] * len(nums)
    
    for i in range(len(nums) - 1, -1, -1):
        while stack and stack[-1] <= nums[i]:
            stack.pop()
        if stack:
            result[i] = stack[-1]
        stack.append(nums[i])
    
    return result

# Expression evaluation
def calculate(s):
    stack = []
    num = 0
    sign = '+'
    
    for i, char in enumerate(s + '+'):
        if char.isdigit():
            num = num * 10 + int(char)
        
        if char in '+-*/' or i == len(s):
            if sign == '+':
                stack.append(num)
            elif sign == '-':
                stack.append(-num)
            elif sign == '*':
                stack.append(stack.pop() * num)
            elif sign == '/':
                stack.append(int(stack.pop() / num))
            
            num = 0
            sign = char
    
    return sum(stack)
```

### Example Problems:
- Valid Parentheses
- Daily Temperatures
- Largest Rectangle in Histogram
- Trapping Rain Water

---

## Heap (Priority Queue)

**When to use:** Finding k largest/smallest, scheduling, or maintaining order.

**Key idea:** Use min/max heap for efficient retrieval.

### Template:

```python
import heapq

# Min heap (default)
heap = [3, 1, 4, 1, 5]
heapq.heapify(heap)
heapq.heappush(heap, 2)
smallest = heapq.heappop(heap)

# Max heap (use negation)
max_heap = [-x for x in [3, 1, 4, 1, 5]]
heapq.heapify(max_heap)
largest = -heapq.heappop(max_heap)

# K largest elements
def findKLargest(nums, k):
    return heapq.nlargest(k, nums)

# Custom comparison
import heapq
class Item:
    def __init__(self, value, priority):
        self.value = value
        self.priority = priority
    
    def __lt__(self, other):
        return self.priority > other.priority  # Reverse for max heap
```

### Example Problems:
- Kth Largest Element in an Array
- Merge K Sorted Lists
- Top K Frequent Elements
- Smallest Number in Infinite Set

---

## HashMap & HashSet

**When to use:** Constant-time lookup, counting, or deduplication.

**Key idea:** Trade space for time.

### Common Patterns:

```python
# Counting
def count_elements(arr):
    count = {}
    for num in arr:
        count[num] = count.get(num, 0) + 1
    return count

# Set for deduplication
def remove_duplicates(arr):
    return list(set(arr))

# Two-pass for pairing
def twoSum(nums, target):
    seen = {}
    for num in nums:
        complement = target - num
        if complement in seen:
            return [seen[complement], nums.index(num)]
        seen[num] = nums.index(num)
    return []
```

### Example Problems:
- Two Sum
- Group Anagrams
- Happy Number
- Isomorphic Strings
- Word Pattern

---

## Linked List

**When to use:** Sequential data with insertion/deletion or cycle detection.

**Key idea:** Traverse carefully, manage pointers correctly.

### Common Techniques:

```python
# Fast/slow pointer (cycle detection)
def hasCycle(head):
    slow = fast = head
    while fast and fast.next:
        slow = slow.next
        fast = fast.next.next
        if slow == fast:
            return True
    return False

# Reverse linked list
def reverseList(head):
    prev = None
    while head:
        next_temp = head.next
        head.next = prev
        prev = head
        head = next_temp
    return prev

# Merge two sorted lists
def mergeTwoLists(l1, l2):
    dummy = ListNode(0)
    current = dummy
    
    while l1 and l2:
        if l1.val < l2.val:
            current.next = l1
            l1 = l1.next
        else:
            current.next = l2
            l2 = l2.next
        current = current.next
    
    current.next = l1 if l1 else l2
    return dummy.next
```

### Example Problems:
- Reverse Linked List
- Detect Cycle in Linked List
- Merge K Sorted Lists
- LRU Cache
- Reorder List

---

## Matrix

**When to use:** 2D grid problems, image processing, or game boards.

**Key idea:** Use DFS/BFS on 2D grid with direction vectors.

### Template:

```python
# DFS on matrix
def dfs_matrix(grid, i, j, visited):
    if i < 0 or i >= len(grid) or j < 0 or j >= len(grid[0]):
        return
    if (i, j) in visited:
        return
    
    visited.add((i, j))
    
    # Process current cell
    process(grid[i][j])
    
    # Explore neighbors
    directions = [(0, 1), (1, 0), (0, -1), (-1, 0)]
    for di, dj in directions:
        dfs_matrix(grid, i + di, j + dj, visited)

# Rotate matrix in-place
def rotate(matrix):
    n = len(matrix)
    
    # Transpose
    for i in range(n):
        for j in range(i + 1, n):
            matrix[i][j], matrix[j][i] = matrix[j][i], matrix[i][j]
    
    # Reverse each row
    for i in range(n):
        matrix[i].reverse()
```

### Example Problems:
- Number of Islands
- Surrounded Regions
- Spiral Matrix
- Rotate Image
- Set Matrix Zeroes

---

## Pattern Selection Decision Tree

```
Is it a string/array problem with contiguous elements?
  → Sliding Window

Is the data sorted?
  → Binary Search
  → Two Pointers

Is it a tree or graph?
  → Need level-order? → BFS
  → Need all paths? → DFS/Backtracking
  → Need connected components? → Union-Find
  → Need shortest path (unweighted)? → BFS
  → Need shortest path (weighted)? → Dijkstra

Need to find all combinations/permutations?
  → Backtracking

Is it an optimization problem?
  → Can you break it into subproblems? → Dynamic Programming
  → Greedy approach works? → Greedy

Need efficient lookup/counting?
  → HashMap/HashSet

Need prefix matching?
  → Trie

Is it a design problem?
  → Design pattern (LRU, LFU, etc.)

Is it a bitwise problem?
  → Bit Manipulation

Is it about numbers/prime/math?
  → Math & Number Theory
```

---

## Performance Cheat Sheet

| Pattern | Time Complexity | Space | Use Case |
|---------|-----------------|-------|----------|
| Two Pointers | O(n) | O(1) | Sorted arrays, palindromes |
| Sliding Window | O(n) | O(1) or O(k) | Substrings, subarrays |
| Binary Search | O(log n) | O(1) | Sorted data, boundaries |
| DFS | O(V+E) | O(h) | Graphs, trees, backtracking |
| BFS | O(V+E) | O(V) | Shortest path (unweighted) |
| DP | Varies | O(n) or O(n²) | Optimization problems |
| Greedy | O(n log n) | O(1) | Activity selection |
| Trie | O(m) | O(m) | Prefix matching |
| Union-Find | O(α(n)) | O(n) | Connected components |
| Hash Map | O(1) avg | O(n) | Lookups, counting |
| Heap | O(log n) | O(n) | K-largest, scheduling |

---

## Tips for Solving LeetCode Problems

1. **Understand the problem** - Read carefully, identify constraints
2. **Identify the pattern** - Use the decision tree above
3. **Code the solution** - Implement clean, readable code
4. **Test edge cases** - Empty inputs, single elements, duplicates
5. **Optimize if needed** - Time/space complexity analysis
6. **Practice regularly** - Consistency beats intensity

---

**Last Updated:** 2026
