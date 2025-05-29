# SortedList{T}

Represents a `ICollection<T>` and a `IReadOnlyList<T>` that is sorted by its values. 

**Definition**
Namespace: Foundation.Collections.Generic

- [SortedList{T}](#sortedlistt)
  - [Constructor](#constructor)
  - [Item\[int index\]](#itemint-index)
  - [Add](#add)
- [BinarySearch](#binarysearch)
- [Find](#find)
- [FindAll](#findall)
- [FindIndex](#findindex)
- [FindLast](#findlast)
- [FindLastIndex](#findlastindex)
- [GetRange](#getrange)
- [GetViewBetween](#getviewbetween)
  - [lowerValue](#lowervalue)
  - [upperValue](#uppervalue)
- [IndexOf](#indexof)
- [LastIndexOf](#lastindexof)
- [Reverse](#reverse)
- [TrimExcess](#trimexcess)
- [TrueForAll](#trueforall)

## Constructor

```csharp
// examples

var list = new SortedList<string>();

var list1 = new SortedList<int> { 1, 3, 7, 9 };

var list2 = new SortedList<int>(capacity: 10);
```

## Item[int index] 

Gets the element at the specified index.

## Add

Adds an element into the `SortedList<T>`.

```csharp
// example

var list = new SortedList<int>();
list.Add(3);
list.Add(2);
list.Add(1);
list.Add(2);

// list == [1, 2, 2, 3]
```

# BinarySearch

Uses a binary search algorithm to locate a specific element in the sorted `SortedList<T>` or a portion of it. It returns the zero-based index of item in the `SortedList<T>`, if item is found; otherwise, a negative number that is the bitwise complement of the index of the next element that is larger than item or, if there is no larger element, the bitwise complement of `Count`.

# Find

Searches for an element that matches the conditions defined by the specified predicate, and returns the first occurrence within the entire `SortedList<T>`.

# FindAll

Retrieves all the elements that match the conditions defined by the specified predicate.

# FindIndex

Searches for an element that matches the conditions defined by a specified predicate, and returns the zero-based index of the first occurrence within the `SortedList<T>` or a portion of it. This method returns -1 if an item that matches the conditions is not found.

# FindLast

Searches for an element that matches the conditions defined by the specified predicate, and returns the last occurrence within the entire `SortedList<T>`.

# FindLastIndex

Searches for an element that matches the conditions defined by a specified predicate, and returns the zero-based index of the last occurrence within the `SortedList<T>` or a portion of it.

# GetRange

Creates a shallow copy of a range of elements of the `SortedList<T>`.

```csharp
//example

var list = new SortedList<int> { 1, 3, 7, 9 };

var range = list.GetRange(1, 2);

//range == [3, 7]
```

# GetViewBetween

Returns a view of a subset in a `SortedList<T>`.

## lowerValue
The lowest desired value in the view.
If the `lowerValue` is smaller than the minimum value, the first element is taken. If `lowerValue` does not exist, the next higher value is taken.

## upperValue
The highest desired value in the view.
If the `upperValue` is greater than the maximum value, the last element is taken. If `upperValue` does not exist, the next lower value is taken.

```csharp
//example

var list = new SortedList<int> { 1, 3, 7, 9 };

var view = list.GetViewBetween(2, 8);

//range == [3, 7]
```

# IndexOf

Returns the zero-based index of the first occurrence of a value in the `SortedList<T>` or in a portion of it.

# LastIndexOf

Returns the zero-based index of the last occurrence of a value in the `SortedList<T>` or in a portion of it.

# Reverse

Reverses the order of the elements in the `SortedList<T>` or a portion of it.

# TrimExcess

Sets the capacity to the actual number of elements in the `SortedList<T>`, if that number is less than a threshold value.

# TrueForAll

Determines whether every element in the `SortedList<T>` matches the conditions defined by the specified predicate.