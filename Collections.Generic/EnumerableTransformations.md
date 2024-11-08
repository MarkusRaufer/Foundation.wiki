# EnumerableTransformations

Extends `IEnumerable<T>` with **LINQ** like transformations.

**Definition**
Namespace: Foundation.Collections.Generic

- [EnumerableTransformations](#enumerabletransformations)
  - [SplitIntoStreams](#splitintostreams)
  - [ToBreakable](#tobreakable)
  - [ToDualOrdinalStreams](#todualordinalstreams)
  - [ToMultiMap](#tomultimap)
  - [ToOneToMany](#toonetomany)
  - [ToOneToOne](#toonetoone)
  - [ToOptions{T, TResult}](#tooptionst-tresult)
  - [ToOrdinals](#toordinals)
  - [ToReadOnlyCollection](#toreadonlycollection)

Some examples:

## SplitIntoStreams

Splits a stream into multiple new streams. For each predicate an extra stream.

```csharp
var numbers = Enumerable.Range(1, 20);

var streams = numbers.SplitIntoStreams(new Func<int, bool>[]
{
    x => x % 2 == 0,
    x => x % 5 == 0,
    x => x % 3 == 0,
    x => x % 10 == 0
}).ToArray();

// streams.Length == 4
// streams[0] == [2, 4, 6, 8, 10, 12, 14, 16, 18 20]
// streams[1] == [5, 10, 15, 20]
// streams[2] == [3, 6, 9, 12, 15, 18]
// streams[3] == [10, 20]
```
## ToBreakable

Makes the enumerable interruptible. This can be used for nested foreach loops.

```csharp

// example 1
{
   var items1 = Enumerable.Range(1, 3);
   var items2 = Enumerable.Range(1, 3);
   var items3 = Enumerable.Range(1, 3);
   var i1 = 0;
   var i2 = 0;
   var i3 = 0;
   foreach (var item1 in items1)
   {
      var stop = ObservableValue.Create(false);
      i1++;
      foreach (var item2 in items2.ToBreakable(ref stop))
      {
         i2++;
         foreach (var item3 in items3.ToBreakable(ref stop))
         {
            i3++;
            if (item3 == 2) stop.Value = true;
         }
      }
   }

   //i1 = 3, i2 = 3, i3 = 6
}
// example 2
{
    var items1 = Enumerable.Range(0, 3);
    var items2 = Enumerable.Range(0, 3);
    var items3 = Enumerable.Range(0, 3);

    var stop = ObservableValue.Create(false);
    var stopAll = ObservableValue.Create(false);

    foreach (var item1 in items1.ToBreakable(ref stopAll))
    {
        foreach (var item2 in items2.ToBreakable(ref stop)
                                    .ToBreakable(ref stopAll))
        {
            foreach (var item3 in items3.ToBreakable(ref stop)
                                        .ToBreakable(ref stopAll))
            {
                if (item1 == 0 && item3 == 1) 
                    stop.Value = true;

                if (item2 == 1)
                    stopAll.Value = true;
            }
        }
    }
}

```

## ToDualOrdinalStreams

Splits a stream into two streams and returns it as a new `DualOrdinalStreams`. Matching items are added to the right stream. If `isExhaustive` is true, matching items are not added to the left stream.

```csharp

//example

var numbers = Enumerable.Range(1, 15);

var all = numbers.ToDualOrdinalStreams(n => 0 == n % 15, _ => "FizzBuzz", isExhaustive: true)
                 .AddToRight(n => 0 == n % 3, _ => "Fizz", isExhaustive: true)
                 .AddToRight(n => 0 == n % 5, _ => "Buzz", isExhaustive: true)
                 .MergeStreams(n => n.ToString())
                 .ToArray();

// all contains:
[
   "1",
   "2", 
   "Fizz", 
   "4", 
   "Buzz", 
   "Fizz", 
   "7", 
   "8", 
   "Fizz", 
   "Buzz", 
   11, 
   "Fizz", 
   13, 
   14, 
   "FizzBuzz"
]
```

## ToMultiMap

Creates a [[MultiMap{TKey, TValue}]] from an enumerable.

## ToOneToMany

Creates from a list with duplicate keys (**n : m** => relationship) a list with unique keys and multiple values (**1 : n** => relationship).

## ToOneToOne

Normalizes a one to many collection (**n : m** => relationship) to one to one (**1 : n** => relationship).

## ToOptions{T, TResult}

Transforms items from T to `Option<TResult>`. If T could not transformed to TResult a `Option.None` is returned. See also [Option{T}](https://github.com/MarkusRaufer/Foundation/wiki/Foundation/Foundation.md#Option{T}).
## ToOrdinals

Transforms items to a list of [[Ordinal]]. Which are tuples containing the ordinal position an value.

## ToReadOnlyCollection

Transforms an enumerable to a `IReadONlyCollection`.
