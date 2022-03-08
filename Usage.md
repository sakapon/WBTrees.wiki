### `WBList<T>` class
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
