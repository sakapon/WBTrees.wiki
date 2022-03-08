## Setup
To install WBTrees, run the following command in the Package Manager Console on Visual Studio:

```
Install-Package WBTrees
```

[NuGet Gallery | WBTrees](https://www.nuget.org/packages/WBTrees/)

You can also [download a single source file here](https://github.com/sakapon/WBTrees/tree/main/downloads), for competitive programming, etc.

## Target Frameworks
- .NET 5
- .NET Standard 2.1
  - [.NET Core 3.0, etc.](https://docs.microsoft.com/dotnet/standard/net-standard)

## Usage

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
