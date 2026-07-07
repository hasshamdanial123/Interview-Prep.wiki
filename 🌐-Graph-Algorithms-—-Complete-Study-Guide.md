---

## 🗺️ Full Roadmap

| Phase | Topics |
|---|---|
| **Phase 1** — Foundations | Graph types, representations, terminology |
| **Phase 2** — Core Traversals | BFS, DFS, Connected Components, Cycle Detection, Bipartite |
| **Phase 3** — Grid Graphs | 01 Matrix, Flood Fill, Pacific Atlantic Water Flow |
| **Phase 4** — Shortest Paths | Dijkstra, Bellman-Ford, 0-1 BFS |
| **Phase 5** — Advanced | Topological Sort, Union-Find, MST, Tarjan's SCC |

---

## 📌 Phase 1 — Foundations

### What Is A Graph?

Every graph has **nodes** (points) connected by **edges** (connections).

| Real World | Nodes | Edges |
|---|---|---|
| Road map | Cities | Roads |
| Social network | People | Friendships |
| Web | Pages | Links |

---

### Types Of Graphs

| Type | Meaning | Example |
|---|---|---|
| Undirected | A—B means both directions | Facebook friends |
| Directed | A→B means one direction only | Twitter follows |
| Weighted | Edges have costs | Road distances |
| Unweighted | All edges equal | Social connections |
| DAG | Directed + no cycles | Course prerequisites |

---

### Terminology

| Term | Meaning |
|---|---|
| Node / Vertex | A point in the graph |
| Edge | A connection between two nodes |
| Degree | Number of edges on a node |
| In-degree | Edges coming IN (directed) |
| Out-degree | Edges going OUT (directed) |
| Path | Sequence of nodes connected by edges |
| Cycle | Path that starts and ends at same node |
| Neighbour | Node directly connected by one edge |

---

### Adjacency List vs Matrix

#### ✅ Adjacency List (preferred)

```java
List<List<Integer>> adj = new ArrayList<>();
for (int i = 0; i < n; i++) adj.add(new ArrayList<>());

// Add undirected edge 0-1
adj.get(0).add(1);
adj.get(1).add(0);
```

- Space: **O(V + E)** — efficient for sparse graphs
- Use: **almost always** ✅

#### Adjacency Matrix

```java
int[][] matrix = new int[n][n];
matrix[0][1] = 1;
matrix[1][0] = 1;  // undirected
```

- Space: **O(V²)** — wastes memory for sparse graphs
- Use: dense graphs, O(1) edge lookup needed

#### Weighted Graph

```java
List<List<int[]>> adj = new ArrayList<>();
// Each entry: [neighbour, weight]
adj.get(0).add(new int[]{1, 5});  // edge 0→1 weight 5
```

---

### Building Adjacency List From Edge List

```java
List<List<Integer>> adj = new ArrayList<>();
for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
for (int[] e : edges) {
    adj.get(e[0]).add(e[1]);
    adj.get(e[1]).add(e[0]);  // undirected: both directions
}
```

---

## 📌 Phase 2 — Core Traversals

---

### BFS (Breadth-First Search)

Explores **level by level** — like ripples in water. Uses a **Queue (FIFO)**.
Gives **shortest path** in unweighted graphs.
> ⚠️ Mark visited **BEFORE** adding to queue, not after polling.

#### BFS Template

```java
void bfs(int start, List<List<Integer>> adj, int n) {
    boolean[] visited = new boolean[n];
    Queue<Integer> q = new LinkedList<>();
    visited[start] = true;
    q.add(start);

    while (!q.isEmpty()) {
        int node = q.poll();
        // process node
        for (int neighbour : adj.get(node)) {
            if (!visited[neighbour]) {
                visited[neighbour] = true;   // mark BEFORE adding
                q.add(neighbour);
            }
        }
    }
}
```

#### BFS With Distance Tracking

```java
int[] dist = new int[n];
Arrays.fill(dist, -1);
dist[start] = 0;
q.add(start);

while (!q.isEmpty()) {
    int node = q.poll();
    for (int neighbour : adj.get(node)) {
        if (dist[neighbour] == -1) {
            dist[neighbour] = dist[node] + 1;
            q.add(neighbour);
        }
    }
}
```

#### BFS Level By Level (Step Counting)

```java
while (!q.isEmpty()) {
    int size = q.size();           // snapshot of current level
    for (int i = 0; i < size; i++) {
        int node = q.poll();
        // process
    }
    steps++;                       // one full level = one step
}
```

---

### 1. Number of Islands 🟡
> [LeetCode #200](https://leetcode.com/problems/number-of-islands/)

Count connected groups of `'1'` cells in a grid.

**Key Insight:** Every cell = one node. Answer = number of connected components of `'1'` cells.

| Step | Answer |
|---|---|
| **State** | `visited[r][c]` = has this cell been processed? |
| **Recurrence** | BFS from each unvisited `'1'`, spread to all connected `'1'`s |
| **Base** | Each unvisited `'1'` in outer loop = new island |
| **Answer** | Count of BFS starts |

```java
class Solution {
    public int numIslands(char[][] grid) {
        int rows = grid.length, cols = grid[0].length;
        boolean[][] visited = new boolean[rows][cols];
        int[][] dirs = {{-1,0},{1,0},{0,-1},{0,1}};
        int islands = 0;

        for (int r = 0; r < rows; r++) {
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == '1' && !visited[r][c]) {
                    islands++;
                    visited[r][c] = true;
                    Queue<int[]> q = new LinkedList<>();
                    q.add(new int[]{r, c});
                    while (!q.isEmpty()) {
                        int[] curr = q.poll();
                        for (int[] d : dirs) {
                            int nr = curr[0]+d[0], nc = curr[1]+d[1];
                            if (nr >= 0 && nr < rows && nc >= 0 && nc < cols
                                && grid[nr][nc] == '1' && !visited[nr][nc]) {
                                visited[nr][nc] = true;
                                q.add(new int[]{nr, nc});
                            }
                        }
                    }
                }
            }
        }
        return islands;
    }
}
```

---

### 2. Rotting Oranges 🟡 — Multi-Source BFS
> [LeetCode #994](https://leetcode.com/problems/rotting-oranges/)

All rotten oranges spread simultaneously. Find minimum minutes until no fresh oranges remain.

**Key Insight — Multi-Source BFS:** Add ALL rotten oranges to queue at minute=0. Single-source BFS gives wrong time when multiple sources spread simultaneously.

| Step | Answer |
|---|---|
| **State** | `grid[r][c]` value + `fresh` count |
| **Recurrence** | Each level rots all adjacent fresh oranges |
| **Base** | All rotten oranges in queue at minute=0 |
| **Answer** | `fresh == 0 ? minutes : -1` |

```java
class Solution {
    public int orangesRotting(int[][] grid) {
        int rows = grid.length, cols = grid[0].length;
        Queue<int[]> q = new LinkedList<>();
        int fresh = 0;
        int[][] dirs = {{-1,0},{1,0},{0,-1},{0,1}};

        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++) {
                if (grid[r][c] == 2) q.add(new int[]{r, c});
                if (grid[r][c] == 1) fresh++;
            }

        int minutes = 0;
        while (!q.isEmpty() && fresh > 0) {
            int size = q.size();
            for (int i = 0; i < size; i++) {
                int[] curr = q.poll();
                for (int[] d : dirs) {
                    int nr = curr[0]+d[0], nc = curr[1]+d[1];
                    if (nr >= 0 && nr < rows && nc >= 0 && nc < cols
                        && grid[nr][nc] == 1) {
                        grid[nr][nc] = 2;
                        fresh--;
                        q.add(new int[]{nr, nc});
                    }
                }
            }
            minutes++;
        }
        return fresh == 0 ? minutes : -1;
    }
}
```

---

### 3. Word Ladder 🔴 — Implicit Graph BFS
> [LeetCode #127](https://leetcode.com/problems/word-ladder/)

Find shortest transformation sequence, changing one letter at a time.

**Key Insight — Implicit Graph:** Graph is NOT given — edges are built on the fly. Nodes = words. Edges = two words differing by exactly one letter.

> ⚠️ Use `Set` (not `List`) for O(1) lookup. Remove word from set = mark visited.

| Step | Answer |
|---|---|
| **State** | Current word + steps taken |
| **Recurrence** | Try all 1-letter changes, add valid words to queue |
| **Base** | `beginWord` in queue, steps=1 |
| **Answer** | `steps+1` when `endWord` found |

```java
class Solution {
    public int ladderLength(String beginWord, String endWord, List<String> wordList) {
        Set<String> wordSet = new HashSet<>(wordList);
        if (!wordSet.contains(endWord)) return 0;

        Queue<String> q = new LinkedList<>();
        q.add(beginWord);
        wordSet.remove(beginWord);
        int steps = 1;

        while (!q.isEmpty()) {
            int size = q.size();
            for (int i = 0; i < size; i++) {
                String word = q.poll();
                char[] chars = word.toCharArray();
                for (int j = 0; j < chars.length; j++) {
                    char orig = chars[j];
                    for (char c = 'a'; c <= 'z'; c++) {
                        chars[j] = c;
                        String newWord = new String(chars);
                        if (newWord.equals(endWord)) return steps + 1;
                        if (wordSet.contains(newWord)) {
                            wordSet.remove(newWord);
                            q.add(newWord);
                        }
                    }
                    chars[j] = orig;
                }
            }
            steps++;
        }
        return 0;
    }
}
```

---

### DFS (Depth-First Search)

Goes as **deep as possible** before backtracking. Uses **Stack or Recursion**.
Better for: cycle detection, topological sort, exploring all paths.

#### DFS Template — Recursive

```java
void dfs(int node, boolean[] visited, List<List<Integer>> adj) {
    visited[node] = true;
    for (int neighbour : adj.get(node))
        if (!visited[neighbour])
            dfs(neighbour, visited, adj);
}
```

#### DFS Template — Iterative

```java
Stack<Integer> stack = new Stack<>();
stack.push(start);
while (!stack.isEmpty()) {
    int node = stack.pop();
    if (visited[node]) continue;
    visited[node] = true;
    for (int neighbour : adj.get(node))
        if (!visited[neighbour])
            stack.push(neighbour);
}
```

---

### 4. Clone Graph 🟡
> [LeetCode #133](https://leetcode.com/problems/clone-graph/)

Deep copy a graph — new node objects, same structure.

**Key Insight:** `HashMap<OriginalNode, ClonedNode>` prevents infinite loops on cycles. Save clone to map **BEFORE** exploring neighbours.

| Step | Answer |
|---|---|
| **State** | `map[original]` = its clone |
| **Recurrence** | `clone.neighbors = [cloneGraph(n) for each n]` |
| **Base** | `map.containsKey(node)` → return existing clone |
| **Answer** | Return clone of starting node |

```java
class Solution {
    Map<Node, Node> map = new HashMap<>();

    public Node cloneGraph(Node node) {
        if (node == null) return null;
        if (map.containsKey(node)) return map.get(node);

        Node clone = new Node(node.val);
        map.put(node, clone);  // save BEFORE exploring

        for (Node neighbour : node.neighbors)
            clone.neighbors.add(cloneGraph(neighbour));

        return clone;
    }
}
```

---

### 5. Cycle Detection

#### Undirected Graph — Parent Tracking

> Cycle found when: visited neighbour ≠ parent

```java
boolean hasCycle(int n, List<List<Integer>> adj) {
    boolean[] visited = new boolean[n];
    for (int i = 0; i < n; i++)
        if (!visited[i])
            if (dfs(i, -1, visited, adj)) return true;
    return false;
}

boolean dfs(int node, int parent, boolean[] visited, List<List<Integer>> adj) {
    visited[node] = true;
    for (int neighbour : adj.get(node)) {
        if (!visited[neighbour]) {
            if (dfs(neighbour, node, visited, adj)) return true;
        } else if (neighbour != parent) return true;  // CYCLE ✅
    }
    return false;
}
```

#### Directed Graph — 3-Color Marking

| Color | Meaning |
|---|---|
| WHITE (0) | Never visited |
| GRAY (1) | Currently on DFS path right now |
| BLACK (2) | Fully explored, safe |

> **GRAY node reached = cycle. BLACK node reached = safe, skip.**

```java
boolean hasCycle(int n, List<List<Integer>> adj) {
    int[] color = new int[n];
    for (int i = 0; i < n; i++)
        if (color[i] == 0)
            if (dfs(i, color, adj)) return true;
    return false;
}

boolean dfs(int node, int[] color, List<List<Integer>> adj) {
    color[node] = 1;  // GRAY
    for (int neighbour : adj.get(node)) {
        if (color[neighbour] == 1) return true;   // GRAY = CYCLE ✅
        if (color[neighbour] == 0)
            if (dfs(neighbour, color, adj)) return true;
        // BLACK = skip safely
    }
    color[node] = 2;  // BLACK
    return false;
}
```

#### LeetCode Application — Course Schedule 🟡
> [LeetCode #207](https://leetcode.com/problems/course-schedule/)

```
Can you finish all courses without circular prerequisites?
= Does directed prerequisite graph have NO cycle?

return !hasCycle(numCourses, adj)
```

---

### 6. Bipartite Checking 🟡
> [LeetCode #785](https://leetcode.com/problems/is-graph-bipartite/)

Can all nodes be split into two groups where no edge connects same-group nodes?

**Key Insight — 2-Coloring:** Color every node RED or BLUE. Neighbours must have opposite colors. Conflict = not bipartite. Odd-length cycles are always NOT bipartite.

| Step | Answer |
|---|---|
| **State** | `color[node]` = 1 (RED), -1 (BLUE), 0 (uncolored) |
| **Recurrence** | `color[neighbour] = -color[node]` |
| **Base** | First node of each component = RED |
| **Answer** | No conflict found → true |

```java
class Solution {
    public boolean isBipartite(int[][] graph) {
        int n = graph.length;
        int[] color = new int[n];

        for (int i = 0; i < n; i++)
            if (color[i] == 0)
                if (!bfs(i, color, graph)) return false;

        return true;
    }

    boolean bfs(int start, int[] color, int[][] graph) {
        Queue<Integer> q = new LinkedList<>();
        color[start] = 1;
        q.add(start);

        while (!q.isEmpty()) {
            int node = q.poll();
            for (int neighbour : graph[node]) {
                if (color[neighbour] == 0) {
                    color[neighbour] = -color[node];
                    q.add(neighbour);
                } else if (color[neighbour] == color[node]) {
                    return false;   // CONFLICT ❌
                }
            }
        }
        return true;
    }
}
```

---

### 7. Connected Components

Count how many disconnected groups exist in the graph.

**Key Insight:** Each new BFS/DFS from an unvisited node = one new component.

```java
int countComponents(int n, int[][] edges) {
    List<List<Integer>> adj = new ArrayList<>();
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) {
        adj.get(e[0]).add(e[1]);
        adj.get(e[1]).add(e[0]);
    }

    boolean[] visited = new boolean[n];
    int components = 0;

    for (int i = 0; i < n; i++) {
        if (!visited[i]) {
            components++;
            dfs(i, visited, adj);
        }
    }
    return components;
}

void dfs(int node, boolean[] visited, List<List<Integer>> adj) {
    visited[node] = true;
    for (int neighbour : adj.get(node))
        if (!visited[neighbour])
            dfs(neighbour, visited, adj);
}
```

---

## 📊 Phase 2 — Pattern Summary

| Problem | Algorithm | Key Idea |
|---|---|---|
| Number of Islands | BFS | Count grid components |
| Rotting Oranges | Multi-source BFS | All sources at once, level=minute |
| Word Ladder | Implicit graph BFS | Build edges on the fly, Set lookup |
| Clone Graph | DFS + HashMap | Save clone before exploring |
| Cycle (undirected) | DFS + parent | visited ≠ parent → cycle |
| Cycle (directed) | DFS 3-color | GRAY=cycle, BLACK=safe |
| Bipartite | BFS 2-color | Conflict = not bipartite |
| Connected Components | BFS/DFS | Count fresh starts |

### BFS vs DFS — Quick Reference

| BFS ✅ | DFS ✅ |
|---|---|
| Shortest path | Cycle detection |
| Level-by-level traversal | Topological sort |
| Multi-source spreading | Explore all paths |
| Closest nodes first | Tree traversals |

---

## ✅ Phase 1-2 Completion Checklist

- [x] Graph types and representations
- [x] Adjacency list building
- [x] BFS template + distance tracking
- [x] Multi-source BFS
- [x] Implicit graph BFS
- [x] DFS template (recursive + iterative)
- [x] Clone Graph (DFS + HashMap)
- [x] Cycle detection — undirected (parent) + directed (3-color)
- [x] Bipartite checking (2-coloring)
- [x] Connected components

---

## 📌 Phase 3 — Grid Graphs

---

### Grid Graph Recap

```
Every cell [r][c] = one node.
Edges = adjacent cells (up/down/left/right).
Node index = r * cols + c  (to convert 2D → 1D if needed).

int[][] dirs = {{-1,0},{1,0},{0,-1},{0,1}};  // standard 4-direction array
```

---

### 1. 01 Matrix 🟡
> [LeetCode #542](https://leetcode.com/problems/01-matrix/)

Find distance of each cell to its nearest `0`.

#### ❓ Why Not BFS From Each `1`?

```
BFS from every '1' cell = O(n²) per cell = O(n⁴) total → TLE ❌

Reverse: BFS from ALL '0' cells simultaneously.
First time BFS reaches a '1' = shortest distance from any '0'. ✅
Same trick as Rotting Oranges.
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dist[r][c]` = shortest distance to nearest 0 |
| **Recurrence** | `dist[nr][nc] = dist[curr] + 1` if shorter |
| **Base** | All `0` cells → `dist=0` in queue. All `1` cells → `dist=∞` |
| **Answer** | Return `dist` grid |

#### Solution

```java
class Solution {
    public int[][] updateMatrix(int[][] mat) {
        int rows = mat.length, cols = mat[0].length;
        int[][] dist = new int[rows][cols];
        int[][] dirs = {{-1,0},{1,0},{0,-1},{0,1}};
        Queue<int[]> q = new LinkedList<>();

        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++) {
                if (mat[r][c] == 0) {
                    dist[r][c] = 0;
                    q.add(new int[]{r, c});
                } else {
                    dist[r][c] = Integer.MAX_VALUE;
                }
            }

        while (!q.isEmpty()) {
            int[] curr = q.poll();
            for (int[] d : dirs) {
                int nr = curr[0]+d[0], nc = curr[1]+d[1];
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols) {
                    if (dist[curr[0]][curr[1]] + 1 < dist[nr][nc]) {
                        dist[nr][nc] = dist[curr[0]][curr[1]] + 1;
                        q.add(new int[]{nr, nc});
                    }
                }
            }
        }
        return dist;
    }
}
```

#### Trace

```
mat:          dist (start):     dist (final):
0 0 0         0  0  0           0  0  0
0 1 0         0  ∞  0           0  1  0
1 1 1         ∞  ∞  ∞           1  2  1

BFS from all 0s simultaneously:
  (1,1) reached from (0,1),(1,0),(1,2) → dist=1
  (2,0),(2,2) reached from row 1       → dist=1
  (2,1) reached from (2,0) or (2,2)    → dist=2 ✅
```

---

### 2. Flood Fill 🟡
> [LeetCode #733](https://leetcode.com/problems/flood-fill/)

Starting from a cell, recolor all connected cells with the same original color.

#### Key Insight

```
Recoloring = marking visited.
After image[r][c] = newColor, revisiting it fails the
originalColor check → stops naturally. No visited[] needed. ✅

Edge case: if originalColor == newColor → return immediately (infinite loop otherwise).
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `image[r][c]` value |
| **Recurrence** | DFS to all 4 neighbours with same original color |
| **Base** | Out of bounds or wrong color → stop |
| **Answer** | Return modified image |

#### Solution

```java
class Solution {
    public int[][] floodFill(int[][] image, int sr, int sc, int color) {
        int originalColor = image[sr][sc];
        if (originalColor == color) return image;  // edge case
        dfs(image, sr, sc, originalColor, color);
        return image;
    }

    void dfs(int[][] image, int r, int c, int originalColor, int newColor) {
        if (r < 0 || r >= image.length ||
            c < 0 || c >= image[0].length ||
            image[r][c] != originalColor) return;

        image[r][c] = newColor;   // recolor = mark visited

        dfs(image, r-1, c, originalColor, newColor);
        dfs(image, r+1, c, originalColor, newColor);
        dfs(image, r, c-1, originalColor, newColor);
        dfs(image, r, c+1, originalColor, newColor);
    }
}
```

#### Trace

```
image:          Start (1,1), originalColor=1, newColor=2
1 1 1
1 1 0
1 0 1

DFS from (1,1):
  (1,1)→2, (0,1)→2, (0,0)→2, (0,2)→2
  (1,0)→2, (2,0)→2
  (1,2)=0  → STOP (wrong color)
  (2,1)=0  → STOP (wrong color)

Final:
2 2 2
2 2 0
2 0 1  ✅
```

---

### 3. Pacific Atlantic Water Flow 🔴
> [LeetCode #417](https://leetcode.com/problems/pacific-atlantic-water-flow/)

Find all cells whose water can flow to both the Pacific and Atlantic oceans.

```
Pacific  touches: top row + left column
Atlantic touches: bottom row + right column
Water flows: high → low (or equal height)
```

#### ❓ Why Reverse Direction?

```
Naive: for each cell, BFS to see if it reaches each ocean → O(n⁴) ❌

Reverse: BFS FROM ocean borders INTO land (uphill, height ≥ current)
  Pacific BFS  → marks all cells that CAN reach Pacific
  Atlantic BFS → marks all cells that CAN reach Atlantic
  Answer       → cells marked by BOTH ✅  O(n²)
```

#### ❓ Why ≥ Instead Of ≤?

```
Normal:  water flows cell→ocean  (need next height ≤ current)
Reverse: ocean "flows" into land (need next height ≥ current)

The condition flips when you reverse direction. ✅
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `pacific[r][c]`, `atlantic[r][c]` = can reach this ocean? |
| **Recurrence** | BFS to neighbours with `height ≥ current height` |
| **Base** | All border cells of each ocean = true, added to queue |
| **Answer** | Cells where `pacific[r][c] && atlantic[r][c]` |

#### Solution

```java
class Solution {
    int[][] dirs = {{-1,0},{1,0},{0,-1},{0,1}};

    public List<List<Integer>> pacificAtlantic(int[][] heights) {
        int rows = heights.length, cols = heights[0].length;
        boolean[][] pacific  = new boolean[rows][cols];
        boolean[][] atlantic = new boolean[rows][cols];
        Queue<int[]> pacQueue = new LinkedList<>();
        Queue<int[]> atlQueue = new LinkedList<>();

        for (int r = 0; r < rows; r++) {
            pacific[r][0] = true;       pacQueue.add(new int[]{r, 0});
            atlantic[r][cols-1] = true; atlQueue.add(new int[]{r, cols-1});
        }
        for (int c = 0; c < cols; c++) {
            pacific[0][c] = true;       pacQueue.add(new int[]{0, c});
            atlantic[rows-1][c] = true; atlQueue.add(new int[]{rows-1, c});
        }

        bfs(pacQueue, pacific, heights, rows, cols);
        bfs(atlQueue, atlantic, heights, rows, cols);

        List<List<Integer>> result = new ArrayList<>();
        for (int r = 0; r < rows; r++)
            for (int c = 0; c < cols; c++)
                if (pacific[r][c] && atlantic[r][c])
                    result.add(Arrays.asList(r, c));

        return result;
    }

    void bfs(Queue<int[]> q, boolean[][] visited,
             int[][] heights, int rows, int cols) {
        while (!q.isEmpty()) {
            int[] curr = q.poll();
            for (int[] d : dirs) {
                int nr = curr[0]+d[0], nc = curr[1]+d[1];
                if (nr >= 0 && nr < rows && nc >= 0 && nc < cols
                    && !visited[nr][nc]
                    && heights[nr][nc] >= heights[curr[0]][curr[1]]) {
                    visited[nr][nc] = true;
                    q.add(new int[]{nr, nc});
                }
            }
        }
    }
}
```

---

## 📊 Phase 3 — Pattern Summary

| Problem | Algorithm | Key Trick |
|---|---|---|
| 01 Matrix | Multi-source BFS | BFS from all 0s, not from each 1 |
| Flood Fill | DFS | Recolor = mark visited, no visited[] needed |
| Pacific Atlantic | Two BFS | Reverse direction, height ≥ current |

### The Reverse BFS Pattern

```
When "find cells that can reach X" is slow:
  → Reverse it: "BFS from X, find reachable cells"
  → Condition flips (≤ becomes ≥, or vice versa)

Used in:
  01 Matrix        → BFS from 0s instead of from 1s
  Rotting Oranges  → BFS from rotten instead of from fresh
  Pacific Atlantic → BFS from oceans instead of from cells
```

---

## ✅ Phase 3 Completion Checklist

- [x] 01 Matrix (reverse multi-source BFS)
- [x] Flood Fill (DFS recoloring)
- [x] Pacific Atlantic Water Flow (two reverse BFS)

---

## 📌 Phase 4 — Shortest Paths

---

### When To Use Which Algorithm?

| Algorithm | Edge Weights | Data Structure | Time |
|---|---|---|---|
| BFS | Unweighted (all 1) | Queue | O(V+E) |
| 0-1 BFS | Only 0 or 1 | Deque | O(V+E) |
| Dijkstra | Any (non-negative) | Priority Queue | O((V+E) log V) |
| Bellman-Ford | Any (including negative) | Arrays | O(V×E) |

---

### 1. Dijkstra's Algorithm 🟡

Find shortest path from a source to all nodes in a **weighted, non-negative** graph.

#### ❓ Why BFS Fails On Weighted Graphs

```
BFS assumes all edges cost 1.
With weights, BFS marks a node "done" too early.

Example:
  0 →(10)→ 1
  0 →(1)→  2 →(1)→ 1

BFS: dist[1]=10 (1 hop). Never revisits.
Correct: dist[1]=2  (via 0→2→1). BFS misses this. ❌
```

#### ❓ Why Dijkstra Fails With Negative Edges

```
Dijkstra marks nodes as "permanently done" when popped.
Assumes: more edges = more cost → no cheaper path found later.
Negative edge breaks this — can DECREASE cost later.

Fix: use Bellman-Ford instead.
```

#### The Greedy Rule

```
Always process the UNVISITED node with SMALLEST known distance.
If it's the smallest, no future negative path can make it cheaper.
(Only works when all edges ≥ 0)
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dist[i]` = shortest distance from source to node i |
| **Recurrence** | `dist[v] = min(dist[v], dist[u] + weight(u→v))` |
| **Base** | `dist[source] = 0`, all others = ∞ |
| **Answer** | `dist[]` array |

#### Template

```java
int[] dijkstra(int start, int n, List<List<int[]>> adj) {
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[start] = 0;

    PriorityQueue<int[]> pq = new PriorityQueue<>((a,b) -> a[0]-b[0]);
    pq.add(new int[]{0, start});
    boolean[] visited = new boolean[n];

    while (!pq.isEmpty()) {
        int[] curr = pq.poll();
        int d = curr[0], node = curr[1];

        if (visited[node]) continue;
        visited[node] = true;

        for (int[] edge : adj.get(node)) {
            int neighbour = edge[0], weight = edge[1];
            if (d + weight < dist[neighbour]) {
                dist[neighbour] = d + weight;
                pq.add(new int[]{dist[neighbour], neighbour});
            }
        }
    }
    return dist;
}
```

#### LeetCode — Network Delay Time 🟡
> [LeetCode #743](https://leetcode.com/problems/network-delay-time/)

```
Signal sent from source k to all nodes.
Return time until ALL nodes receive signal.
= max(dist[]) after Dijkstra from k.
= -1 if any node unreachable.
```

```java
class Solution {
    public int networkDelayTime(int[][] times, int n, int k) {
        List<List<int[]>> adj = new ArrayList<>();
        for (int i = 0; i <= n; i++) adj.add(new ArrayList<>());
        for (int[] t : times)
            adj.get(t[0]).add(new int[]{t[1], t[2]});

        int[] dist = new int[n + 1];
        Arrays.fill(dist, Integer.MAX_VALUE / 2);
        dist[k] = 0;

        PriorityQueue<int[]> pq = new PriorityQueue<>((a,b) -> a[0]-b[0]);
        pq.add(new int[]{0, k});
        boolean[] visited = new boolean[n + 1];

        while (!pq.isEmpty()) {
            int[] curr = pq.poll();
            int d = curr[0], node = curr[1];
            if (visited[node]) continue;
            visited[node] = true;
            for (int[] edge : adj.get(node)) {
                int neighbour = edge[0], weight = edge[1];
                if (d + weight < dist[neighbour]) {
                    dist[neighbour] = d + weight;
                    pq.add(new int[]{dist[neighbour], neighbour});
                }
            }
        }

        int maxDist = 0;
        for (int i = 1; i <= n; i++) {
            if (dist[i] == Integer.MAX_VALUE / 2) return -1;
            maxDist = Math.max(maxDist, dist[i]);
        }
        return maxDist;
    }
}
```

---

### 2. Bellman-Ford Algorithm 🔴

Find shortest path with **negative edge weights**. Detects **negative cycles**.

#### ❓ Why Dijkstra Breaks, Bellman-Ford Doesn't

```
Dijkstra: locks nodes permanently after popping.
          A negative edge found later can't fix already-locked nodes.

Bellman-Ford: never locks anything.
              Relaxes ALL edges repeatedly → always corrects itself. ✅
```

#### ❓ Why n-1 Rounds?

```
Shortest path with n nodes has at most n-1 edges.
After round i → guaranteed shortest path using ≤ i edges.
After n-1 rounds → guaranteed shortest path overall. ✅
```

#### ❓ How To Detect Negative Cycle?

```
After n-1 rounds, run ONE more round.
If any dist still decreases → negative cycle exists.
(Legitimate paths can't improve after n-1 rounds)
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `dist[i]` = shortest distance from source to node i |
| **Recurrence** | Relax every edge: `dist[v] = min(dist[v], dist[u] + w)` |
| **Base** | `dist[source] = 0`, all others = ∞ |
| **Answer** | `dist[]` after n-1 rounds, null if negative cycle |

#### Template

```java
int[] bellmanFord(int start, int n, int[][] edges) {
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE / 2);
    dist[start] = 0;

    for (int i = 0; i < n - 1; i++) {
        for (int[] edge : edges) {
            int u = edge[0], v = edge[1], w = edge[2];
            if (dist[u] + w < dist[v])
                dist[v] = dist[u] + w;
        }
    }

    // Negative cycle check
    for (int[] edge : edges) {
        int u = edge[0], v = edge[1], w = edge[2];
        if (dist[u] + w < dist[v]) return null;  // negative cycle!
    }

    return dist;
}
```

#### LeetCode — Cheapest Flights Within K Stops 🟡
> [LeetCode #787](https://leetcode.com/problems/cheapest-flights-within-k-stops/)

```
Find cheapest flight from src to dst with AT MOST k stops.
k stops = k+1 edges maximum.
→ Run Bellman-Ford exactly k+1 rounds. ✅
```

#### ❓ Why Clone dist Into temp Each Round?

```
Without clone: updating dist[v] immediately affects dist[w] in SAME round.
→ One round might use 2+ edges. Wrong count.

With clone: each round uses ONLY values from previous round.
→ Each round = exactly 1 more edge. ✅
```

```java
class Solution {
    public int findCheapestPrice(int n, int[][] flights, int src, int dst, int k) {
        int[] dist = new int[n];
        Arrays.fill(dist, Integer.MAX_VALUE / 2);
        dist[src] = 0;

        for (int i = 0; i <= k; i++) {
            int[] temp = dist.clone();  // snapshot before this round
            for (int[] flight : flights) {
                int u = flight[0], v = flight[1], w = flight[2];
                if (dist[u] + w < temp[v])
                    temp[v] = dist[u] + w;
            }
            dist = temp;
        }

        return dist[dst] >= Integer.MAX_VALUE / 2 ? -1 : dist[dst];
    }
}
```

---

### 3. 0-1 BFS 🟡

Fastest shortest path when edge weights are **only 0 or 1**.

#### The Core Idea

```
Weight 0 edge → add to FRONT of deque (same cost, process immediately)
Weight 1 edge → add to BACK  of deque (costs more, process later)

Deque stays sorted by distance automatically.
No log n overhead of priority queue → O(V+E). ✅
```

#### ❓ Why Deque Stays Sorted

```
dist[front] ≤ dist[back] always.

Adding 0-cost: dist[neighbour] = dist[curr] + 0 = dist[curr]
  → same as current front → goes to front ✅

Adding 1-cost: dist[neighbour] = dist[curr] + 1
  → slightly more expensive → goes to back ✅
```

#### Template

```java
int[] bfs01(int start, int n, List<List<int[]>> adj) {
    int[] dist = new int[n];
    Arrays.fill(dist, Integer.MAX_VALUE);
    dist[start] = 0;

    Deque<Integer> deque = new ArrayDeque<>();
    deque.addFirst(start);

    while (!deque.isEmpty()) {
        int node = deque.pollFirst();
        for (int[] edge : adj.get(node)) {
            int neighbour = edge[0], weight = edge[1];
            int newDist = dist[node] + weight;
            if (newDist < dist[neighbour]) {
                dist[neighbour] = newDist;
                if (weight == 0) deque.addFirst(neighbour);
                else             deque.addLast(neighbour);
            }
        }
    }
    return dist;
}
```

#### LeetCode — Minimum Cost Path In Grid 🔴
> [LeetCode #1368](https://leetcode.com/problems/minimum-cost-to-make-at-least-one-valid-path-in-a-grid/)

```
Grid has arrows (1=right, 2=left, 3=down, 4=up).
Follow arrow = cost 0. Change arrow = cost 1.
Find minimum cost from (0,0) to (rows-1, cols-1).
```

```java
class Solution {
    public int minCost(int[][] grid) {
        int rows = grid.length, cols = grid[0].length;
        int[][] dist = new int[rows][cols];
        for (int[] row : dist) Arrays.fill(row, Integer.MAX_VALUE);
        dist[0][0] = 0;

        int[][] dirs = {{0,1},{0,-1},{1,0},{-1,0}};
        Deque<int[]> deque = new ArrayDeque<>();
        deque.addFirst(new int[]{0, 0});

        while (!deque.isEmpty()) {
            int[] curr = deque.pollFirst();
            int r = curr[0], c = curr[1];
            for (int i = 0; i < 4; i++) {
                int nr = r + dirs[i][0], nc = c + dirs[i][1];
                if (nr < 0 || nr >= rows || nc < 0 || nc >= cols) continue;
                int cost = (grid[r][c] == i + 1) ? 0 : 1;
                int newDist = dist[r][c] + cost;
                if (newDist < dist[nr][nc]) {
                    dist[nr][nc] = newDist;
                    if (cost == 0) deque.addFirst(new int[]{nr, nc});
                    else           deque.addLast(new int[]{nr, nc});
                }
            }
        }
        return dist[rows-1][cols-1];
    }
}
```

---

## 📊 Phase 4 — Pattern Summary

| Algorithm | Use When | Key Structure |
|---|---|---|
| BFS | Unweighted graph | Queue |
| 0-1 BFS | Weights are only 0 or 1 | Deque (0→front, 1→back) |
| Dijkstra | Non-negative weights | Priority Queue (min first) |
| Bellman-Ford | Negative edges or limited hops | Arrays, relax n-1 times |

### Bellman-Ford Variants

```
Standard:          relax n-1 times → all shortest paths
K stops variant:   relax k+1 times → paths with ≤ k+1 edges
Negative cycle:    relax n times → if dist still changes = cycle
```

---

## ✅ Phase 4 Completion Checklist

- [x] Dijkstra — weighted non-negative shortest path
- [x] Network Delay Time (#743)
- [x] Bellman-Ford — negative edges + negative cycle detection
- [x] Cheapest Flights Within K Stops (#787)
- [x] 0-1 BFS — weights only 0 or 1
- [x] Minimum Cost Path in Grid (#1368)

---

## 📌 Phase 5 — Advanced Graph Algorithms

---

### 1. Topological Sort

Order nodes in a DAG so that for every edge A→B, A comes **before** B.
Only works on DAGs — cycles = no valid ordering.

#### ❓ When To Use?

```
Any time you have DEPENDENCIES:
  Course prerequisites, build systems, task ordering, package managers.
```

#### Kahn's Algorithm (BFS-based)

**Key concept — in-degree:** number of edges pointing INTO a node.
Node with `in-degree=0` → no prerequisites → safe to process first.

```
Algorithm:
  1. Find all nodes with in-degree=0 → add to queue
  2. Pop node → add to result
  3. Decrease in-degree of neighbours
  4. If neighbour's in-degree becomes 0 → add to queue
  5. If result.size() < n → cycle exists
```

```java
List<Integer> topoSort(int n, int[][] edges) {
    List<List<Integer>> adj = new ArrayList<>();
    int[] inDegree = new int[n];
    for (int i = 0; i < n; i++) adj.add(new ArrayList<>());
    for (int[] e : edges) { adj.get(e[0]).add(e[1]); inDegree[e[1]]++; }

    Queue<Integer> q = new LinkedList<>();
    for (int i = 0; i < n; i++) if (inDegree[i] == 0) q.add(i);

    List<Integer> result = new ArrayList<>();
    while (!q.isEmpty()) {
        int node = q.poll();
        result.add(node);
        for (int neighbour : adj.get(node)) {
            inDegree[neighbour]--;
            if (inDegree[neighbour] == 0) q.add(neighbour);
        }
    }
    return result.size() == n ? result : new ArrayList<>();  // empty = cycle
}
```

#### DFS-based Topological Sort

```
Add node to STACK after ALL descendants are explored.
Pop stack = reverse post-order = topological order. ✅
```

```java
void dfs(int node, boolean[] visited, Stack<Integer> stack,
         List<List<Integer>> adj) {
    visited[node] = true;
    for (int neighbour : adj.get(node))
        if (!visited[neighbour])
            dfs(neighbour, visited, stack, adj);
    stack.push(node);  // add AFTER all descendants
}

List<Integer> topoSort(int n, List<List<Integer>> adj) {
    boolean[] visited = new boolean[n];
    Stack<Integer> stack = new Stack<>();
    for (int i = 0; i < n; i++)
        if (!visited[i]) dfs(i, visited, stack, adj);
    List<Integer> result = new ArrayList<>();
    while (!stack.isEmpty()) result.add(stack.pop());
    return result;
}
```

#### LeetCode — Course Schedule II 🟡
> [LeetCode #210](https://leetcode.com/problems/course-schedule-ii/)

```
Return valid order to take all courses. Return [] if impossible (cycle).
= Return topological sort. Return [] if cycle detected.
```

```java
class Solution {
    public int[] findOrder(int numCourses, int[][] prerequisites) {
        List<List<Integer>> adj = new ArrayList<>();
        int[] inDegree = new int[numCourses];
        for (int i = 0; i < numCourses; i++) adj.add(new ArrayList<>());
        for (int[] p : prerequisites) { adj.get(p[1]).add(p[0]); inDegree[p[0]]++; }

        Queue<Integer> q = new LinkedList<>();
        for (int i = 0; i < numCourses; i++) if (inDegree[i] == 0) q.add(i);

        int[] result = new int[numCourses];
        int idx = 0;
        while (!q.isEmpty()) {
            int course = q.poll();
            result[idx++] = course;
            for (int next : adj.get(course)) {
                inDegree[next]--;
                if (inDegree[next] == 0) q.add(next);
            }
        }
        return idx == numCourses ? result : new int[]{};
    }
}
```

#### Kahn's vs DFS

| | Kahn's (BFS) | DFS |
|---|---|---|
| **Approach** | Process in-degree=0 nodes | Post-order + reverse |
| **Cycle detection** | `result.size() < n` | 3-color marking |
| **Better for** | Level-by-level processing | Natural recursion |

---

### 2. Union-Find (DSU)

Track which items belong to the same group. Merge groups efficiently.

#### Two Operations

```
find(x)   → which group does x belong to? (returns root)
union(x,y) → merge groups of x and y
```

#### ❓ Why Path Compression?

```
Without it: find() can take O(n) for a tall chain.
With it:    every node points directly to root after find().
            Next call = O(1). ✅
```

#### ❓ Why Union By Rank?

```
Always attach smaller tree under larger tree.
Prevents tall trees from forming.
Keeps find() fast even before path compression kicks in. ✅
```

#### Full DSU Implementation

```java
class DSU {
    int[] parent, rank;

    DSU(int n) {
        parent = new int[n];
        rank   = new int[n];
        for (int i = 0; i < n; i++) parent[i] = i;
    }

    int find(int x) {
        if (parent[x] != x)
            parent[x] = find(parent[x]);  // path compression
        return parent[x];
    }

    boolean union(int x, int y) {
        int rx = find(x), ry = find(y);
        if (rx == ry) return false;  // already same group

        if (rank[rx] < rank[ry])      parent[rx] = ry;
        else if (rank[rx] > rank[ry]) parent[ry] = rx;
        else { parent[ry] = rx; rank[rx]++; }

        return true;
    }

    boolean connected(int x, int y) { return find(x) == find(y); }
}
```

#### Cycle Detection With DSU

```java
boolean hasCycle(int n, int[][] edges) {
    DSU dsu = new DSU(n);
    for (int[] edge : edges)
        if (!dsu.union(edge[0], edge[1])) return true;  // already connected = cycle
    return false;
}
```

#### LeetCode — Number of Provinces 🟡
> [LeetCode #547](https://leetcode.com/problems/number-of-provinces/)

```java
class Solution {
    public int findCircleNum(int[][] isConnected) {
        int n = isConnected.length;
        DSU dsu = new DSU(n);
        for (int i = 0; i < n; i++)
            for (int j = i+1; j < n; j++)
                if (isConnected[i][j] == 1) dsu.union(i, j);

        int provinces = 0;
        for (int i = 0; i < n; i++)
            if (dsu.find(i) == i) provinces++;
        return provinces;
    }
}
```

#### DSU vs BFS/DFS

| | BFS/DFS | DSU |
|---|---|---|
| **Connected components** | ✅ | ✅ |
| **Cycle detection** | ✅ | ✅ (simpler) |
| **Dynamic connections** | ❌ slow | ✅ fast |
| **Time per operation** | O(V+E) | ~O(1) |

---

### 3. Minimum Spanning Tree (MST)

Connect ALL nodes with minimum total edge weight using exactly n-1 edges.

#### Two Algorithms

```
Kruskal's: sort edges, add cheapest non-cycle edge → uses DSU
Prim's:    grow tree from one node, always add cheapest connecting edge → uses PQ
```

---

#### Kruskal's Algorithm

```
1. Sort ALL edges by weight
2. For each edge: if endpoints NOT connected → add to MST
3. Stop after n-1 edges
```

```java
public int kruskalMST(int n, int[][] edges) {
    // edges[i] = [u, v, weight]
    DSU dsu = new DSU(n);
    Arrays.sort(edges, (a, b) -> a[2] - b[2]);  // sort by weight

    int totalWeight = 0, edgesUsed = 0;
    for (int[] edge : edges) {
        if (dsu.union(edge[0], edge[1])) {
            totalWeight += edge[2];
            if (++edgesUsed == n - 1) break;
        }
    }
    return totalWeight;
}
```

#### Prim's Algorithm

```
1. Start from any node
2. Always add cheapest edge connecting tree to non-tree node
3. Repeat until all nodes in tree
```

```java
public int primMST(int n, List<List<int[]>> adj) {
    boolean[] inMST = new boolean[n];
    PriorityQueue<int[]> pq = new PriorityQueue<>((a,b) -> a[0]-b[0]);
    pq.add(new int[]{0, 0});
    int totalWeight = 0;

    while (!pq.isEmpty()) {
        int[] curr = pq.poll();
        int weight = curr[0], node = curr[1];
        if (inMST[node]) continue;
        inMST[node] = true;
        totalWeight += weight;
        for (int[] edge : adj.get(node))
            if (!inMST[edge[0]]) pq.add(new int[]{edge[1], edge[0]});
    }
    return totalWeight;
}
```

#### LeetCode — Minimum Cost to Connect All Points 🟡
> [LeetCode #1584](https://leetcode.com/problems/min-cost-to-connect-all-points/)

```
Connect all 2D points. Cost = Manhattan distance. Find minimum total cost.
= Find MST where edge weight = |x1-x2| + |y1-y2|.
```

```java
class Solution {
    public int minCostConnectPoints(int[][] points) {
        int n = points.length;
        boolean[] inMST = new boolean[n];
        int[] minDist = new int[n];
        Arrays.fill(minDist, Integer.MAX_VALUE);
        minDist[0] = 0;

        PriorityQueue<int[]> pq = new PriorityQueue<>((a,b) -> a[0]-b[0]);
        pq.add(new int[]{0, 0});
        int totalCost = 0;

        while (!pq.isEmpty()) {
            int[] curr = pq.poll();
            int cost = curr[0], u = curr[1];
            if (inMST[u]) continue;
            inMST[u] = true;
            totalCost += cost;
            for (int v = 0; v < n; v++) {
                if (!inMST[v]) {
                    int dist = Math.abs(points[u][0]-points[v][0])
                             + Math.abs(points[u][1]-points[v][1]);
                    if (dist < minDist[v]) {
                        minDist[v] = dist;
                        pq.add(new int[]{dist, v});
                    }
                }
            }
        }
        return totalCost;
    }
}
```

#### Kruskal's vs Prim's

| | Kruskal's | Prim's |
|---|---|---|
| **Approach** | Sort edges, skip cycles | Grow tree greedily |
| **Data structure** | DSU | Priority Queue |
| **Better for** | Sparse graphs | Dense graphs |
| **Time** | O(E log E) | O((V+E) log V) |

---

### 4. Tarjan's SCC (Strongly Connected Components) 🔴

Find all groups where every node can reach every other node in a directed graph.

#### Key Concepts

```
disc[node] = discovery timestamp (when DFS first visited)
low[node]  = lowest disc[] reachable from this subtree
             (via tree edges AND back edges)

SCC root: node where low[node] == disc[node]
  → nothing in subtree reaches further back → complete SCC ✅
```

#### ❓ Why onStack[] Not visited[]?

```
When visiting an already-seen neighbour:
  onStack=true  → back edge (part of current path) → update low[] ✅
  onStack=false → cross edge (part of finished SCC) → skip ✅

Without onStack check: we'd incorrectly merge separate SCCs.
```

#### Solution

```java
class TarjanSCC {
    int[] disc, low;
    boolean[] onStack;
    Stack<Integer> stack;
    List<List<Integer>> sccs;
    int timer;

    public List<List<Integer>> findSCCs(int n, List<List<Integer>> adj) {
        disc = new int[n]; low = new int[n];
        onStack = new boolean[n];
        stack = new Stack<>();
        sccs = new ArrayList<>();
        Arrays.fill(disc, -1);
        timer = 0;

        for (int i = 0; i < n; i++)
            if (disc[i] == -1) dfs(i, adj);

        return sccs;
    }

    void dfs(int node, List<List<Integer>> adj) {
        disc[node] = low[node] = timer++;
        stack.push(node);
        onStack[node] = true;

        for (int neighbour : adj.get(node)) {
            if (disc[neighbour] == -1) {
                dfs(neighbour, adj);
                low[node] = Math.min(low[node], low[neighbour]);
            } else if (onStack[neighbour]) {
                low[node] = Math.min(low[node], disc[neighbour]);
            }
        }

        // SCC root found
        if (low[node] == disc[node]) {
            List<Integer> scc = new ArrayList<>();
            while (true) {
                int w = stack.pop();
                onStack[w] = false;
                scc.add(w);
                if (w == node) break;
            }
            sccs.add(scc);
        }
    }
}
```

#### Trace

```
Graph: 0→1→2→0, 2→3→4→3

disc: [1,2,3,4,5]
low:  [1,1,1,4,4]

low[3]==disc[3]==4 → SCC root → pop {4,3} ✅
low[0]==disc[0]==1 → SCC root → pop {2,1,0} ✅

SCCs: {3,4} and {0,1,2} ✅
```

#### 4-Step Breakdown

| Step | Answer |
|---|---|
| **State** | `disc[node]`, `low[node]`, `onStack[node]` |
| **Recurrence** | `low[node] = min(low[node], low[child])` or `min(low[node], disc[backEdge])` |
| **Base** | `disc[node] == -1` → unvisited |
| **Answer** | When `low[node] == disc[node]` → pop stack → new SCC |

---

## 📊 Phase 5 — Pattern Summary

| Algorithm | Use When | Key Structure |
|---|---|---|
| Topological Sort (Kahn's) | Order nodes in DAG | in-degree + Queue |
| Topological Sort (DFS) | Order nodes in DAG | post-order Stack |
| Union-Find (DSU) | Dynamic connectivity, cycle detection | parent[] + rank[] |
| Kruskal's MST | Minimum spanning tree, sparse graph | DSU + sorted edges |
| Prim's MST | Minimum spanning tree, dense graph | Priority Queue |
| Tarjan's SCC | Find strongly connected components | disc[] + low[] + Stack |

---

## ✅ Phase 5 Completion Checklist

- [x] Topological Sort — Kahn's (BFS) + DFS-based
- [x] Course Schedule II (#210)
- [x] Union-Find (DSU) — path compression + union by rank
- [x] Number of Provinces (#547)
- [x] MST — Kruskal's (DSU) + Prim's (PQ)
- [x] Minimum Cost to Connect All Points (#1584)
- [x] Tarjan's SCC — disc[], low[], onStack[]

---

> ## 🎉 Graph Study Guide Complete!
> All 5 phases done. Push to GitHub!

---

────────────────────

The entire Graph study guide is done! 🎉

✅ Phase 1 — Foundations
✅ Phase 2 — Core Traversals (BFS, DFS, Cycles, Bipartite)
✅ Phase 3 — Grid Graphs
✅ Phase 4 — Shortest Paths
✅ Phase 5 — Advanced
