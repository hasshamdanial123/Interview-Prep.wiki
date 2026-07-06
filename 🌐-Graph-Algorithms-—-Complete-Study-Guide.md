
        return clone;
    }
}

────────────────────

5. Cycle Detection

Undirected Graph — Parent Tracking

Cycle found when: visited neighbour ≠ parent
(Parent = node we came FROM — normal to see it, ignore)

boolean hasCycle(int n, List<List<Integer>> adj) {
    boolean[] visited = new boolean[n];
    for (int i = 0; i < n; i++)
        if (!visited[i])
            if (dfs(i, -1, visited, adj)) return true;
    return false;
}

boolean dfs(int node, int parent, boolean[] visited,
            List<List<Integer>> adj) {
    visited[node] = true;
    for (int neighbour : adj.get(node)) {
        if (!visited[neighbour]) {
            if (dfs(neighbour, node, visited, adj)) return true;
        } else if (neighbour != parent) return true;  // CYCLE ✅
    }
    return false;
}

Directed Graph — 3-Color Marking

WHITE (0) = never visited
GRAY  (1) = currently on DFS path right now
BLACK (2) = fully explored, safe

GRAY node reached = looped back to current path = CYCLE ✅
BLACK node reached = already proven safe, skip ✅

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

❓ Why Different Algorithms?

┌────────────┬──────────────────┬───────────────────┐
│            │ Undirected       │ Directed          │
├────────────┼──────────────────┼───────────────────┤
│ Track      │ parent node      │ 3-color           │
├────────────┼──────────────────┼───────────────────┤
│ Cycle when │ visited ≠ parent │ reach GRAY node   │
├────────────┼──────────────────┼───────────────────┤
│ Why        │ edges are mutual │ edges are one-way │
└────────────┴──────────────────┴───────────────────┘

LeetCode Application — Course Schedule 🟡

LeetCode #207

Can you finish all courses without circular prerequisites?
= Does directed prerequisite graph have NO cycle?

return !hasCycle(numCourses, adj)

────────────────────

6. Bipartite Checking 🟡

LeetCode #785

Can all nodes be split into two groups where no edge connects same-group nodes?

Key Insight — 2-Coloring

Color every node RED or BLUE.
Neighbours must have OPPOSITE colors.
Conflict = not bipartite.

Odd-length cycle = always NOT bipartite.

4-Step Breakdown

┌────────────┬─────────────────────────────────────────────────┐
│ Step       │ Answer                                          │
├────────────┼─────────────────────────────────────────────────┤
│ State      │ color[node] = 1 (RED), -1 (BLUE), 0 (uncolored) │
├────────────┼─────────────────────────────────────────────────┤
│ Recurrence │ color[neighbour] = -color[node]                 │
├────────────┼─────────────────────────────────────────────────┤
│ Base       │ First node of each component = RED              │
├────────────┼─────────────────────────────────────────────────┤
│ Answer     │ No conflict found → true                        │
└────────────┴─────────────────────────────────────────────────┘

Solution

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

────────────────────

7. Connected Components

Count how many disconnected groups exist in the graph.

Key Insight

Each new BFS/DFS from an unvisited node = one new component. ✅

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

────────────────────

📊 Phase 2 Pattern Summary

┌──────────────────────┬────────────────────┬────────────────────────────────────┐
│ Problem              │ Algorithm          │ Key Idea                           │
├──────────────────────┼────────────────────┼────────────────────────────────────┤
│ Number of Islands    │ BFS                │ Count components in grid           │
├──────────────────────┼────────────────────┼────────────────────────────────────┤
│ Rotting Oranges      │ Multi-source BFS   │ All sources at once, level=minute  │
├──────────────────────┼────────────────────┼────────────────────────────────────┤
│ Word Ladder          │ Implicit graph BFS │ Build edges on the fly, Set lookup │
├──────────────────────┼────────────────────┼────────────────────────────────────┤
│ Clone Graph          │ DFS + HashMap      │ Save clone before exploring        │
├──────────────────────┼────────────────────┼────────────────────────────────────┤
│ Cycle (undirected)   │ DFS                │ Track parent                       │
├──────────────────────┼────────────────────┼────────────────────────────────────┤
│ Cycle (directed)     │ DFS 3-color        │ GRAY=cycle, BLACK=safe             │
├──────────────────────┼────────────────────┼────────────────────────────────────┤
│ Bipartite            │ BFS 2-color        │ Conflict = not bipartite           │
├──────────────────────┼────────────────────┼────────────────────────────────────┤
│ Connected Components │ BFS/DFS            │ Count fresh starts                 │
└──────────────────────┴────────────────────┴────────────────────────────────────┘

BFS vs DFS Quick Reference

BFS ✅:                    DFS ✅: Shortest path              Cycle detection Level-by-level             Topological sort Multi-source spread        Explore all paths Closest nodes first        Tree traversals

────────────────────

✅ Phase 1-2 Completion Checklist

✓ Graph types and representations
✓ Adjacency list building
✓ BFS template + distance tracking
✓ Multi-source BFS (Rotting Oranges)
✓ Implicit graph BFS (Word Ladder)
✓ DFS template (recursive + iterative)
✓ Clone Graph (DFS + HashMap)
✓ Cycle detection — undirected (parent) + directed (3-color)
✓ Bipartite checking (2-coloring)
✓ Connected components

────────────────────
