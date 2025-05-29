# DictionaryValue{TKey, TValue}

This is an immutable dictionary that enables the comparison of two dictionaries.Using `Equals` compares each element of both dictionaries. `DictionaryValue` acts like a value object.

**Definition**
Namespace: Foundation.Collections.Generic

- [DictionaryValue{TKey, TValue}](#dictionaryvaluetkey-tvalue)
  - [Constructor](#constructor)
  - [Equals](#equals)
  - [GetHashCode](#gethashcode)
  - [New](#new)


## Constructor

```csharp
var keyValues = new Dictionary<string, object>
{
    { "one", 1 },
    { "two", 2 },
    { "three", 3 }
};

var dict = new DictionaryValue<string, object>(keyValues);
```

## Equals

Compares all elements of the array.

```csharp
// example
{
    var keyValues1 = new Dictionary<string, object>
    {
        { "one", 1 },
        { "two", 2 },
        { "three", 3 }
    };

    var keyValues2 = new Dictionary<string, object>
    {
        { "one", 1 },
        { "two", 2 },
        { "four", 3 }
    };

    var dictValue1 = new DictionaryValue<string, object>(keyValues1);
    var dictValue2 = new DictionaryValue<string, object>(keyValues2);

    var eq = dictValue1.Equals(dictValue2); // eq == true
}
```

## GetHashCode

Considers all elements of the array.

```csharp
// example

var keyValues1 = new Dictionary<string, object>
    {
        { "one", 1 },
        { "two", 2 },
        { "three", 3 }
    };

    var keyValues2 = new Dictionary<string, object>
    {
        { "one", 1 },
        { "two", 2 },
        { "four", 3 }
    };

    var dictValue1 = new DictionaryValue<string, object>(keyValues1);
    var dictValue2 = new DictionaryValue<string, object>(keyValues2);

var eq = dictValue1.GetHashCode() == dictValue2.GetHashCode(); // eq == true
```

## New

Creates a new DictionaryValue using type inference.

```csharp
var keyValues = new Dictionary<string, object>
{
    { "one", 1 },
    { "two", 2 },
    { "three", 3 }
};

var dict = DictionaryValue.New(keyValues);
```