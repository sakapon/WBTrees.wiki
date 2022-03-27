- (ノードに対して) 重み (weight)
  - そのノードを根とする部分木に含まれるノードの個数
- ランク (rank)
  - TBD

次の 3 つのオプションがある
- 自己平衡機構があるか (self-balancing)
- 重み付きかどうか (weighted)
- ソート済み (要素で探索可能) かどうか (searchable)

これらの有無により、8 通りの二分木が考えられる。そこで、それぞれの状態を八卦で表す。
- ⚊ true
- ⚋ false

☷ 二分木 (binary tree)

☶ 平衡二分木 (self-balancing binary tree)

☵ 重み付き二分木 (weighted binary tree)

☴ 重み付き平衡二分木 (weighted self-balancing binary tree)

☳ 二分探索木 (binary search tree)

☲ 平衡二分探索木 (self-balancing binary search tree)

☱ 重み付き二分探索木 (weighted binary search tree)

☰ 重み付き平衡二分探索木 (weighted self-balancing binary search tree)

- weighted binary tree: 重み付き二分木
  - 各ノードが重みを保持する二分木
  - 自己平衡機構は不問
- binary search tree: 二分探索木
  - 二分探索が可能
  - 自己平衡機構は不問
- self-balancing binary search tree: 平衡二分探索木
  - インデックスによる効率的なアクセスの可否は不問
  - 二分探索が可能
- weight-balanced binary tree: 重み平衡二分木
  - インデックスによる効率的なアクセスが可能
  - 二分探索の可否は不問
- weight-balanced binary search tree: 重み平衡二分探索木
  - インデックスによる効率的なアクセスが可能
  - 二分探索が可能
  - [Wikipedia の Weight-balanced tree](https://en.wikipedia.org/wiki/Weight-balanced_tree) に相当する
