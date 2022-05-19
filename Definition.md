### 操作
多くは Introduction to Algorithms, third edition に準じるが、独自定義もある。
- MINIMUM(S), MAXIMUM(S)
- SUCCESSOR(S, x), PREDECESSOR(S, x)
- INORDER-TREE-WALK(S)
  - 木の中間順巡回
  - ランク順に全列挙
- SEARCH(S, k)
- INSERT(S, x)
- DELETE(S, x)
  - 削除操作は「ノードの取得」と「既に取得されたノードの削除」のステップに分割されるが、ここでは後者
- SELECT(S, i)
- RANK(S, x)
  - ノードからランクを取得する
- INSERT-BEFORE(S, x, y), INSERT-AFTER(S, x, y)
  - 指定されたノードの直前または直後のランクとなるように挿入する
- INSERT-BY-RANK(S, i, x)
  - 指定されたランクとなるように挿入する
- RANK-BY-KEY(S, k)
  - キーからランクを取得する

### 二分木
- 二分木 (binary tree)
  - 各ノードが左の子と右の子 (NULL 可能) を持つ根付き木
  - 特徴は後述する
- (ノードに対して) ランク (rank)
  - 中間順巡回により訪問する順序 (通常は 0-based)
  - あるノードのランクより、その左のすべての子孫ノードのランクは低い
  - あるノードのランクより、その右のすべての子孫ノードのランクは高い
- (ノードに対して) 重み (weight)
  - そのノードを根とする部分木に含まれるノードの個数

二分木のノードの個数を `n`、高さを `h` とする。  
二分木には、次の 3 つのオプションを付加できる。
- 自己平衡機構がある (self-balancing)
  - 高さがつねに `O(log n)` に保たれる
  - 具体的な実現方法については言及しない
  - 木の形状のみに依存するのであれば、挿入および削除の処理とは独立に考えることができる
    - ノードの挿入または削除のあとに自己平衡
- 重み付き (weighted)
  - 各ノードが重みを保持している
  - 各ノードに対して、重みを `O(1)` で取得できる
  - インデックスによる二分探索が `O(h)` 時間でできる
- 要素による二分探索が可能 (searchable)
  - 要素によりランクが定まる
    - ある全順序によりソート済み
  - 要素による二分探索が `O(h)` 時間でできる

これらのオプションの有無により、8 通りの二分木が考えられる。そこで、それぞれの状態を八卦で表す。  
　⚊ true  
　⚋ false

☷ 二分木 (binary tree)
- MINIMUM, MAXIMUM, SUCCESSOR, PREDECESSOR が `O(h)` 時間
- TREE-WALK (inorder により、ランク順に全列挙) が `O(n)` 時間
- 双方向リスト (doubly-linked list) のような機能
- 値の更新：「ノードの取得」と同等
- 定理：挿入について (平衡処理を除く)
  - 挿入先のランクが定まれば、挿入する方法・木の形状は一意に定まる
- 定理：DELETE (平衡処理を除く)
  - 削除するノードが与えられれば、教科書の方法により `O(h)` 時間で実行可能
- ただし、SEARCH, INSERT の時間効率は保証されない

☶ 平衡二分木 (self-balancing binary tree)
- 高さがつねに `O(log n)` に保たれる二分木
- MINIMUM, MAXIMUM, SUCCESSOR, PREDECESSOR, DELETE が `O(log n)` 時間
- ただし、SEARCH, INSERT の時間効率は保証されない

☵ 重み付き二分木 (weighted binary tree)
- 各ノードが重みを保持している二分木
- GET-BY-RANK, INSERT-BY-RANK, (ノードに対して) GET-RANK が `O(h)` 時間
- 挿入・削除後に重みを再計算する処理が `O(h)` 時間

☴ 重み付き平衡二分木 (weighted self-balancing binary tree)
- GET-BY-RANK, INSERT-BY-RANK, (ノードに対して) GET-RANK が `O(log n)` 時間
- 定理：自己平衡機構が独立しており、その処理が `O(log n)` 時間であれば、「`O(log n)` 時間のリスト」の要件を満たす

☳ 二分探索木 (binary search tree)
- ある全順序によりソートされた二分木
- SEARCH, INSERT が `O(h)` 時間

☲ 平衡二分探索木 (self-balancing binary search tree)
- SEARCH, INSERT が `O(log n)` 時間

☱ 重み付き二分探索木 (weighted binary search tree)

☰ 重み付き平衡二分探索木 (weighted self-balancing binary search tree)
- GET-RANK-BY-KEY が `O(log n)` 時間

定理の主張の前提として、自己平衡機構が独立していればよい。
高さ平衡 (height-balanced) である AVL 木、赤黒木 (二色木)、あるいは重み平衡 (weight-balanced) でもよい。
