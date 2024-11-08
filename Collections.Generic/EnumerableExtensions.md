# EnumerableExtensions

Extends `IEnumerable<T>` with **LINQ** like functionalities.

**Definition**
Namespace: Foundation.Collections.Generic

- [EnumerableExtensions](#enumerableextensions)
  - [Aggregate](#aggregate)
  - [AllEqual](#allequal)
  - [AverageMedian](#averagemedian)
  - [AverageMedianValues](#averagemedianvalues)
  - [AtLeast](#atleast)
  - [CartesianProduct](#cartesianproduct)
  - [Contains](#contains)
  - [Correlate](#correlate)
  - [Cycle](#cycle)
  - [CycleEnumerate](#cycleenumerate)
  - [DistinctPreserveOrdinalPosition](#distinctpreserveordinalposition)
  - [Duplicates](#duplicates)
  - [Enumerate](#enumerate)
  - [EqualsCollection](#equalscollection)
  - [ExceptWithDuplicates](#exceptwithduplicates)
  - [ExceptWithDuplicatesSorted](#exceptwithduplicatessorted)
  - [FilterMap](#filtermap)
  - [FirstAsOption](#firstasoption)
  - [ForEach](#foreach)
  - [HasNelements](#hasnelements)
  - [IfEmpty](#ifempty)
  - [Ignore](#ignore)
  - [IndicesOf](#indicesof)
  - [IndexOf](#indexof)
  - [IndexTuplesOf](#indextuplesof)
  - [Insert](#insert)
  - [Iterate](#iterate)
  - [KCombinations](#kcombinations)
  - [KCombinationsWithRepetition](#kcombinationswithrepetition)
  - [LastAsOption](#lastasoption)
  - [Match](#match)
  - [MatchWithOccurrencies](#matchwithoccurrencies)
  - [MaxBy](#maxby)
  - [MinBy](#minby)
  - [MinMax](#minmax)
  - [MostFrequent](#mostfrequent)
  - [Nth](#nth)
  - [Nths](#nths)
  - [Occurrencies](#occurrencies)
  - [OfTypes](#oftypes)
  - [OnEach](#oneach)
  - [OnEmpty](#onempty)
  - [OnFirst, OnLast](#onfirst-onlast)
  - [Pairs](#pairs)
  - [Partition](#partition)
  - [Permutations](#permutations)
  - [PrependIfNotEmpty](#prependifnotempty)
  - [RandomSubset](#randomsubset)
  - [RemoveTail](#removetail)
  - [Replace](#replace)
  - [SelectError, SelectOk](#selecterror-selectok)
  - [SkipUntilSatisfied](#skipuntilsatisfied)
  - [SymmetricDifference](#symmetricdifference)
  - [TakeUntil](#takeuntil)
  - [TakeUntilSatisfied](#takeuntilsatisfied)

Some examples:

## Aggregate

Aggregates elements like standard LINQ. The first element is taken as seed and can be transformed.

```csharp

// example
{
   var numbers = Enumerable.Range(1, 3);

   // first value is taken as seed
   var minmax = numbers.Aggregate(n => (min: n, max: n),
   (acc, n) =>
   {
         if (n < acc.min) acc.min = n;
         if (n > acc.max) acc.max = n;

         return (acc.min, acc.max);
   });

   // minmax == (min: 1, max: 3)
}
```

## AllEqual

Return true when all elements are equal.

```csharp

//example

var numbers = Enumerable.Repeat(1, 10);

var eq = numbers.AllEqual(); // eq == true
```

## AverageMedian

Returns the median of all values returned by the converter.

```csharp
//odd number of elements
{
   var numbers = Enumerable.Range(1, 7);

   var median = numbers.AverageMedian(); // median == 4
}

//even number of elements
{
   var numbers = Enumerable.Range(1, 8);

   var median = numbers.AverageMedian(); // median == 4.5
}
```

## AverageMedianValues

Returns the real values instead of a division of the median values.

```csharp

//example 1
{
   var numbers = Enumerable.Range(1, 7);

   var (opt1, opt2) = numbers.AverageMedianPosition(); // (Some(4), None)
}

//example 2
{
   var numbers = Enumerable.Range(1, 8);

   var (opt1, opt2) = numbers.AverageMedianPosition(); // (Some(4), Some(5))
}

// example 3
{
   var items = Enumerable.Range(1, 7).Select(x => x.ToString());

   var (opt1, opt2) = items.AverageMedianPosition();  // (Some("4"), None)
}

// example 4
{
   var items = Enumerable.Range(1, 8).Select(x => x.ToString());

   var (opt1, opt2) = items.AverageMedianPosition();  // (Some("4"), Some("5"))
}
```

## AtLeast

Returns at least a number of elements. If the number of elements is smaller, an empty enumerable is returned.

```csharp

// examples

var items = new List<string> { "1", "2", "3" }.ToArray();

var actual = items.AtLeast(4).ToArray(); // actual == [] (is empty)

var actual = items.AtLeast(2).ToArray(); // actual == ["1", "2", "3"]

var actual = items.AtLeast(3).ToArray(); // actual == ["1", "2", "3"]
```

## CartesianProduct

Creates a cartesian product from the lists lhs and rhs.

```csharp
var items1 = new List<string> {"1", "2", "3"};
var items2 = new List<string> {"a", "b", "c"};

var result = items1.CartesianProduct(items2, (l, r) => (l, r)).ToArray();

// result contains:
[
   ("1", "a"),
   ("1", "b"),
   ("1", "c"),
   ("2", "a"),
   ("2", "b"),
   ("2", "c"),
   ("3", "a"),
   ("3", "b"),
   ("3", "c")
]
```

## Contains

Checks if lhs contains at least one element of rhs.

```csharp
//example

var items1 = Enumerable.Range(1, 10);
var items2 = Enumerable.Range(4,  9);

var eq = items.Contains(items2); // eq == true
```

## Correlate

Correlates to lists by a selector.

```csharp
// example

var lhs = new DateOnly[]
{
   new DateOnly(2023, 1, 1),
   new DateOnly(2023, 2, 2),
   new DateOnly(2023, 3, 3),
   new DateOnly(2023, 4, 4),
};

var rhs = new DateOnly[]
{
   new DateOnly(2023, 5, 3),
   new DateOnly(2023, 6, 4),
   new DateOnly(2023, 7, 5),
   new DateOnly(2023, 8, 6),
};

var correlating = lhs.Correlate(rhs, x => x.Day).ToArray();

//correlating contains:

[
   DateOnly(2023, 3, 3),
   DateOnly(2023, 5, 3),
   DateOnly(2023, 4, 4),
   DateOnly(2023, 6, 4)
]
```

## Cycle

Creates an endless list of items. **Attention:** Always limit iteration!

```csharp

//example

var items = new List<string> { "A", "B", "C" };

var elements = items.Cycle().Take(7).ToArray();

// elements == ["A", "B", "C", "A", "B", "C", "A"]
```

## CycleEnumerate

Cycles a counter between min and max. If the counter reaches max it starts with min.
**Attention:** Always limit iteration!

```csharp

// example

var items = new List<string> { "A", "B", "C", "D", "E" };

var arr = items.CycleEnumerate(1, 2).Take(5).ToArray();

// arr contains:
[
   ("A", 1),
   ("B", 2),
   ("C", 1),
   ("D", 2),
   ("E", 1),
]
```

## DistinctPreserveOrdinalPosition

This Distinct preserves the ordinal position.

## Duplicates

Returns doublets of a list. If there are e.g. three of an item, 2 will returned.

```csharp

// example
{
   var items = new List<int> { 1, 2, 3, 4, 5, 2, 4, 2 };

   var duplicates = items.Duplicates().ToArray();

   // doublets == [2, 2, 4]
}
```

## Enumerate

Enumerates items. Returns tuples of (item, counter).

```csharp

// example 1
{
   var items = new[] { "one", "two", "three" };
   var enumerated = items.Enumerate().ToArray();

   // enumerated contains:
   [
      (0, "one"),
      (1, "two"),
      (2, "three"),
   ]
}

// example 2
{
   var items = new[] { "one", "two", "three" };
   var i = 10;
   var enumerated = items.Enumerate(item => i++).ToArray();

   // enumerated contains:
   [
      (10, "one"),
      (11, "two"),
      (12, "three"),
   ]
}

// example 3
{
   var items = Enumerable.Range(1, 8);
  
   
   var enumerated = items.Enumerate(10..12).ToArray();

   // enumerated contains:
   [
      (10, 1), 
      (11, 2), 
      (12, 3), 
      (10, 4), 
      (11, 5), 
      (12, 6), 
      (10, 7), 
      (11, 8) 
   ]

   //with negative counter
   
   var enumerated = items.Enumerate(min: -1, max: 1)).ToArray();

   // enumerated contains:
   [ 
      (-1, 1), 
      ( 0, 2), 
      ( 1, 3), 
      (-1, 4), 
      ( 0, 5), 
      ( 1, 6), 
      (-1, 7), 
      ( 0, 8) 
   ]
}
```

## EqualsCollection

Returns true, if all elements of items appear in the other list, the number of items and the occurrence are same. Positions can be different.

```csharp

// example 1
{
  var items1 = new[] { 1, 2, 3, 2 };
  var items2 = new[] { 2, 3, 2, 1 };

  var eq = items1.EqualsCollection(items2); // eq == true
}
// example 2
{
   var items1 = new [] { "one", "two", "three", "two" }; // two times "two"
   var items2 = new [] { "three", "one", "two", "one" }; // two times "one"

   var eq = items1.EqualsCollection(items2); // eq == false
}
```

## ExceptWithDuplicates

Returns all elements from `lhs` which are not in `rhs` including duplicates.

```csharp
// example

var items1 = new [] { 1, 1, 1, 2, 3, 2, 1 };
var items2 = new [] { 1, 2, 3, 4 };

var result = items1.ExceptWithDuplicates(items2).ToArray();

// result == [ 1, 1, 1, 2 ]
```

## ExceptWithDuplicatesSorted

Same as `ExceptWithDuplicates` but lhs and rhs are sorted and then a binary search is made.

## FilterMap

Filters and transform items. It returns only Option.Some values.

```csharp
// example 1
{
   var numbers = Enumerable.Range(1, 10);

   var strings = numbers.FilterMap(x => x % 2 == 0, x => x.ToString());

   //strings contains: [ "2", "4", "6", "8", "10" ]
}

// example 1
{
   var numbers = Enumerable.Range(1, 10);

   var strings = numbers.FilterMap(x =>
   {
      return x % 2 == 0 ? Option.Some(x.ToString()) : Option.None<string>();
   });

   //strings contains: [ "2", "4", "6", "8", "10" ]
}
```

## FirstAsOption

Returns first item as Option. If the list is empty None is returned.

```csharp
var items = Enumerable.Empty<int>();

var optional = items.FirstAsOpt();

// item exists.
if(optional.TryGet(out var value))

// item does not exist
if(optional.IsNone)...

// Problem with value types:

// with FirstOrDefault you don't know if list is empty or contains value type e.g. 0
var item = items.FirstOrDefault();
```

## ForEach

Calls `action` for every item. If the list is empty `emptyAction` is called.

```csharp
// example 1
{
   var items = Enumerable.Range(1, 5);
   var sum = 0;

   items.ForEach(x => sum += x);

   // sum == 15
}

// example 2
{
   var items = Enumerable.Empty<int>();
   var sum = 0;

   items.ForEach(action: x => sum += x, emptyAction: () => sum = 1);
   
   // sum == 1
}
```

## HasNelements

Calls `action` if items has `numberOfElements`.

```csharp
// example 1
{
   var numbers = new[] { 1, 2 };
   var has3Elements = false;
   void action()
   {
      has3Elements = true;
   }

   var result = numbers.HasNelements(3, action).ToArray();

   // result contains: [ 1, 2 ]
   // has3Elements == false
}

// example 2
{
   var numbers = new[] { 1, 2, 3 };
   var has3Elements = false;
   void action()
   {
      has3Elements = true;
   }

   var result = numbers.HasNelements(2, action).ToArray();

   // result contains: [ 1, 2, 3 ]
   // has3Elements == true
}
```

## IfEmpty

Returns rhs if lhs is empty.

```csharp

// example 1
{
   var numbers1 = Enumerable.Range(0, 5);
   var numbers2 = Enumerable.Range(5, 5);

   var result = numbers1.IfEmpty(numbers2).ToArray();
   
   //result: [0, 1, 2, 3, 4]
}
// example 2
{
   var numbers1 = Enumerable.Empty<int>();
   var numbers2 = Enumerable.Range(5, 5);
   var result = numbers1.IfEmpty(numbers2).ToArray();
   
   //result: [5, 6, 7, 8, 9]
}
```

## Ignore

Ignores items when predicate is true.

```csharp

// example 1
{
   var numbers = Enumerable.Range(0, 10);
   var filtered = numbers.Ignore(new[] { 1, 3, 5, 7, 9 }).ToArray();
   
   //filtered: [0, 2, 4, 6, 8]
}
// example 2
{
   var numbers = Enumerable.Range(0, 10);
   var filtered = numbers.Ignore(n => n % 2 == 0).ToArray();

   //filtered: [1, 3, 5, 7, 9]
}
```

## IndicesOf

Returns a list of indices of found items.

```csharp
// example
var items = new string[] { "a", "b", "c", "b", "d" };
var indices = items.IndicesOf(x => x == "b").ToArray();

//inidces contains: [ 1, 3 ]
```

## IndexOf

```csharp
// example

var items = new string[] { "a", "b", "c", "b", "d" };

var index = items.IndexOf("b"); // index == 1


index = items.IndexOf(index + 1, x => x == "b"); // index == 3
```

## IndexTuplesOf

```csharp
// example

var items = new string[] { "a", "b", "c", "b", "d" };

var tuples = items.IndexTuplesOf("b").ToArray(); 

// tuples contains:
[
   (item: "b", index: 1),
   (item: "b", index: 3)
]
```

## Insert

Inserts an item before the equal item.

```csharp
// example 1
var items = new[] { 1, 3, 5 };
{
   var newItems = items.Insert(4, n => n > 3).ToArray();

   var expected = new[] { 1, 3, 4, 5 };
   CollectionAssert.AreEqual(expected, newItems);
}

// example 2
{
   var newItems = items.Insert(4, n => n > 1 && n <= 3).ToArray();

   var expected = new[] { 1, 4, 3, 5 };
   CollectionAssert.AreEqual(expected, newItems);
}
```

## Iterate

Iterates to all items. Can be used to iterate all items without using memory.

## KCombinations

Returns a list of k-combinations without repetition.

```csharp
// example
{
    var numbers = Enumerable.Range(1, 3);

    //k-combinations without repetitions
    var kCombinations = numbers.KCombinations(2).ToArray();
    
    //kCombinations contains:
    [
       { 1, 2 },
       { 1, 3 },
       { 2, 3 },
    ]
}
```

## KCombinationsWithRepetition

Returns a list of k-combinations with repetitions.

```csharp
// example
{
    var numbers = Enumerable.Range(1, 3);

    //k-combinations without repetitions
    var kCombinations = numbers.KCombinationsWithRepetition(2).ToArray();
    //kCombinations contains:
    [
      { 1, 1 },
      { 1, 2 },
      { 1, 3 },
      { 2, 2 },
      { 2, 3 },
      { 3, 3 },
    ]
}
```

## LastAsOption

Returns the last item of items if not empty.

```csharp
// example

var numbers = new int[] { 1, 2, 3, 4 };
var last = numbers.LastAsOption();
var hasValue = last.TryGet(out var value); // value == 4; hasValue == true
```
## Match

Returns all matching items of both lists as a tuple of two lists.

```csharp

//example 1
{
   var dates1 = new List<DateTime>
   {
      new (2017, 4, 1),
      new (2017, 5, 2),
      new (2017, 9, 3),
      new (2018, 7, 1),
      new (2019, 4, 1)
   };

   var dates2 = new List<DateTime>
   {
      new (2019, 2, 5),
      new (2019, 6, 1),
      new (2020, 4, 1)
   };

   var (lhs, rhs) = dates1.Match(dates2, dt => new { dt.Day, dt.Month });

   // lhs: [(2017, 4, 1), (2019, 4, 1)], 
   // rhs: [(2020, 4, 1)]
}

//example 2
{
   var dates1 = new List<DateTime>
   {
      new (2017, 4, 1),
      new (2017, 5, 2),
      new (2017, 9, 3),
      new (2018, 7, 1)
   };

   var dates2 = new List<DateTime>
   {
      new (2019, 2, 5),
      new (2019, 6, 1),
      new (2020, 4, 1)
   };

   var (lhs, rhs) = dates1.Match(dates2, dt => dt.Day);

   //lhs: [(2017, 4, 1), (2018, 7, 1)]
   //rhs: [(2019, 6, 1), (2020, 4, 1)]
}
```

## MatchWithOccurrencies

Returns matching items of both lists with their occurrencies.

```csharp
{
   var lhs = new int?[] { 3, 2, 2, 1 };
   var rhs = new int?[] { 1, 3, 4, null, 3 };

   var matching = lhs.MatchWithOccurrencies(rhs).ToArray();
   // matching contains:
   [
      // lhs     rhs
      ((1, 3), (2, 3)),
      ((1, 1), (1, 1)),
   ]
}
```

## MaxBy

Returns the greatest item selected by the selector.

```csharp
// example

var items = new string[] { "A", "ABC", "AB", "ABCD" };

var max = items.MaxBy((a, b) => a.Length > b.Length ? 1 : -1);

// max == "ABCD"
```

## MinBy

Returns the greatest item selected by the selector.

```csharp
// example

var items = new string[] { "A", "ABC", "AB", "ABCD" };

var min = items.MinBy((a, b) => a.Length > b.Length ? 1 : -1);

// min == "A"
```

## MinMax

Returns min and max value. It needs only one iteration cycle.

```csharp  
// example 1
{
   var numbers = new[] { 1, 2, 2, 2, 5, 3, 3, 3, 3, 4 };

   //returns min and max of numbers
   var (min, max) = numbers.MinMax().OrThrow();

   var expected = (1, 5);
   var eq = expected == (min, max); // eq == true
}

// example 2
{
   var dates = new DateOnly[]
   {
      new (2015, 2, 10),
      new (2016, 7, 11),
      new (2017, 3,  5),
      new (2018, 1,  1),
      new (2019, 5, 26),
      new (2020, 4, 13),
   };

   var optional = dates.MinMax(dt => dt.Month);

   var (min, max) = optional.OrThrow();

   var expectedMin = new DateOnly(2018, 1, 1);
   var expectedMax = new DateOnly(2016, 7, 11);
   
   var eq = ((expectedMin, expectedMax) == (min, max)); // eq == true
}
```

## MostFrequent

Returns the elements that occure most frequently.

```csharp
// example 1
{
    var numbers = new[] { 1, 2, 2, 3, 3, 3, 3, 4 };

    var (mostFrequent, count) = numbers.MostFrequent(x => x);

    // (mostFrequent: 3, count: 4)   
}

// example 2
{
    var numbers = new[] { 1, 2, 2, 2, 2, 3, 3, 3, 3, 4 };

    var (mostFrequent, count) = numbers.MostFrequent(x => x);
    
    // (mostFrequent: [2, 3], count: 4)
}
```

## Nth

Returns the item at a specific index as optional.

```csharp
// example 1
{
   var items = new List<int> { 1, 2, 3, 4, 5 };

   var first = items.Nth(0).OrThrow(); // first == 1
   var last  = items.Nth(4).OrThrow(); // last  == 5

   var outLow   = items.Nth(-1); // outLow  == None
   var outHigh  = items.Nth(10); // outHigh == None
}

// example 2
{
   var items = Enumerable.Empty<int>();

   var optional = items.Nth(0); // optional == None

   var eq = optional.IsNone; // eq == true
}
```

## Nths

Returns all items within a range or a set of indices.

```csharp
// example 1
{
   var numbers = new List<int> { 1, 2, 3, 4, 5 };

   var selected = numbers.Nths(1..4); // starts from index 1

   // selected = [2, 3, 4]
}

// example 2
{
   var numbers = new List<int> { 1, 2, 3, 4, 5 };

   var selected = numbers.Nths(2, 4);

   // selected = [3, 5]
}

// example 3
{
   var numbers = new List<int> { 1, 2, 3, 4, 5 };

   var selected = numbers.Nths(index => index % 2 == 0);

   // selected = [1, 3, 5]
}
```

## Occurrencies

Returns all items with their occurrencies.

```csharp
// example

var numbers = new[] { 1, 2, 1, 3, 4, 1, 3, 5 };

var occurrencies = numbers.Occurrencies().ToArray();

// occurrencies contains:
[
   (1, 3),
   (2, 1),
   (3, 2),
   (4, 1),
   (5, 1),
]
```

## OfTypes

Returns all items whose type matches with a list of `types`.

```csharp
// example 1

var items = new object[] { "1", 2, 3.3, "4", 5, 6.6 };

var selected = items.OfTypes(typeof(string), typeof(double)).ToArray();

Assert.AreEqual(4, selected.Length);

var expected = new object[] { "1", 3.3, "4", 6.6 };
```

## OnEach

Calls action on each element.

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

## Pairs

Returns adjacent items as tuples.

```csharp

// example 1

var numbers = Enumerable.Range(0, 5);

var tuples = numbers.Pairs()
                    .ToArray();

// tuples contains:
[
   (0, 1),
   (1, 2),
   (2, 3),
   (3, 4),
]

// example 2: Calls action on all pairs.

var numbers = Enumerable.Range(0, 5);

var strings = numbers.Pairs((lhs, rhs) => $"{lhs}, {rhs}")
                     .ToArray();

// strings contains:
[
   "0, 1",
   "1, 2",
   "2, 3",
   "3, 4",
]
```

## Partition

Partitions items into two lists. If predicate is true the item is added to matching otherwise to notMatching.

```csharp

// example 1
var numbers = Enumerable.Range(1, 10);

var (matching, notMatching) = numbers.Partition(x => x % 2 == 0);

var even = matching.ToArray();    // even: [2, 4, 6, 8, 10]
var odd  = notMatching.ToArray(); // odd:  [1, 3, 5, 7, 9]

// example 2
var numbers = Enumerable.Range(1, 10);

// matching and notMatching are arrays
var (matching, notMatching) = numbers.Partition(x => x % 2 == 0,
                                                x => x.ToArray(),
                                                x => x.ToArray());
```

## Permutations

Creates permutations of a list.

```csharp
 
// example 1
{
   // this example include repetitions
   var numbers = new[] { 1, 2, 3 };

   var permutations = numbers.Permutations(2).ToArray();

   // permutations contains:
   [
      { 1, 1 },
      { 1, 2 },
      { 1, 3 },
      { 2, 1 },
      { 2, 2 },
      { 2, 3 },
      { 3, 1 },
      { 3, 2 },
      { 3, 3 },
   ]
}

// example 2
{
   // this example does not include repetitions
   var numbers = new[] { 1, 2, 3 };

   var permutations = numbers.Permutations(2, repetitions: false).ToArray();
   
   // permutations contains:
   [
      { 1, 2 },
      { 1, 3 },
      { 2, 1 },
      { 2, 3 },
      { 3, 1 },
      { 3, 2 },
   ]
}
```

## PrependIfNotEmpty

Inserts an item at the beginning only if the list is not empty.

## RandomSubset

Returns a random subset of elems.

```csharp
// example 1
{
   var numbers = Enumerable.Range(1, 10);

   var subset = numbers.RandomSubset(2).ToArray();

   // subset example: [5, 3]

   subset = numbers.RandomSubset(2).ToArray();
   // subset example: [2, 9]
}

// example 2
{
   var numbers = Enumerable.Range(1, 10);
   var random = new Random();

   var subset = numbers.RandomSubset(2, random).ToArray();

   // subset example: [7, 6]

   subset = numbers.RandomSubset(2, random).ToArray();
   // subset example: [1, 8]
}
```

## RemoveTail

Removes the last element.

```csharp
// example

var numbers = new int[] { 1, 2, 3, 4 }

var result = numbers.RemoveTail().ToArray();

// result contains: [1, 2, 3]
```

## Replace

- Replaces an item at a specific index.
- Replaces items with a list of tuples (value, index).

```csharp
// example 1
{
   var numbers = Enumerable.Range(1, 5);

   var modified = numbers.Replace(2, 30).ToArray();

   // modified == [1, 2, 30, 4, 5];
}

// example 2
{
   var numbers = Enumerable.Range(1, 5);

   // using tuples (value, index)
   var modified = numbers.Replace(new[] { (1, 20), (3, 40) }).ToArray();

   // modified == [1, 20, 3, 40, 5]
}

// example 3
{
   var numbers = Enumerable.Range(1, 10);

   var modified = numbers.Replace(x => x % 2 = 0, _ => 0, numberOfReplacements: 2).ToArray();

   // modified == [1, 0, 3, 0, 5, 6, 7, 8, 9, 10]
}
```

## SelectError, SelectOk

- Returns a list of `TError` values from a list of `Result<TOk, TError>`.
- Returns a list of `TOk` values from a list of `Result<TOk, TError>`.

```csharp
IEnumerable<Result<int, Exception>> results = FromService();

var oks = results.SelectOk();
var errors = results.SelectError();
```

## SkipUntilSatisfied

Skips items until all predicates match exactly one time, and then returns the remaining elements.

```csharp

var numbers = new[] { 1, 2, 3, 2, 4, 4, 5, 6, 7 };
var predicates = new Func<int, bool>[] { n => n == 2, n => n == 4 };

// if a predicate is fulfilled it is no longer used
var foundNumbers = numbers.SkipUntilSatisfied(predicates).ToArray();

// foundNumbers = [4, 5, 6, 7]
```

## SymmetricDifference

Returns the symmetric difference of two lists.

```csharp

//example 1
{
   var items1 = Enumerable.Range(0, 3);
   var items2 = Enumerable.Range(3, 3);

   // return all items because lists are completely different
   var diff = items1.SymmetricDifference(items2).ToArray();

   //diff == [0, 1, 2, 3, 4, 5]
}

//example 2
{
   var items1 = new List<int> { 1, 2, 3, 4, 5 };
   var items2 = new List<int> { 2, 4, 6 };

   // returns the symmetric difference
   var diff = items1.SymmetricDifference(items2).ToArray();

   //diff == [1, 3, 5, 6]
}

//example 3
{
   var items1 = new int[] { 1, 1, 1, 1 };
   var items2 = new int[] { 1, 1, 2, 2, 3 };

   var diff = items1.SymmetricDifference(items2, considerDuplicates: false).ToArray();

   //diff == [2, 3]
}

//example 4
{
   var items1 = new int[] { 1, 1, 1, 1 };
   var items2 = new int[] { 1, 1, 2, 2, 3 };

   var diff = items1.SymmetricDifference(items2, considerDuplicates: true).ToArray();

   //diff == [1, 1, 2, 2, 3]
}
```

## TakeUntil

Returns elements from a sequence as long as a specified condition is false, and then skips the remaining elements. This is the counterpart to `TakeWhile`.

```csharp

// example 1
{
   var numbers = Enumerable.Range(1, 10);

   var arr = numbers.TakeUntil(x => x == 5).ToArray();

   //arr = [1, 2, 3, 4]
}

// example 2
{
   var numbers = Enumerable.Range(1, 10);

   // includes the item matching the predicate
   var arr = numbers.TakeUntil(x => x == 5, inclusive: true).ToArray();
   
   //arr = [1, 2, 3, 4, 5]
}
```

## TakeUntilSatisfied

Returns items until all predicates match exactly one time.

```csharp

// example

var numbers = new[] { 1, 2, 3, 2, 4, 4, 5, 6, 7 };

var predicates = new Func<int, bool>[] { n => n == 2, n => n == 4, n => n == 6 };

// if a predicate is satisfied it is no longer used
var foundNumbers = numbers.TakeUntilSatisfied(predicates).ToArray();

// foundNumbers: [2, 4, 6]
```
