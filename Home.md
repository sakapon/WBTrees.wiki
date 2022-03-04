# WBTrees
Provides a basic implementation of weight-balanced binary trees.

The WBTrees contains classes as follows:
- A list by a weight-balanced binary tree, with all `O(log n)` operations
  - `WBList<T>`
- Weight-balanced binary search trees, which can be accessed by index in `O(log n)` time
  - `WBSet<T>`
  - `WBMultiSet<T>`
  - `WBMap<T>`
  - `WBMultiMap<T>`

These trees are constructed from `Node<T>` objects.

## A List with All `O(log n)` Operations
Provides the `WBList<T>` class.

| Operation | `List<T>` | `WBList<T>` |
|:--|:-:|:-:|
| Get by Index | `O(1)` | `O(log n)` |
| Set by Index | `O(1)` | `O(log n)` |
| Remove by Index | `O(n)` | `O(log n)` |
| Insert by Index | `O(n)` | `O(log n)` |
| Prepend | `O(n)` | `O(log n)` |
| Add | `O(1)` | `O(log n)` |
| Get All | `O(n)` | `O(n)` |

## Self-balancing Binary Search Trees with Direct Access
Provides the `WBSet<T>`, `WBMultiSet<T>`, `WBMap<T>` and `WBMultiMap<T>` classes.

| Operation | `SortedSet<T>` | `WBSet<T>` |
|:--|:-:|:-:|
| Get by Item | `O(log n)` | `O(log n)` |
| Remove by Item | `O(log n)` | `O(log n)` |
| Add | `O(log n)` | `O(log n)` |
| Get by Index | `O(n)` | `O(log n)` |
| Remove by Index | `O(n)` | `O(log n)` |
| Get Index by Item | `O(n)` | `O(log n)` |
| Get All | `O(n)` | `O(n)` |
