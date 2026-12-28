# Data Structures in Go

<p align="left">
  <a href="#english">English</a> | <a href="#русский">Русский</a>
</p>

---

## English

A focused collection of fundamental and advanced data structures implemented in **Go 1.24**, with native generics, focused tests, and no third-party runtime dependencies.

### Repository map

| Package | Structure | Purpose |
|---|---|---|
| [`binary_heap`](binary_heap) | Binary heap | Keep the highest- or lowest-priority value at the root |
| [`linked_list`](linked_list) | Singly linked list | Store sequential nodes without contiguous memory |
| [`stack`](stack) | Fixed-capacity stack | Process values in Last-In, First-Out (LIFO) order |
| [`queue`](queue) | Circular bounded queue | Process values in First-In, First-Out (FIFO) order |
| [`hash_map`](hash_map) | Open-addressed hash table | Map comparable keys to values with configurable probing |
| [`swiss_table`](swiss_table) | Swiss-style hash table | Provide fast key lookup with control bytes and bucket splitting |
| [`graphs/bfs`](graphs/bfs) | Graph + breadth-first search | Explore levels and find shortest paths by edge count |
| [`graphs/dfs`](graphs/dfs) | Graph + depth-first search | Explore deeply and test reachability/path existence |
| [`graphs/dsu`](graphs/dsu) | Disjoint Set Union | Maintain dynamic connected components |
| [`graphs/floyd_warshal`](graphs/floyd_warshal) | Floyd-Warshall graph | Compute all-pairs shortest paths |
| [`trees/bfs`](trees/bfs) | Complete binary tree | Insert/search/delete in level order and traverse by levels |
| [`trees/dfs`](trees/dfs) | Binary tree | Search and traverse in pre-order, in-order, or post-order |

### Why these structures

- **Binary heap:** best when the next item must be selected by priority, not insertion age.
- **Linked list:** useful for frequent head/tail insertion or lightweight node-based sequences; it avoids shifting existing elements.
- **Stack:** models nested or backtracking work such as expressions, undo operations, DFS, and function-like call state.
- **Queue:** models waiting work such as tasks, requests, buffers, and level-by-level graph/tree traversal.
- **Hash table / Swiss table:** provide average-constant-time key lookup and mutation for dictionaries and caches.
- **BFS:** finds minimum-edge paths and processes graph/tree levels evenly.
- **DFS:** explores branches completely, checks reachability, and supports recursive tree traversals.
- **DSU:** efficiently tracks which elements belong to the same component as connections appear.
- **Floyd-Warshall:** computes every pair of shortest paths from a small to medium weighted graph.

### Big-O complexity by structure

Let `n` be the number of elements and `V`, `E` the number of graph vertices and edges.

| Structure / operation | Average / amortized time | Worst time | Extra space |
|---|---:|---:|---:|
| **Binary heap: build** | O(n) | O(n) | O(n) |
| Heap: peek | O(1) | O(1) | O(1) |
| Heap: push / pop | O(log n) | O(log n) | O(1) |
| Heap: len / is-empty | O(1) | O(1) | O(1) |
| **Singly linked list: prepend / append** | O(1) | O(1) | O(1) |
| Linked list: search / get / remove by value / remove last / insert at position | O(n) | O(n) | O(1) |
| Linked list: reverse / traverse / to-slice | O(n) | O(n) | O(1) reverse; O(n) to-slice |
| Linked list: len / is-empty | O(1) | O(1) | O(1) |
| **Stack: push / pop / size / is-empty / is-full** | O(1) | O(1) | O(1) |
| **Circular queue: enqueue / dequeue / peek / is-empty / is-full** | O(1) | O(1) | O(1) |
| **Open-addressed hash table: insert / search / delete** | O(1) | O(n) | O(n) |
| **Swiss table: get / put / delete** | O(1) | O(n) | O(n) |
| Swiss table: bucket growth/split | amortized O(1) per insertion | O(n) for a split/rehash event | O(n) |
| **Graph BFS: traverse / distances / shortest path** | O(V + E) | O(V + E) | O(V) |
| **Graph DFS: traverse / recursive traverse / has-path** | O(V + E) | O(V + E) | O(V) |
| **DSU: find / union / connected / size** | O(alpha(n))* | O(log n) | O(n) |
| DSU: components | O(1) | O(1) | O(1) |
| **Floyd-Warshall: shortest paths** | O(V^3) | O(V^3) | O(V^2) |
| Floyd-Warshall: distance / path lookup | O(1) / O(V) | O(1) / O(V) | O(V) |
| **BFS binary tree: insert / search / delete** | O(n) | O(n) | O(n) |
| BFS binary tree: traversals | O(n) | O(n) | O(n) |
| **DFS binary tree: search / traversals** | O(n) | O(n) | O(h) recursive; O(n) iterative |

\* `alpha(n)` is the inverse Ackermann function: effectively constant for practical input sizes.

### Hash table implementations

The [`hash_map`](hash_map) package is a fixed-size open-addressed table. It supports linear, quadratic, and double probing and uses tombstones for deletion. It does not rehash or resize automatically.

The [`swiss_table`](swiss_table) package uses 64-bit control words, 8-slot groups, quadratic probing between groups, tombstones, in-place bucket growth, extendible hashing, and bucket splitting. It is designed to reduce probe clustering and avoid rehashing the whole map when one bucket overflows.

### Graph representations

Both graph implementations use an adjacency list: `[][]int`, with each edge insertion maintaining bidirectional adjacency for undirected graphs.

- [`BFS`](graphs/bfs) provides traversal, minimum edge distances, and shortest unweighted paths.
- [`DFS`](graphs/dfs) provides iterative and recursive traversal plus reachability checks.
- [`DSU`](graphs/dsu) uses union by size and path compression.
- [`Floyd-Warshall`](graphs/floyd_warshal) accepts directed or undirected weighted edges and detects negative cycles.

### Binary tree variants

- [`trees/bfs`](trees/bfs) creates a complete binary tree, inserting the next node in the first available level-order slot. Deletion replaces the target with the last node and removes that node.
- [`trees/dfs`](trees/dfs) creates a binary tree from a level-formatted slice and provides iterative pre-order DFS plus recursive pre-order, in-order, and post-order traversals.

The two implementations represent different use cases: BFS is convenient for complete-tree storage and level access, while DFS is convenient for ordered traversal of a node hierarchy.

### Build and test

```bash
go test ./...
```

Run a package test:

```bash
go test -v ./binary_heap
go test -v ./graphs/bfs
go test -v ./swiss_table
```

### License

See [`LICENSE`](LICENSE).

---

## Русский

Подборка базовых и продвинутых структур данных, нативно реализованных на **Go 1.24**. Проект использует дженерики Go, содержит тесты и не требует сторонних runtime-зависимостей.

### Карта репозитория

| Пакет | Структура | Назначение |
|---|---|---|
| [`binary_heap`](binary_heap) | Бинарная куча | хранить элемент с максимальным или минимальным приоритетом в корне |
| [`linked_list`](linked_list) | Односвязный список | хранить последовательность узлов без непрерывной памяти |
| [`stack`](stack) | Стек с фиксированной ёмкостью | обрабатывать значения по принципу LIFO |
| [`queue`](queue) | Кольцевая ограниченная очередь | обрабатывать значения по принципу FIFO |
| [`hash_map`](hash_map) | Хеш-карта с открытой адресацией | сопоставлять сравнимые ключи и значения с выбором пробирования |
| [`swiss_table`](swiss_table) | Swiss-подобная хеш-карта | быстро искать ключи с control-байтами и расщеплением bucket'ов |
| [`graphs/bfs`](graphs/bfs) | Граф + обход BFS | обходить граф по уровням и находить кратчайшие пути по числу рёбер |
| [`graphs/dfs`](graphs/dfs) | Граф + обход DFS | углубляться по веткам и проверять достижимость |
| [`graphs/dsu`](graphs/dsu) | Система непересекающихся множеств | отслеживать динамические связные компоненты |
| [`graphs/floyd_warshal`](graphs/floyd_warshal) | Алгоритм Флойда-Уоршелла | находить кратчайшие пути между всеми парами вершин |
| [`trees/bfs`](trees/bfs) | Полное бинарное дерево | вставлять, искать и удалять узлы в уровне `BFS` |
| [`trees/dfs`](trees/dfs) | Бинарное дерево | искать и обходить дерево в прямом, центрированном и обратном порядке |

### Для чего нужны эти структуры

- **Бинарная куча:** когда следующий элемент выбирается по приоритету, а не по времени добавления.
- **Связный список:** удобен для частого добавления в начало/конец и узловых последовательностей без сдвига элементов.
- **Стек:** моделирует вложенную работу, откат операций, выражения и обходы с возвратом.
- **Очередь:** моделирует очереди задач, запросов, буферов и обходы графов/деревьев по уровням.
- **Хеш-карта / Swiss table:** обеспечивают в среднем константный поиск и изменение словарей и кэшей.
- **BFS:** находит пути с минимальным числом рёбер и равномерно обходит уровни.
- **DFS:** полностью исследует ветки и проверяет достижимость и рекурсивные обходы.
- **DSU:** быстро понимает, входят ли элементы в одну компоненту после операций объединения.
- **Флойд-Уоршелл:** находит кратчайшие пути для всех пар вершин в невеликом взвешенном графе.

### Таблица сложности по структурам

Здесь `n` — количество элементов, `V` — число вершин графа, `E` — число рёбер.

| Структура / операция | Среднее / амортизированное время | Худшее время | Доп. память |
|---|---:|---:|---:|
| **Бинарная куча: создание** | O(n) | O(n) | O(n) |
| Куча: peek | O(1) | O(1) | O(1) |
| Куча: push / pop | O(log n) | O(log n) | O(1) |
| Куча: len / is-empty | O(1) | O(1) | O(1) |
| **Односвязный список: prepend / append** | O(1) | O(1) | O(1) |
| Список: search / get / remove по значению / remove last / insert at position | O(n) | O(n) | O(1) |
| Список: reverse / traverse / to-slice | O(n) | O(n) | O(1) для reverse; O(n) для to-slice |
| Список: len / is-empty | O(1) | O(1) | O(1) |
| **Стек: push / pop / size / is-empty / is-full** | O(1) | O(1) | O(1) |
| **Кольцевая очередь: enqueue / dequeue / peek / is-empty / is-full** | O(1) | O(1) | O(1) |
| **Хеш-карта с открытой адресацией: insert / search / delete** | O(1) | O(n) | O(n) |
| **Swiss table: get / put / delete** | O(1) | O(n) | O(n) |
| Swiss table: рост bucket'а / расщепление | амортизированно O(1) на вставку | O(n) на одно расщепление/rehash | O(n) |
| **BFS графа: traverse / distances / shortest path** | O(V + E) | O(V + E) | O(V) |
| **DFS графа: traverse / recursive traverse / has-path** | O(V + E) | O(V + E) | O(V) |
| **DSU: find / union / connected / size** | O(alpha(n))* | O(log n) | O(n) |
| DSU: components | O(1) | O(1) | O(1) |
| **Флойд-Уоршелл: все кратчайшие пути** | O(V^3) | O(V^3) | O(V^2) |
| Флойд-Уоршелл: получение расстояния / пути | O(1) / O(V) | O(1) / O(V) | O(V) |
| **BFS бинарного дерева: insert / search / delete** | O(n) | O(n) | O(n) |
| BFS бинарного дерева: обходы | O(n) | O(n) | O(n) |
| **DFS бинарного дерева: search / обходы** | O(n) | O(n) | O(h) для рекурсии; O(n) для итерации |

\* `alpha(n)` — обратная функция Аккермана. На практических размерах растёт настолько медленно, что считается константой.

### Реализации хеш-карт

Пакет [`hash_map`](hash_map) реализует таблицу фиксированного размера с открытой адресацией. Поддерживаются линейное, квадратичное и двойное хеширование. Удаление помечает слот tombstone. Автоматический rehash и изменение размера не реализованы.

Пакет [`swiss_table`](swiss_table) использует 64-битные control-слова, группы по 8 слотов, квадратичное пробирование между группами, tombstone-маркеры, рост bucket'ов на месте, extendible hashing и расщепление переполненных bucket'ов. Это уменьшает первичную кластеризацию и не требует пересчёта всей карты при переполнении одного bucket'а.

### Представление графов

Обе реализации графов используют списки смежности `[][]int`. При добавлении ребра в неориентированный граф смежность обновляется в обе стороны.

- [`BFS`](graphs/bfs): обход, минимальные расстояния по числу рёбер и кратчайшие невзвешенные пути.
- [`DFS`](graphs/dfs): итеративный и рекурсивный обходы, а также проверка достижимости.
- [`DSU`](graphs/dsu): объединение по размеру с сжатием пути.
- [`Floyd-Warshall`](graphs/floyd_warshal): взвешенные ориентированные и неориентированные рёбра с обнаружением отрицательного цикла.

### Варианты бинарных деревьев

- [`trees/bfs`](trees/bfs) строит полное бинарное дерево: следующий узел вставляется в первую свободную позицию по порядку уровней. При удалении целевой узел заменяется последним узлом, после чего последний узел удаляется.
- [`trees/dfs`](trees/dfs) строит бинарное дерево из среза в уровне-ориентированном формате и предоставляет итеративный прямой DFS-поиск и рекурсивные прямой, центрированный и обратный обходы.

Эти варианты решают разные задачи: BFS удобен для полного дерева и обхода по уровням, а DFS — для упорядоченных обходов иерархии узлов.

### Сборка и тесты

```bash
go test ./...
```

Запуск тестов отдельного пакета:

```bash
go test -v ./binary_heap
go test -v ./graphs/bfs
go test -v ./swiss_table
```

### Лицензия

См. [`LICENSE`](LICENSE).
