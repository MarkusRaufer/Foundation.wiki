# EnumerableEvents

Extends `IEnumerable<T>` with **LINQ** like events.

**Definition**
Namespace: Foundation.Collections.Generic

- [EnumerableEvents](#enumerableevents)
  - [AfterEach](#aftereach)
  - [AfterFirst](#afterfirst)
  - [OnEach](#oneach)
  - [OnEmpty](#onempty)
  - [OnFirst, OnLast](#onfirst-onlast)
  - [OnNth](#onnth)
  - [OnNths](#onnths)

Some examples:

## AfterEach
  
Is called after iterating each element except the last one.

```csharp

// example
var items = new List<string> { "1", "2", "3" };
var sb = new StringBuilder();

foreach (var item in items.AfterEach(() => sb.Append(',')))
{
   sb.Append(item);
}

var actual = sb.ToString(); // actual == "1,2,3"
```

## AfterFirst

Executes action after first item except there is no second item.

```csharp

var hasMoreThanOne = false;
foreach (var n in numbers.AfterFirst(() => hasMoreThanOne = true)))
{
   ...
}
```

## OnEach

Calls action on each element.

```csharp

var count = 0;
foreach(var item in items.OnFirst(() => count++))
{
   ...
}

```
## OnEmpty

- Calls `action` if list is empty.
- Calls `onEmpty` and returns a value if list is empty.

```csharp
// example 1
{
   var items = Enumerable.Empty<int>();

   var isEmpty = false;
   foreach (var _ in items.OnEmpty(() => isEmpty = true))
   {
   }

   if(isEmpty)
      ...
}

// example 2
{
   var items = Enumerable.Empty<int>();

   var actual = items.OnEmpty(() => -1)
                     .First(); // actual == [-1]
}
```

## OnFirst, OnLast

* OnFirst calls action on first item.
* OnLast calls action on last item.

```csharp

// example

var numbers = Enumerable.Range(1, 5);
var sb = new StringBuilder();

foreach(var number in numbers.OnFirst(() => sb.Append("("))
                             .AfterEach(() => sb.Append(", "))
                             .OnLast(() => sb.Append(")"))
{
    sb.Append(number);
}

var str = sb.ToString(); // str == "(1, 2, 3, 4, 5)"
```

## OnNth

Calls action when reached an index during iteration.

```csharp
//example 1

var numbers = Enumerable.Range(1, 10);

var value = 0;

foreach(var number in numbers.OnNth(4, (x) => value = x))
{
   ...
}

//value == 5
```

## OnNths

Calls action when reached the indices during iteration.

```csharp
//example

var numbers = Enumerable.Range(1, 10);

var values = new List<int>();

foreach(var number in numbers.OnNth(new [] { 1, 4, 6 }, (x) => values.Add(x)))
{
   ...
}

//values: [2, 5, 7]
```