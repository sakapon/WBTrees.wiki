### Initialization

```
- Clear()
- Initialize(IEnumerable<T> items)
```

### Get Node (Without Index)

```
- GetPrevious()
- GetNext()
- GetFirst()
- GetLast()
- GetFirst(Func<T, bool> predicate)
- GetLast(Func<T, bool> predicate)
```

### About Index

```
- GetAt(int index)
- GetIndex()
- GetFirstIndex(Func<T, bool> predicate)
- GetLastIndex(Func<T, bool> predicate)
```

- GetItems(), GetItemsDescending()
- GetItems(int startIndex, int endIndex)
- RemoveItems(int startIndex, int endIndex)
- GetFirst()
- GetLast()
- GetAt(int index)
