Firstly, add `using` directive for `WBTrees` namespace.
```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using WBTrees;
```

### `WBList<T>`
The members of the `WBList<T>` class are similar to that of the `List<T>` class.

```csharp
var list = new WBList<int>();
list.Initialize(Enumerable.Range(0, 100));

list.Prepend(123);
list.Add(-234);
list.Insert(3, 345);
list.RemoveAt(5);

var value = list[7];
list[9] = 456;
```

### `WBSet<T>` and `WBMultiSet<T>`
T.B.D.

#### Binary Search
A `Node<T>` object will be returned from `GetXyz` or `RemoveXyz` methods.

### `WBMap<TKey, TValue>` and `WBMultiMap<TKey, TValue>`
T.B.D.
