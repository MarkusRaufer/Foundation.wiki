# EnumerableEx

Extends static `Enumerable` with **LINQ** like functionalities.

**Definition**
Namespace: Foundation.Collections.Generic

[TOC]

Some examples:

## Generator
  
Creates an endless number of elements.

## Range

Generates a sequence of values between minimum and maximum. The number of elements is not neede. The `LINQ` version only supports integers.
This `Range` supports: `char`, `decimal`, `double`, `DateOnly`, `DateTime`, `int`, `long`.

```csharp

// example
{
   var numbers = EnumerableEx.Range(234, 763); // no number of elements needed.

   var reals = EnumerableEx.Range(23.4, 76.3, 1.0); // no number of elements needed.
}
```
 