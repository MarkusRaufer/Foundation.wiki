# CircularArray{T}

This is a circular array with a fixed size.
If the capacity of the array is reached the oldest entry will be overwritten.
This array allows the use of internal indices, which makes it possible to synchronize external systems.

**Definition**
Namespace: Foundation.Collections.Generic

- [CircularArray{T}](#circulararrayt)
  - [Add](#add)
  - [Indexer](#indexer)
  - [New](#new)

## Add

 Adds an element to the array. If the capacity of the array is reached the oldest item will be overwritten with the new item. The item will not be physically removed.

```csharp
// examples

var values = CircularArray.New<string>(capacity: 3); // Count == 0

values.Add("one");    // Count == 1
values.Add("two");    // Count == 2
values.Add("three");  // Count == 3
values.Add("four");   // Count == 3

// values[0] == "two"
// values[1] == "three"
// values[2] == "four"
```

## Indexer

The indexer where you can get and set an item at a specific index.

```csharp
// examples

var values = CircularArray.New<string>(capacity: 3); // Count == 0

values.Add("one");
values.Add("two");
values.Add("three");
values.Add("four");

values[1] = "five";

// values[0] == "two"
// values[1] == "five"
// values[2] == "four"

var value = values[2]; // value == "four"

```

## New

```csharp
// examples

var array1 = CircularArray.New<string>(capacity: 100);

var array2 = CircularArray.New([1, 2, 3, 4]);
```