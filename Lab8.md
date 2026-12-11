## Section 1.1 — Edge List

| Edge | Connects |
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

## Section 1.2 — Adjacency List

| Node | Neighbors | Degree |
| :--- | :--- | :--- |
| U | [V, W, Y] | 3 |
| V | [U, V, Z] (or [U, V, V, Z]) | 3 (or 4) |
| W | [U, X, Y, Z] | 4 |
| X | [W, Z] | 2 |
| Y | [U, W] | 2 |
| Z | [V, W, X] | 3 |

Note: A self-loop adds 2 to a vertex's degree in standard graph theory, or 1 to the list size if added once.

```java
public static Map<String, List<String>> buildGraphUVWXYZ() {
    Map<String, List<String>> graph = new HashMap<>();
    for (String node : new String[]{"U","V","W","X","Y","Z"}) {
        graph.put(node, new ArrayList<>());
    }
    graph.get("U").add("V"); graph.get("V").add("U"); // a
    graph.get("V").add("Z"); graph.get("Z").add("V"); // b
    graph.get("V").add("V");                          // c
    graph.get("W").add("Z"); graph.get("Z").add("W"); // d
    graph.get("X").add("Z"); graph.get("Z").add("X"); // e
    graph.get("W").add("X"); graph.get("X").add("W"); // f
    graph.get("U").add("W"); graph.get("W").add("U"); // g
    graph.get("W").add("Y"); graph.get("Y").add("W"); // h
    graph.get("U").add("Y"); graph.get("Y").add("U"); // j
    return graph;
}
```

Reflection: Space complexity is O(V + E) because we store V lists and 2E total neighbor entries. Each edge appears twice because undirected edges work in both directions.

## Section 1.3 — Adjacency Matrix

| | U (0) | V (1) | W (2) | X (3) | Y (4) | Z (5) |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| U (0) | 0 | 1 | 1 | 0 | 1 | 0 |
| V (1) | 1 | 1 (or 0) | 0 | 0 | 0 | 1 |
| W (2) | 1 | 0 | 0 | 1 | 1 | 1 |
| X (3) | 0 | 0 | 1 | 0 | 0 | 1 |
| Y (4) | 1 | 0 | 1 | 0 | 0 | 0 |
| Z (5) | 0 | 1 | 1 | 1 | 0 | 0 |

```java
public static int[][] buildMatrix() {
    int n = 6;
    int[][] matrix = new int[n][n];
    matrix[0][1] = 1; matrix[1][0] = 1; // U-V
    matrix[1][5] = 1; matrix[5][1] = 1; // V-Z
    matrix[1][1] = 1;                   // V-V
    matrix[2][5] = 1; matrix[5][2] = 1; // W-Z
    matrix[3][5] = 1; matrix[5][3] = 1; // X-Z
    matrix[2][3] = 1; matrix[3][2] = 1; // W-X
    matrix[0][2] = 1; matrix[2][0] = 1; // U-W
    matrix[2][4] = 1; matrix[4][2] = 1; // W-Y
    matrix[0][4] = 1; matrix[4][0] = 1; // U-Y
    return matrix;
}
```

Reflection 1.3: The matrix has 36 cells total and 17 non-zero cells (16 without the self-loop). Because most cells are empty 0s, an adjacency list saves memory on sparse graphs.

## Section 1.4 — List vs. Matrix Comparison

| Operation | Adjacency List | Adjacency Matrix |
| :--- | :--- | :--- |
| Space | O(V + E) | O(V^2) |
| Check edge (u, v) | O(deg(u)) | O(1) |
| List neighbors of u | O(deg(u)) | O(V) |
| Full traversal | O(V + E) | O(V^2) |

Reflection: Checking one edge costs O(deg(u)) on the list and O(1) on the matrix; listing neighbors costs O(deg(u)) on the list and O(V) on the matrix. Choose an adjacency list for sparse graphs because it avoids wasting O(V^2) space on empty cells.

## Section 1.5 — Integer Nodes

| Node | Neighbors | Degree |
| :--- | :--- | :--- |
| 0 | [1, 2] | 2 |
| 1 | [0, 3] | 2 |
| 2 | [0, 3] | 2 |
| 3 | [1, 2] | 2 |
| 4 | [5] | 1 |
| 5 | [4] | 1 |

```java
public static Map<Integer, List<Integer>> buildGraph(int[][] edges) {
    Map<Integer, List<Integer>> graph = new HashMap<>();
    for (int[] edge : edges) {
        int u = edge[0], v = edge[1];
        graph.putIfAbsent(u, new ArrayList<>());
        graph.putIfAbsent(v, new ArrayList<>());
        graph.get(u).add(v);
        graph.get(v).add(u);
    }
    return graph;
}
```

Knowledge Check:
1. putIfAbsent avoids overwriting a node's existing neighbor list with a new empty list.
2. Calling graph.get(node).add(x) on a missing node throws a NullPointerException.
3. getOrDefault returns a temporary list without saving it into the map, so added edges are lost.

## Section 2.2 — Prediction Exercise

1. Starting from 1: 1, 2, 3, 4
2. Degrees: Node 1 = 1, Node 2 = 3 (highest), Node 3 = 1, Node 4 = 1
3. Starting from 3: 3, 2, 1, 4. It differs because BFS visits nodes in order of distance from the starting node.

## Section 2.3 — Trace Exercise

Trace 1 (BFS from node 1):

| Step | Dequeue | Enqueued | Queue |
| :--- | :---: | :---: | :---: |
| Init | — | — | [1] |
| 1 | 1 | 2 | [2] |
| 2 | 2 | 3, 4 | [3, 4] |
| 3 | 3 | none | [4] |
| 4 | 4 | none | [] |

Order: 1 2 3 4

Trace 2 (BFS from node 0 on Section 1.5 graph):

| Step | Dequeue | Enqueued | Queue |
| :--- | :---: | :---: | :---: |
| Init | — | — | [0] |
| 1 | 0 | 1, 2 | [1, 2] |
| 2 | 1 | 3 | [2, 3] |
| 3 | 2 | none | [3] |
| 4 | 3 | none | [] |

Order: 0 1 2 3. Nodes 4 and 5 are never visited because they are disconnected from node 0.

## Section 2.4 — BFS Implementation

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

## Section 2.5 — Debugging Exercise

- Bug 1: Missing a visited set causes an infinite loop on graphs with cycles.
- Bug 2: graph.get(current) throws a NullPointerException if a node has no edges and is not in the map.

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

## Section 2.6 — BFS on an Adjacency Matrix

```java
for (int neighbor = 0; neighbor < matrix.length; neighbor++) {
    if (matrix[current][neighbor] == 1 && !visited.contains(neighbor)) {
        visited.add(neighbor);
        queue.add(neighbor);
    }
}
```

| Representation | Neighbor Lookup | Total Time |
| :--- | :--- | :--- |
| Adjacency List | Iterates only actual neighbors | O(V + E) |
| Adjacency Matrix | Scans all V columns in row | O(V^2) |

## Section 2.7 — Complexity & Reflection

| Metric | Value | Explanation |
| :--- | :---: | :--- |
| Time | O(V + E) | Each node is queued once; each edge is checked at most twice. |
| Space | O(V) | The visited set and queue hold at most V nodes. |

Reflection 2.7: Marking nodes visited upon enqueuing prevents duplicate entries in the queue. Marking on dequeue lets multiple neighbors enqueue the same node before it is processed, wasting memory and time.

## Coding Quiz

Question 1:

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

Runtime of degree: O(V), because it scans an entire row of length V.

Question 2:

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

Runtime of matrixToList: O(V^2), because every cell in the V x V matrix must be checked.
