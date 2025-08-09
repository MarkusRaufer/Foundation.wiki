# CircularArray{T}

This is a circular array with a fixed size.
If the capacity of the array is reached the oldest entry will be overwritten.
This array allows the use of internal indices, which makes it possible to synchronize external systems.

**Definition**
Namespace: Foundation.Collections.Generic

- [CircularArray{T}](#circulararrayt)
  - [Events](#events)
    - [OnReplaced](#onreplaced)
  - [Methods](#methods)
    - [Add](#add)
    - [Indexer](#indexer)
    - [IndexOf](#indexof)
    - [New](#new)
    - [RemoveAt](#removeat)
  - [Properties](#properties)
    - [Head](#head)
    - [Tail](#tail)

## Events


### OnReplaced

This event is raised when an item was overwritten.

```csharp
// Example

var capacity = 3;
var sut = CircularArray.New<string>(capacity);
var replaced = "";
sut.OnReplaced.Subscribe(x => replaced = x);

sut.Add("one");
sut.Add("two");
sut.Add("three");

// replaced == ""
// this triggers the OnReplaced event.
sut.Add("four");

// replaced == "one"

```

## Methods

### Add

 Adds an element to the array. If the capacity of the array is reached the oldest item will be overwritten with the new item. The item will not be physically removed.

```csharp
// examples

var values = CircularArray.New<string>(capacity: 3); // Count == 0

values.Add("one");    // Count == 1 and index == 0
values.Add("two");    // Count == 2 and index == 1
values.Add("three");  // Count == 3 and index == 2

values.Add("four");   // Count == 3 and index == 0

// values[0] == "four"
// values[1] == "two"
// values[2] == "three"

```

### Indexer

With the indexer you can get and set an item at a specific index.

```csharp
// examples

var values = CircularArray.New<string>(capacity: 3); // Count == 0

values.Add("one");
values.Add("two");
values.Add("three");

values[1] = "four";

// values[0] == "two"
// values[1] == "four"
// values[2] == "three"

```

### IndexOf

```csharp
// examples

var values = CircularArray.New<string>(capacity: 3); // Count == 0

values.Add("one");
values.Add("two");
values.Add("three");

var index = values.IndexOf("three"); // index == 2

values.Add("four");

index = values.IndexOf("one"); // index == -1
index = values.IndexOf("three"); // index == 1

// values[0] == "two"
// values[1] == "three"
// values[2] == "four"

```

### New

```csharp
// examples

var array1 = CircularArray.New<string>(capacity: 100);

var array2 = CircularArray.New([1, 2, 3, 4]);
```

### RemoveAt

```csharp
var capacity = 3;
var sut = CircularArray.New<int>(capacity);

sut.Add(1); // index == 0
sut.Add(2);
sut.Add(3);

// sut.Count == 2

// values[0] == 1
// values[1] == 3
```

## Properties

### Head

Returns the iteam at first (head) position.

```csharp
// example

var values = CircularArray.New<string>(capacity: 3); // Count == 0

values.Add("one");
values.Add("two");
values.Add("three");

var head = sut.Head; // head == "one"

values.Add("four");

head = sut.Head; // head == "two"
```

### Tail

Returns the iteam at last (tail) position.

```csharp
// example

var values = CircularArray.New<string>(capacity: 3); // Count == 0

values.Add("one");
values.Add("two");
values.Add("three");

var tail = sut.Tail; // head == "three"

values.Add("four");

tail = sut.Tail; // head == "four"
```
