# ArrayValue{T}

ArrayValue is an immutable array that acts like a value. ArrayValue compares each element and their position on `Equals`.
`GetHashCode` considers all elements and their positions. This enables the comparison of two arrays.

**Definition**
Namespace: Foundation.Collections.Generic

- [ArrayValue{T}](#arrayvaluet)
  - [Constructor](#constructor)
  - [Equals](#equals)
  - [GetHashCode](#gethashcode)

## Constructor

```csharp
var arr1 = ArrayValue.New(1, 2, 3, 4);

var arr2 = new ArrayValue<int>(new [] {1, 2, 3, 4});
```

## Equals

Compares all elements of the array.

```csharp
// example 1
{
    var arr1 = ArrayValue.New(1, 2, 3, 4);
    var arr2 = ArrayValue.New(1, 2, 3, 4);

    var eq = arr1.Equals(arr2) // eq == true


    var arr3 = new ArrayValue<int>(1, 2, 2, 4);

    var eq = arr1.Equals(arr3); // eq == false
}

// example2
{
    // this ensures that Week is equatable.
    record Week(ArrayValue<int> Days);

    var week1 = new Week(new [] {1, 2, 3});
    var week2 = new Week(new [] {1, 2, 3});

    var eq = week1.Equals(week2); // eq == true
}
```

## GetHashCode

Considers all elements of the array.

```csharp
// example

var arr1 = ArrayValue.New(1, 2, 3, 4);
var arr2 = ArrayValue.New(1, 2, 3, 4);

var eq = arr1.GetHashCode() == arr2.GetHashCode(); // eq == true
```

