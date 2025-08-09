# ListValue{T}

This list acts like `List` but compares each element on `Equals`. That enables the comparison of two lists.
`GetHashCode` considers all elements of the list.

**Definition**
Namespace: Foundation.Collections.Generic

- [ListValue{T}](#listvaluet)
  - [Constructor](#constructor)
  - [Equals](#equals)
  - [GetHashCode](#gethashcode)

## Constructor

```csharp
// examples

var list = new ListValue<string>();

var list1 = ListValue.New(1, 2, 3, 4);

var list2 = new ListValue<int>(new [] {1, 2, 3, 4});
```

## Equals

Compares all elements of the array.

```csharp
// examples

var list1 = ListValue.New(1, 2, 3, 4);
var list2 = ListValue.New(1, 2, 3, 4);

var eq = list1.Equals(list2) // eq == true


var list3 = new EquatableList.New(1, 2, 2, 4);

var eq = list1.Equals(list3); // eq == false
```

## GetHashCode

Considers all elements of the list.

```csharp
// example 1

var arr1 = ListValue.New(1, 2, 3, 4);
var arr2 = ListValue.New(1, 2, 3, 4);

var eq = arr1.GetHashCode() == arr2.GetHashCode(); // eq == true
```
