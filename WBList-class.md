### Initialization

```
- Clear()
- Initialize(IEnumerable<T> items)
```

### Get, Remove Items

```
- GetItems()
- GetItemsDescending()

By Index:
- GetItems(int startIndex, int endIndex)
- RemoveItems(int startIndex, int endIndex)
```

### Get, Remove Node (Without Index)

```
- GetFirst()
- GetLast()
- RemoveFirst()
- RemoveLast()
```

### About Index

```
- GetAt(int index)
- RemoveAt(int index)

- this[int index]
```

### Insert Item(s)

```
- Insert(int index, T item)
- Prepend(T item)
- Add(T item)

- InsertItems(int index, IEnumerable<T> items)
- PrependItems(IEnumerable<T> items)
- AddItems(IEnumerable<T> items)
```
