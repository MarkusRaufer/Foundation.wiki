# MultiMap{TKey, TValue}

Dictionary that supports multiple values per key.

**Definition**
Namespace: Foundation.Collections.Generic

- [MultiMap{TKey, TValue}](#multimaptkey-tvalue)
  - [Add](#add)
  - [Constructor](#constructor)
  - [Contains](#contains)
  - [ContainsValue](#containsvalue)
  - [Count](#count)
  - [GetEnumerator](#getenumerator)
  - [GetFlattenedKeyValues](#getflattenedkeyvalues)
  - [GetFlattenedValues](#getflattenedvalues)
  - [GetKeys](#getkeys)
  - [GetKeyValues](#getkeyvalues)
  - [GetValues](#getvalues)
  - [GetValuesCount(TKey key)](#getvaluescounttkey-key)
  - [KeyCount](#keycount)
  - [Remove(TKey key)](#removetkey-key)
  - [RemoveValue(TValue value)](#removevaluetvalue-value)
  - [TryGetValues](#trygetvalues)

## Add

Adds a `KeyValuePair<TKey, TValue>`. The value is added to the value list of the key.

```csharp

// example

var map = new MultiMap<string, int>();

map.Add("even", 2);
map.Add("even", 4);
map.Add("odd",  1);
map.Add("odd",  3);

// map contains:
{
    { "even", [2, 4] },
    { "odd",  [1, 3] },
}
```

## Constructor

Has same constructors as `Dictionary<TKey, TValue>`. Default collection for values is `List<TValue>`. You can use a different collection for values.

```csharp
// example with HashSet as value collection

// If you want to have duplicates use List{T} for the values otherwise use HashSet{T} for unique values.
// If the number of values of each value collection is big, than HashSet{T} would be faster on searches.
var map = new MultiMap<string, string>(() => new HashSet<string>());
```

## Contains

Checks if key value pair exists.

```csharp

// example

var map = new MultiMap<string, int>();

var eq = map.Contains("even", 4); // eq = true
```

## ContainsValue

Checks if value exists. Searches value for all keys.

```csharp

// example

var map = new MultiMap<string, int>();

map.Add("even", 2);
map.Add("even", 4);
map.Add("odd",  1);
map.Add("odd",  3);

var eq = map.ContainsValue(3); // eq = true
```

## Count

Returns the number of key values.

```csharp
// example

var map = new MultiMap<string, int>
{
    { "1", "one" },
    { "1", "uno" },
    { "2", "two" },
    { "2", "dos" },
    { "3", "three" }
};

var count = map.Count; // count = 5.
```

## GetEnumerator

Returns an enumerator that returns a flat list of key values.

```csharp

// example

var map = new MultiMap<string, int>
{
    { "even", 2 },
    { "even", 4 },
    { "odd",  1 },
    { "odd",  3 }
};

var keyValues = map.ToArray();

//keyValues contains:
[
    { "even", 2 },
    { "even", 4 },
    { "odd", 1 },
    { "odd", 3 },
]
```

## GetFlattenedKeyValues

Returns key values as flat list. If keys is empty it returns all key values.

```csharp

// example

var map = new MultiMap<string, int>
{
    { "1", "one" },
    { "1", "uno" },
    { "2", "two" },
    { "2", "dos" }
};

var items = map.GetFlattenedKeyValues("1").ToArray();

// items contains:
[
    { "1", "one" },
    { "1", "uno" },
]
```

## GetFlattenedValues

Returns a flat list of values. If keys is empty all values are returned.

```csharp

// example

var map = new MultiMap<string, int>
{
    { "1", "one" },
    { "1", "uno" },
    { "2", "two" },
    { "2", "dos" },
    { "3", "three" }
};

var items = map.GetFlattenedValues("1", "3").ToArray();

// items = ["one", "uno", "three" ]
```

## GetKeys

Returns the keys containing the value.

```csharp
// example

var map = new MultiMap<string, int>
{
    { "1", "one" },
    { "1", "uno" },
    { "2", "two" },
    { "2", "dos" }
};

var keys = map.GetKeys("one", "two").ToArray();

// keys = [ "1",  "2"]
```

## GetKeyValues

Returns all keys with their values.

```csharp
// example

var map = new MultiMap<string, int>
{
    { "1", "one" },
    { "1", "uno" },
    { "2", "two" },
    { "2", "dos" }
};

var items = map.GetKeyValues("2").ToArray();

// items = [ { "2", ["two", "dos"] } ]
```

## GetValues

Returns the values of the keys.

```csharp
// example

var map = new MultiMap<string, int>
{
    { "1", "one" },
    { "1", "uno" },
    { "2", "two" },
    { "2", "dos" }
};

var items = map.GetValues("1", "2").ToArray();

// items = ["one", "uno", "two", "dos"]
```

## GetValuesCount(TKey key)

Returns the number of values of the key.

```csharp
// example

var map = new MultiMap<string, int>
{
    { "1", "one" },
    { "1", "uno" },
    { "2", "two" },
    { "2", "dos" },
    { "1", "three" }
};

var count = map.GetValuesCount("1"); // count = 3.
```

## KeyCount

Returns the number of keys.

```csharp
// example

var map = new MultiMap<string, int>
{
    { "1", "one" },
    { "1", "uno" },
    { "2", "two" },
    { "2", "dos" },
    { "3", "three" }
};

var count = map.KeyCount; // count = 3.
```

## Remove(TKey key)

Removes all values from a key.

## RemoveValue(TValue value)

Removes value from all keys.

## TryGetValues

Returns values of key if true otherwise an empty list.

```csharp
// example

var map = new MultiMap<string, int>
{
    { "1", "one" },
    { "1", "uno" },
    { "2", "two" },
    { "2", "dos" }
};

var found = map.TryGetValues("1", out IEnumerable<string> values); // found = true

// values = ["one", "uno"]
```
