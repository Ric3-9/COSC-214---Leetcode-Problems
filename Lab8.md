### Section 1.1 — Confirmed Edge List

From the graph diagram (note: edge c is a self-loop on node V):

| Edge Label | Connects (Node — Node) |
| :--- | :--- |
| a | U — V |
| b | V — Z |
| c | V — V (self-loop) |
| d | W — Z |
| e | X — Z |
| f | W — X |
| g | U — W |
| h | W — Y |
| j | U — Y |

---

### Section 1.2 — Adjacency List

| Node | Neighbors | Degree |
| :--- | :--- | :--- |
| U | [V, W, Y] | 3 |
| V | [U, V, Z] (or [U, V, V, Z] if counting self-loop twice) | 3 (or 4) |
| W | [U, X, Y, Z] | 4 |
| X | [W, Z] | 2 |
| Y | [U, W] | 2 |
| Z | [V, W, X] | 3 |

Note: In standard graph theory, a self-loop contributes 2 to a vertex's degree, while a simple adjacency list implementation adding V once results in a list size of 3.

#### Java Implementation (buildGraphUVWXYZ)

```java
public static Map<String, List<String>> buildGraphUVWXYZ() {
    Map<String, List<String>> graph = new HashMap<>();
    for (String node : new String[]{"U","V","W","X","Y","Z"}) {
        graph.put(node, new ArrayList<>());
    }
    // Confirmed edges:
    graph.get("U").add("V"); graph.get("V").add("U"); // a
    graph.get("V").add("Z"); graph.get("Z").add("V"); // b
    graph.get("V").add("V");                          // c (self-loop)
    graph.get("W").add("Z"); graph.get("Z").add("W"); // d
    graph.get("X").add("Z"); graph.get("Z").add("X"); // e
    graph.get("W").add("X"); graph.get("X").add("W"); // f
    graph.get("U").add("W"); graph.get("W").add("U"); // g
    graph.get("W").add("Y"); graph.get("Y").add("W"); // h
    graph.get("U").add("Y"); graph.get("Y").add("U"); // j
    
    return graph;
}
```

#### Reflection 1.2
The space complexity of an adjacency list is O(V + E), because it stores one list reference for each of the V vertices and a total of 2E neighbor entries across all lists. Each edge appears twice in an undirected adjacency list because the relationship is bidirectional—if u is connected to v, then v is also connected to u, so we must be able to traverse the edge starting from either endpoint.

---

### Section 1.3 — Adjacency Matrix

(Note: For the self-loop c at V(1), matrix[1][1] is set to 1. If self-loops are excluded per the definition note, set matrix[1][1] to 0.)

|       | U (0) | V (1) | W (2) | X (3) | Y (4) | Z (5) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| U (0) | 0     | 1     | 1     | 0     | 1     | 0     |
| V (1) | 1     |1(or 0)| 0     | 0     | 0     | 1     |
| W (2) | 1     | 0     | 0     | 1     | 1     | 1     |
| X (3) | 0     | 0     | 1     | 0     | 0     | 1     |
| Y (4) | 1     | 0     | 1     | 0     | 0     | 0     |
| Z (5) | 0     | 1     | 1     | 1     | 0     | 0     |

```java
public static int[][] buildMatrix() {
    // Nodes: U=0, V=1, W=2, X=3, Y=4, Z=5
    int n = 6;
    int[][] matrix = new int[n][n];
    // Confirmed edges:
    matrix[0][1] = 1; matrix[1][0] = 1; // U-V (a)
    matrix[1][5] = 1; matrix[5][1] = 1; // V-Z (b)
    matrix[1][1] = 1;                   // V-V (c - self-loop)
    matrix[2][5] = 1; matrix[5][2] = 1; // W-Z (d)
    matrix[3][5] = 1; matrix[5][3] = 1; // X-Z (e)
    matrix[2][3] = 1; matrix[3][2] = 1; // W-X (f)
    matrix[0][2] = 1; matrix[2][0] = 1; // U-W (g)
    matrix[2][4] = 1; matrix[4][2] = 1; // W-Y (h)
    matrix[0][4] = 1; matrix[4][0] = 1; // U-Y (j)
    
    return matrix;
}
```
#### Reflection 1.3
For 6 nodes, the matrix has 6 x 6 = 36 cells. Out of those 36 cells, 17 cells are non-zero (16 for the 8 standard edges plus 1 for the self-loop; or 16 if excluding the self-loop). Because more than half the matrix is filled with wasted 0s, this shows that an adjacency list is much more memory-efficient than a matrix when dealing with sparse graphs where E is much smaller than V^2.

---

### Section 1.4 — List vs. Matrix Comparison

| Operation | Adjacency List | Adjacency Matrix |
| :--- | :--- | :--- |
| Space | O(V + E) | O(V^2) |
| Is there an edge between u and v? | O(deg(u)) (or O(V) worst-case) | O(1) |
| List all neighbors of u | O(deg(u)) | O(V) |
| Visit every vertex and edge (full traversal) | O(V + E) | O(V^2) |

#### Reflection 1.4
"For a graph with V vertices and E edges, checking one edge costs O(deg(u)) (or O(V)) on the list and O(1) on the matrix; listing a vertex's neighbors costs O(deg(u)) on the list and O(V) on the matrix."

For a sparse graph, an adjacency list is preferable because it uses O(V + E) space instead of wasting O(V^2) memory on empty cells, and iterating over a node's neighbors only takes time proportional to its actual degree rather than scanning all V vertices.

---

### Section 1.5 — Adjacency List with Integer Nodes

#### Hand Trace
edges = { {0,1}, {0,2}, {1,3}, {2,3}, {4,5} }, n = 6

| Node | Neighbors | Degree |
| :--- | :--- | :--- |
| 0 | [1, 2] | 2 |
| 1 | [0, 3] | 2 |
| 2 | [0, 3] | 2 |
| 3 | [1, 2] | 2 |
| 4 | [5] | 1 |
| 5 | [4] | 1 |

#### buildGraph Implementation

```java
public static Map<Integer, List<Integer>> buildGraph(int[][] edges) {
    Map<Integer, List<Integer>> graph = new HashMap<>();
    for (int[] edge : edges) {
        int u = edge[0];
        int v = edge[1];
        graph.putIfAbsent(u, new ArrayList<>());
        graph.putIfAbsent(v, new ArrayList<>());
        graph.get(u).add(v);
        graph.get(v).add(u);
    }
    return graph;
}
```

#### Knowledge Check
1. Why use putIfAbsent instead of put?
   Using put would overwrite an existing node's neighbor list with a brand-new empty list every time that node appears in another edge, erasing previously added neighbors.
2. What exception would graph.get(node).add(x) throw if the node was never inserted?
   It would throw a NullPointerException because graph.get(node) returns null when the key is missing from the map.
3. Why can't getOrDefault(node, new ArrayList<>()) replace putIfAbsent in the build step?
   getOrDefault returns a temporary list without actually inserting it into the map, so adding x to that returned list leaves the graph map unchanged and the edge is lost.

---

## Part 2 — BFS Traversal

### Section 2.2 — Prediction Exercise

Graph: 1 --- 2 --- 3 with 4 attached to 2.

1. Starting from node 1, in what order would BFS visit the nodes?
   1, 2, 3, 4 (or 1, 2, 4, 3 depending on neighbor insertion order).
2. Compute the degree of every node. Which has the highest degree?
   - Node 1: degree 1
   - Node 2: degree 3 (highest degree)
   - Node 3: degree 1
   - Node 4: degree 1
3. Starting from node 3 instead, in what order would BFS visit the nodes? Is the order different from question 1? Why?
   3, 2, 1, 4 (or 3, 2, 4, 1). Yes, the order is different because BFS explores nodes in increasing order of distance from the chosen starting vertex—node 3 is now at distance 0, and node 1 moves to distance 2.

---

### Section 2.3 — Trace Exercise

#### Trace 1: Graph 1 - 2 - 3 with 4 attached to 2 (BFS from node 1)

| Step | Dequeue | Neighbors Enqueued | Queue After Step |
| :--- | :---: | :---: | :---: |
| Init | — | — | [1] |
| 1 | 1 | 2 | [2] |
| 2 | 2 | 3, 4 | [3, 4] |
| 3 | 3 | (none) | [4] |
| 4 | 4 | (none) | [] |

- Traversal order: 1 2 3 4

#### Trace 2: Section 1.5 Graph (edges = {{0,1},{0,2},{1,3},{2,3},{4,5}}, BFS from node 0)

| Step | Dequeue | Neighbors Enqueued | Queue After Step |
| :--- | :---: | :---: | :---: |
| Init | — | — | [0] |
| 1 | 0 | 1, 2 | [1, 2] |
| 2 | 1 | 3 | [2, 3] |
| 3 | 2 | (none — 3 is already visited) | [3] |
| 4 | 3 | (none) | [] |

- Traversal order: 0 1 2 3
- Unvisited nodes: Nodes 4 and 5 are never visited because they form a disconnected component with no path connecting them to node 0.

---

### Section 2.4 — BFS Implementation

```java
public static void bfs(Map<Integer, List<Integer>> graph, int start) {
    if (!graph.containsKey(start)) return;
    Set<Integer> visited = new HashSet<>();
    Queue<Integer> queue = new LinkedList<>();
    visited.add(start);
    queue.add(start);
    while (!queue.isEmpty()) {
        int current = queue.poll();
        System.out.print(current + " ");
        for (int neighbor : graph.getOrDefault(current, new ArrayList<>())) {
            if (!visited.contains(neighbor)) {
                visited.add(neighbor);
                queue.add(neighbor);
            }
        }
    }
}
```

---

### Section 2.5 — Debugging Exercise

- Bug 1: Because there is no visited set tracking discovered nodes, the algorithm enters an infinite loop on any graph with a cycle, endlessly re-enqueuing and re-visiting the same nodes.
- Bug 2: graph.get(current) throws a NullPointerException if start (or current) is not present as a key in graph (for example, an isolated node with 0 edges that was never added to the map).

#### Corrected Version

```java
if (!graph.containsKey(start)) return;
Set<Integer> visited = new HashSet<>();
visited.add(start);
queue.add(start);

while (!queue.isEmpty()) {
    int current = queue.poll();
    for (int neighbor : graph.getOrDefault(current, new ArrayList<>())) {
        if (!visited.contains(neighbor)) {
            visited.add(neighbor);
            queue.add(neighbor);
        }
    }
}
```

---

### Section 2.6 — BFS on an Adjacency Matrix

To use an adjacency matrix, replace the enhanced for loop with an index loop from 0 to V - 1 checking for 1s in the current node's row:

```java
for (int neighbor = 0; neighbor < matrix.length; neighbor++) {
    if (matrix[current][neighbor] == 1 && !visited.contains(neighbor)) {
        visited.add(neighbor);
        queue.add(neighbor);
    }
}
```

| Representation | How BFS Finds Neighbors of current | Total BFS Time |
| :--- | :--- | :--- |
| Adjacency List | Iterates directly over graph.get(current) (only actual neighbors) | O(V + E) |
| Adjacency Matrix | Loops through all V columns in row current checking matrix[current][col] == 1 | O(V^2) |

---

### Section 2.7 — Complexity & Reflection

| Metric | Value | Explanation |
| :--- | :---: | :--- |
| Time | O(V + E) | Every reachable vertex is enqueued and dequeued at most once (O(V)), and every edge is examined at most twice when scanning neighbor lists (O(E)). |
| Space | O(V) | Both the visited set and the queue hold at most V vertices at any point during execution. |

#### Reflection 2.7
BFS marks nodes as visited upon enqueuing so that other nodes at the same level do not add the same shared neighbor to the queue multiple times before it gets popped. If you wait to mark nodes on dequeue instead, duplicate copies of the same vertex will flood the queue, wasting memory and causing redundant work (and in dense graphs, degrading runtime exponentially).

---

## Coding Quiz

### Question 1 — Adjacency Matrix (buildMatrix & degree)

```java
public static int[][] buildMatrix(int[][] edges, int n) {
    int[][] matrix = new int[n][n];
    for (int[] e : edges) {
        matrix[e[0]][e[1]] = 1;
        matrix[e[1]][e[0]] = 1;
    }
    return matrix;
}

public static int degree(int[][] matrix, int node) {
    int count = 0;
    for (int j = 0; j < matrix.length; j++) {
        count += matrix[node][j];
    }
    return count;
}
```

- Running time of degree: O(V), because it scans all V entries across node's row. (An adjacency list computes degree in O(1) using list.size().)

---

### Question 2 — Adjacency List (matrixToList)

```java
public static Map<Integer, List<Integer>> matrixToList(int[][] matrix) {
    Map<Integer, List<Integer>> graph = new HashMap<>();
    for (int i = 0; i < matrix.length; i++) {
        graph.put(i, new ArrayList<>());
        for (int j = 0; j < matrix.length; j++) {
            if (matrix[i][j] == 1) {
                graph.get(i).add(j);
            }
        }
    }
    return graph;
}
```

- Running time of matrixToList: O(V^2). It cannot be faster than O(V^2) because an adjacency matrix has V x V cells and no index of where the 1s are located, so every cell must be inspected even if the graph has zero edges.

public static void bfs(Map<Integer, List<Integer>> graph, int start) {
    if (!graph.containsKey(start)) return;
    Set<Integer> visited = new HashSet<>();
    Queue<Integer> queue = new LinkedList<>();
    visited.add(start);
    queue.add(start);
    while (!queue.isEmpty()) {
        int current = queue.poll();
        System.out.print(current + " ");
        for (int neighbor : graph.getOrDefault(current, new ArrayList<>())) {
            if (!visited.contains(neighbor)) {
                visited.add(neighbor);
                queue.add(neighbor);
            }
        }
    }
}
```

---

### Section 2.5 — Debugging Exercise

* **Bug 1:** Because there is no `visited` set tracking discovered nodes, the algorithm enters an **infinite loop** on any graph with a cycle, endlessly re-enqueuing and re-visiting the same nodes.
* **Bug 2:** `graph.get(current)` throws a **`NullPointerException`** if `start` (or `current`) is not present as a key in `graph` (for example, an isolated node with 0 edges that was never added to the map).

#### Corrected Version

```java
if (!graph.containsKey(start)) return;
Set<Integer> visited = new HashSet<>();
visited.add(start);
queue.add(start);

while (!queue.isEmpty()) {
    int current = queue.poll();
    for (int neighbor : graph.getOrDefault(current, new ArrayList<>())) {
        if (!visited.contains(neighbor)) {
            visited.add(neighbor);
            queue.add(neighbor);
        }
    }
}
```

---

### Section 2.6 — BFS on an Adjacency Matrix

To use an adjacency matrix, replace the enhanced `for` loop with an index loop from `0` to `V - 1` checking for `1`s in the current node's row:

```java
for (int neighbor = 0; neighbor < matrix.length; neighbor++) {
    if (matrix[current][neighbor] == 1 && !visited.contains(neighbor)) {
        visited.add(neighbor);
        queue.add(neighbor);
    }
}
```

| Representation | How BFS Finds Neighbors of `current` | Total BFS Time |
| :--- | :--- | :--- |
| **Adjacency List** | Iterates directly over `graph.get(current)` (only actual neighbors) | **$O(V + E)$** |
| **Adjacency Matrix** | Loops through all $V$ columns in row `current` checking `matrix[current][col] == 1` | **$O(V^2)$** |

---

### Section 2.7 — Complexity & Reflection

| Metric | Value | Explanation |
| :--- | :---: | :--- |
| **Time** | **$O(V + E)$** | Every reachable vertex is enqueued and dequeued at most once ($O(V)$), and every edge is examined at most twice when scanning neighbor lists ($O(E)$). |
| **Space** | **$O(V)$** | Both the `visited` set and the `queue` hold at most $V$ vertices at any point during execution. |

#### Reflection 2.7
BFS marks nodes as `visited` upon **enqueuing** so that other nodes at the same level do not add the same shared neighbor to the queue multiple times before it gets popped. If you wait to mark nodes on dequeue instead, duplicate copies of the same vertex will flood the queue, wasting memory and causing redundant work (and in dense graphs, degrading runtime exponentially).

---

## Coding Quiz

### Question 1 — Adjacency Matrix (`buildMatrix` & `degree`)

```java
public static int[][] buildMatrix(int[][] edges, int n) {
    int[][] matrix = new int[n][n];
    for (int[] e : edges) {
        matrix[e[0]][e[1]] = 1;
        matrix[e[1]][e[0]] = 1;
    }
    return matrix;
}

public static int degree(int[][] matrix, int node) {
    int count = 0;
    for (int j = 0; j < matrix.length; j++) {
        count += matrix[node][j];
    }
    return count;
}
```

* **Running time of `degree`:** **$O(V)$**, because it scans all $V$ entries across `node`'s row. (An adjacency list computes degree in $O(1)$ using `list.size()`.)

---

### Question 2 — Adjacency List (`matrixToList`)

```java
public static Map<Integer, List<Integer>> matrixToList(int[][] matrix) {
    Map<Integer, List<Integer>> graph = new HashMap<>();
    for (int i = 0; i < matrix.length; i++) {
        graph.put(i, new ArrayList<>());
        for (int j = 0; j < matrix.length; j++) {
            if (matrix[i][j] == 1) {
                graph.get(i).add(j);
            }
        }
    }
    return graph;
}
```

* **Running time of `matrixToList`:** **$O(V^2)$**. It cannot be faster than $O(V^2)$ because an adjacency matrix has $V \times V$ cells and no index of where the `1`s are located, so every cell must be inspected even if the graph has zero edges.
