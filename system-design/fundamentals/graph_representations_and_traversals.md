# Graph Representations and Traversals

A comprehensive reference for FAANG interview preparation.

---

## 1. What Is a Graph?

A **graph** is a data structure consisting of **nodes (vertices)** connected by **edges**. Unlike trees, graphs can have cycles, disconnected components, and edges that point in one or both directions.

**Real-world analogy:** Think of a social network like LinkedIn. Each person is a node. A connection between two people is an edge. Some relationships are mutual (undirected -- "friends on Facebook"), while others are one-way (directed -- "follows on Twitter"). The entire network of people and their connections forms a graph.

### Core Terminology

| Term | Definition | Example |
|------|-----------|---------|
| **Vertex (Node)** | An entity in the graph | A person in a social network |
| **Edge** | A connection between two vertices | A friendship between two people |
| **Directed** | Edges have a direction (A -> B) | Twitter follow (A follows B) |
| **Undirected** | Edges go both ways (A -- B) | Facebook friendship |
| **Weighted** | Edges carry a cost/distance | Road map (distance between cities) |
| **Degree** | Number of edges connected to a vertex | Number of friends a person has |
| **In-degree / Out-degree** | (Directed) Edges coming in / going out | Followers vs. following on Twitter |
| **Cycle** | A path that starts and ends at the same vertex | A -> B -> C -> A |
| **Connected** | Every vertex is reachable from every other | A single friend group |
| **DAG** | Directed Acyclic Graph -- directed, no cycles | Course prerequisites |

---

## 2. Graph Representations

Consider this small graph for all examples below:

```
    0 --- 1
    |   / |
    |  /  |
    2 --- 3
```

Vertices: {0, 1, 2, 3}, Edges: {(0,1), (0,2), (1,2), (1,3), (2,3)}

---

### 2.1 Adjacency Matrix

A 2D array where `matrix[i][j] = 1` if there is an edge from vertex `i` to vertex `j`, and `0` otherwise.

```
    0  1  2  3
0 [ 0, 1, 1, 0 ]
1 [ 1, 0, 1, 1 ]
2 [ 1, 1, 0, 1 ]
3 [ 0, 1, 1, 0 ]
```

**Python implementation:**

```python
# For V vertices
V = 4
matrix = [[0] * V for _ in range(V)]

# Add undirected edge (u, v)
def add_edge(u, v):
    matrix[u][v] = 1
    matrix[v][u] = 1
```

**Complexity:**

| Operation | Time | Notes |
|-----------|------|-------|
| Check if edge (u,v) exists | O(1) | Direct lookup |
| Get all neighbors of u | O(V) | Scan entire row |
| Add edge | O(1) | Direct assignment |
| Remove edge | O(1) | Direct assignment |
| Space | O(V^2) | Always, regardless of edges |

**When to use:**
- Dense graphs where E is close to V^2 (e.g., a complete graph of 1,000 nodes has ~500,000 edges, and the matrix uses 1,000,000 cells -- not much waste)
- When you need O(1) edge existence checks frequently
- Small graphs where V^2 memory is acceptable

**When to avoid:**
- Sparse graphs. A social network with 1 billion users but an average of 200 friends per user would need 10^18 cells (1 exabyte) -- completely impractical. An adjacency list uses space proportional to the actual edges: ~200 billion entries.

---

### 2.2 Adjacency List

Each vertex stores a list of its neighbors. The most common representation in interviews.

```
0: [1, 2]
1: [0, 2, 3]
2: [0, 1, 3]
3: [1, 2]
```

**Python implementation:**

```python
from collections import defaultdict

graph = defaultdict(list)

def add_edge(u, v):
    graph[u].append(v)
    graph[v].append(u)  # omit for directed graph

# Or using a dictionary of sets (for O(1) edge lookup):
graph = defaultdict(set)
```

**Complexity:**

| Operation | Time | Notes |
|-----------|------|-------|
| Check if edge (u,v) exists | O(degree(u)) | Scan neighbor list; O(1) with set |
| Get all neighbors of u | O(degree(u)) | Direct access to the list |
| Add edge | O(1) | Append to list |
| Remove edge | O(degree(u)) | Find and remove; O(1) with set |
| Space | O(V + E) | Proportional to actual graph size |

**When to use:**
- Sparse graphs (most real-world graphs: social networks, web graphs, road networks)
- Most interview problems -- this is the default choice
- When you need to iterate over neighbors efficiently

**This is your default representation for interviews.** If the interviewer does not specify, use an adjacency list.

---

### 2.3 Edge List

A flat list of all edges, where each edge is a tuple `(u, v)` or `(u, v, weight)`.

```
edges = [(0,1), (0,2), (1,2), (1,3), (2,3)]
```

**Complexity:**

| Operation | Time | Notes |
|-----------|------|-------|
| Check if edge (u,v) exists | O(E) | Scan entire list |
| Get all neighbors of u | O(E) | Scan entire list |
| Add edge | O(1) | Append |
| Space | O(E) | Just the edges |

**When to use:**
- When the input is already given as edges (many LeetCode problems)
- Algorithms that process edges directly: Kruskal's MST, Bellman-Ford
- When you need to sort edges by weight

**Tip:** In interviews, you often receive an edge list as input and convert it to an adjacency list before traversal:

```python
def build_graph(n, edges):
    graph = defaultdict(list)
    for u, v in edges:
        graph[u].append(v)
        graph[v].append(u)
    return graph
```

---

### 2.4 Implicit Graphs

The graph is not stored explicitly -- it is defined by rules. You discover nodes and edges as you explore.

**Examples:**
- **2D grid:** Each cell is a node. Neighbors are adjacent cells (up, down, left, right). The "Number of Islands" problem uses this.
- **State-space:** Each state is a node. Neighbors are states reachable by one valid move. Word Ladder (change one letter at a time) works this way.
- **Mathematical:** Node `n` connects to `n*2` and `n+1`. "Minimum operations to reach target" problems.

```python
# 2D grid: neighbors of cell (r, c)
def get_neighbors(r, c, rows, cols):
    for dr, dc in [(0,1), (0,-1), (1,0), (-1,0)]:
        nr, nc = r + dr, c + dc
        if 0 <= nr < rows and 0 <= nc < cols:
            yield nr, nc
```

**When to use:**
- Grid problems (islands, shortest path in maze, rotting oranges)
- Puzzle/game state problems (sliding puzzle, word ladder)
- When the graph is too large to materialize (chess knight moves on infinite board)

---

### Representation Comparison Summary

| | Adjacency Matrix | Adjacency List | Edge List |
|---|---|---|---|
| Space | O(V^2) | O(V + E) | O(E) |
| Edge lookup | O(1) | O(degree) | O(E) |
| Iterate neighbors | O(V) | O(degree) | O(E) |
| Best for | Dense graphs | Sparse graphs (default) | Edge-centric algos |
| Interview frequency | Rare | Very common | Common as input format |

---

## 3. Graph Traversals

The two fundamental ways to explore a graph: **BFS** (Breadth-First Search) and **DFS** (Depth-First Search).

---

### 3.1 BFS -- Breadth-First Search

**How it works:** Explore all neighbors at the current depth before moving to the next depth level. Uses a **queue** (FIFO).

**Real-world analogy:** Imagine you are at a party and want to find someone. BFS is like asking all the people in the room you are standing in first, then moving to the next room, then the next. You explore outward in concentric circles. This is exactly how GPS navigation finds the shortest route on a road map with equal-distance segments.

**Implementation:**

```python
from collections import deque

def bfs(graph, start):
    visited = set([start])
    queue = deque([start])
    order = []

    while queue:
        node = queue.popleft()
        order.append(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                visited.add(neighbor)
                queue.append(neighbor)

    return order
```

**BFS with level tracking (critical for many problems):**

```python
def bfs_levels(graph, start):
    visited = set([start])
    queue = deque([start])
    level = 0

    while queue:
        level_size = len(queue)  # number of nodes at current level
        for _ in range(level_size):
            node = queue.popleft()
            print(f"Level {level}: {node}")

            for neighbor in graph[node]:
                if neighbor not in visited:
                    visited.add(neighbor)
                    queue.append(neighbor)
        level += 1
```

**Properties:**
- Time: O(V + E) -- visits every vertex and edge once
- Space: O(V) -- the queue can hold up to V nodes
- Finds the **shortest path** in unweighted graphs (guaranteed)
- Explores level by level

**When to use BFS:**
- Shortest path in an **unweighted** graph
- Level-order traversal (binary tree level order, minimum depth)
- "Minimum number of steps/moves/operations" problems
- Multi-source BFS (rotting oranges, walls and gates)
- When the answer is close to the starting point

---

### 3.2 DFS -- Depth-First Search

**How it works:** Explore as far as possible along one branch before backtracking. Uses a **stack** (explicit or the call stack via recursion).

**Real-world analogy:** Imagine exploring a maze. DFS means you pick a direction and keep going until you hit a dead end, then backtrack to the last fork and try another direction. You go deep before going wide.

**Recursive implementation (most common in interviews):**

```python
def dfs(graph, start, visited=None):
    if visited is None:
        visited = set()

    visited.add(start)
    print(start)  # process the node

    for neighbor in graph[start]:
        if neighbor not in visited:
            dfs(graph, neighbor, visited)
```

**Iterative implementation (avoids stack overflow for very deep graphs):**

```python
def dfs_iterative(graph, start):
    visited = set()
    stack = [start]
    order = []

    while stack:
        node = stack.pop()
        if node in visited:
            continue
        visited.add(node)
        order.append(node)

        for neighbor in graph[node]:
            if neighbor not in visited:
                stack.append(neighbor)

    return order
```

**DFS with entry/exit times (useful for advanced problems):**

```python
time = 0

def dfs_timed(graph, node, visited, entry, exit_time):
    global time
    visited.add(node)
    time += 1
    entry[node] = time

    for neighbor in graph[node]:
        if neighbor not in visited:
            dfs_timed(graph, neighbor, visited, entry, exit_time)

    time += 1
    exit_time[node] = time
```

**Properties:**
- Time: O(V + E) -- same as BFS
- Space: O(V) -- recursion depth can reach V in worst case (long chain)
- Does NOT guarantee shortest path
- Naturally suited for problems involving exhaustive exploration

**When to use DFS:**
- Cycle detection
- Topological sorting (course schedule problems)
- Connected components / counting islands
- Path existence (is there ANY path from A to B?)
- Backtracking (permutations, combinations, Sudoku solver)
- Tree traversals (preorder, inorder, postorder are all DFS)

---

### 3.3 BFS vs DFS Comparison

| Criteria | BFS | DFS |
|----------|-----|-----|
| Data structure | Queue (FIFO) | Stack / Recursion (LIFO) |
| Exploration pattern | Level by level (wide) | Branch by branch (deep) |
| Shortest path (unweighted) | Yes | No |
| Space in balanced tree (branching factor b, depth d) | O(b^d) -- stores entire frontier | O(d) -- stores single path |
| Space in worst case | O(V) | O(V) |
| Cycle detection | Possible | Natural fit |
| Topological sort | Kahn's algorithm (BFS) | DFS-based (more common) |
| Better when answer is... | Close to start / shallow | Deep in the graph |

**Rule of thumb for interviews:**
- "Shortest" or "minimum steps" in unweighted graph -> **BFS**
- "Find all" / "connected components" / "detect cycle" -> **DFS**
- Grid problems -> either works, but BFS for shortest path, DFS for counting/exploring

---

## 4. Walkthrough Example

Consider this graph:

```
        0
       / \
      1   2
     / \   \
    3   4   5
```

Adjacency list:
```
0: [1, 2]
1: [0, 3, 4]
2: [0, 5]
3: [1]
4: [1]
5: [2]
```

### BFS starting from 0

```
Queue: [0]         Visit: 0    -> Enqueue neighbors 1, 2
Queue: [1, 2]      Visit: 1    -> Enqueue neighbors 3, 4
Queue: [2, 3, 4]   Visit: 2    -> Enqueue neighbor 5
Queue: [3, 4, 5]   Visit: 3    -> No new neighbors
Queue: [4, 5]      Visit: 4    -> No new neighbors
Queue: [5]         Visit: 5    -> No new neighbors
Queue: []          Done.

BFS order: 0, 1, 2, 3, 4, 5
Level 0: [0]
Level 1: [1, 2]
Level 2: [3, 4, 5]
```

Notice: BFS visits all nodes at distance 1 before distance 2. If you want the shortest path from 0 to 5, BFS tells you it is 2 edges (0 -> 2 -> 5).

### DFS starting from 0 (recursive, neighbors processed left to right)

```
Call dfs(0)  -> Visit 0, recurse into neighbor 1
  Call dfs(1)  -> Visit 1, recurse into neighbor 3
    Call dfs(3)  -> Visit 3, no unvisited neighbors, return
  Back to dfs(1), recurse into neighbor 4
    Call dfs(4)  -> Visit 4, no unvisited neighbors, return
  Back to dfs(1), return
Back to dfs(0), recurse into neighbor 2
  Call dfs(2)  -> Visit 2, recurse into neighbor 5
    Call dfs(5)  -> Visit 5, no unvisited neighbors, return
  Back to dfs(2), return
Back to dfs(0), return

DFS order: 0, 1, 3, 4, 2, 5
```

Notice: DFS goes as deep as possible down the 0 -> 1 -> 3 branch before backtracking.

---

## 5. Common FAANG Interview Patterns

### Pattern 1: Grid Traversal / Number of Islands (LC 200)

Treat a 2D grid as an implicit graph. Each cell with value `1` is a node. Run DFS/BFS from each unvisited `1` cell to mark the entire island as visited.

```python
def numIslands(grid):
    count = 0
    for r in range(len(grid)):
        for c in range(len(grid[0])):
            if grid[r][c] == "1":
                dfs_mark(grid, r, c)  # sink the island
                count += 1
    return count
```

### Pattern 2: Topological Sort / Course Schedule (LC 207, 210)

Given prerequisites (directed edges), determine if you can finish all courses (detect cycle in DAG) or find a valid ordering (topological sort).

```python
# Kahn's Algorithm (BFS-based topological sort)
def canFinish(numCourses, prerequisites):
    indegree = [0] * numCourses
    graph = defaultdict(list)
    for course, prereq in prerequisites:
        graph[prereq].append(course)
        indegree[course] += 1

    queue = deque([i for i in range(numCourses) if indegree[i] == 0])
    taken = 0
    while queue:
        node = queue.popleft()
        taken += 1
        for neighbor in graph[node]:
            indegree[neighbor] -= 1
            if indegree[neighbor] == 0:
                queue.append(neighbor)
    return taken == numCourses
```

### Pattern 3: Shortest Path / Word Ladder (LC 127)

Transform one word to another, changing one letter at a time. Each word is a node; edges connect words differing by one letter. BFS finds the shortest transformation sequence.

### Pattern 4: Clone Graph (LC 133)

Deep copy a graph. Use DFS/BFS with a hashmap `{original_node: cloned_node}` to handle cycles and avoid infinite loops.

### Pattern 5: Cycle Detection in Directed Graph

Use DFS with three states: WHITE (unvisited), GRAY (in current path), BLACK (fully processed). If you visit a GRAY node, you found a cycle.

```python
def has_cycle(graph, n):
    WHITE, GRAY, BLACK = 0, 1, 2
    color = [WHITE] * n

    def dfs(node):
        color[node] = GRAY
        for neighbor in graph[node]:
            if color[neighbor] == GRAY:
                return True  # back edge = cycle
            if color[neighbor] == WHITE and dfs(neighbor):
                return True
        color[node] = BLACK
        return False

    return any(dfs(i) for i in range(n) if color[i] == WHITE)
```

### Pattern 6: Multi-Source BFS / Rotting Oranges (LC 994)

Start BFS from ALL sources simultaneously. Initialize the queue with all rotten oranges. Each level of BFS represents one minute passing. This pattern also appears in "Walls and Gates" (LC 286).

### Pattern 7: Union-Find / Connected Components (LC 323, 547)

While not a traversal, Union-Find is an alternative to DFS/BFS for connected component problems. Especially useful when edges arrive dynamically (stream of connections).

---

## 6. Key Takeaways

- **Default to adjacency list** for interview graph problems. Convert edge lists to adjacency lists before traversing.
- **BFS = shortest path in unweighted graphs.** Any time you see "minimum steps," "fewest moves," or "shortest path" without weights, reach for BFS.
- **DFS = exploration and detection.** Cycle detection, connected components, topological sort, and backtracking are all DFS territory.
- **Both BFS and DFS run in O(V + E) time.** The difference is in space usage patterns and what guarantees they provide, not raw speed.
- **Always use a `visited` set.** Forgetting this causes infinite loops in graphs with cycles. Add to `visited` when you enqueue/push, not when you dequeue/pop (for BFS; this prevents duplicate entries in the queue).
- **Grids are implicit graphs.** A grid of size M x N has M*N nodes and up to 4*M*N edges. Use `(row, col)` tuples as node identifiers.
- **Know both iterative and recursive DFS.** Recursive is cleaner for interviews, but iterative avoids stack overflow for graphs with 100,000+ nodes in a long chain.
- **Topological sort only works on DAGs.** If the graph has a cycle, topological ordering is impossible -- and detecting this is a common interview question.
- **Multi-source BFS is a powerful pattern.** When a problem has multiple starting points, initialize the queue with all of them instead of running separate BFS from each.
