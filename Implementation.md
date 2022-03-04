## GetFirst, GetAt などの戻り値
次の実装方法がある：
- `T` 型
  - 合致するノードが存在しない場合の処理が複雑
  - `GetItemOrDefault, TryGetItem` などを個別に実装
- `Node<T>` 型
  - 合致するノードが存在しない場合、`null` を返す
  - `GetItemOrDefault, TryGetItem` などをサポートするため、`NodeHelper` クラスにより拡張メソッドを提供する

後者を採用。

## RemoveNode メソッド
次の実装方法がある：
- 葉のアイテムと入れ替えて、葉を削除する
  - 簡易的な実装
  - 指定されたノードのインスタンスが木から削除されるとは限らない
- 葉のノードと入れ替えて、葉を削除する
  - 少し複雑な実装
  - 指定されたノードのインスタンスが木から削除されるため、副作用が少ない

後者を採用。  
また、削除後のリバランスはしない。

## WBTreeBase.Initialize メソッド
`assertsItems` が `true` のとき、
- ソートする (安定ソート)
- `IsDistinct` のとき、重複が存在するならば例外を発生させる

`assertsItems` が `false` のとき、
- 引数で指定されたアイテムからそのまま木を構築する

## WBTreeBase.AddOrGetNode メソッド
`IsDistinct` が `true` かつ指定されたアイテムが既に存在する場合、ノードを追加しない。  
`IsDistinct` が `false` かつ指定されたアイテムが既に存在する場合、同じ順位のアイテムの末尾に追加する (安定ソート)。

## Node クラス
`Node<T>` は、`WBList<T>` と `WBTreeBase<T>` で共通とする。
