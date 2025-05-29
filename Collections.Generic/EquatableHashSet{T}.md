# EquatableHashSet{T}

Immutable unordered HashSet that considers the equality of all elements.  
`GetHashCode` considers all values.

**Definition**
Namespace: Foundation.Collections.Generic

- [EquatableHashSet{T}](#equatablehashsett)
  - [Constructor](#constructor)
  - [Equals](#equals)
  - [GetHashCode](#gethashcode)

## Constructor

```csharp

// example 1

var arr1 = EquatableHashSet.New(1, 2, 3, 4);

var arr2 = new EquatableHashSet<int>(new [] {1, 2, 3, 4});

// this throws an exception because the elements are not unique
var arr3 = EquatableHashSet.New(1, 2, 2, 4);
```

## Equals

Compares all elements of the array.

```csharp
// example 1
{
    var arr1 = EquatableHashSet.New(1, 2, 3, 4);
    var arr2 = EquatableHashSet.New(1, 2, 3, 4);

    var eq = arr1.Equals(arr2) // eq == true


    var arr3 = EquatableHashSet.New(2, 3, 4, 5);

    var eq = arr1.Equals(arr3); // eq == false}
}

// example 2
{
    // this ensures that Week is equatable and has unique days
    record Week(EquatableHashSet<int> Days);

    var week1 = new Week(new [] {1, 2, 3});
    var week2 = new Week(new [] {1, 2, 3});

    var eq = week1.Equals(week2) // eq == true
}

//example 3

{
    // this throws an ArgumentException, because the values are not unique.
    var arr = EquatableHashSet.New(1, 2, 1, 4);
}

```

## GetHashCode

Considers all elements of the HashSet.

```csharp
// example 1

var arr1 = EquatableHashSet.New(1, 2, 3, 4);
var arr2 = EquatableHashSet.New(1, 2, 3, 4);

var eq = arr1.GetHashCode() == arr2.GetHashCode(); // eq == true
```