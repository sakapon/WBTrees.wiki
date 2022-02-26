### Initialization

```
- Clear()
- Initialize(IEnumerable<T> items, bool assertsItems)
```

### Get, Remove Node (Without Index)

```
- GetFirst()
- GetLast()
- GetFirst(Func<T, bool> predicate)
- GetLast(Func<T, bool> predicate)

- RemoveFirst()
- RemoveLast()
- RemoveFirst(Func<T, bool> predicate)
- RemoveLast(Func<T, bool> predicate)
```

### About Index

```
- GetAt(int index)
- GetIndex()
- GetFirstIndex(Func<T, bool> predicate)
- GetLastIndex(Func<T, bool> predicate)
```

### Get Items

```
- GetItems(), GetItemsDescending()
- GetItems(int startIndex, int endIndex)
- RemoveItems(int startIndex, int endIndex)
```
