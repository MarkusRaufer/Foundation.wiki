<img src="foundation_logo_colored.png" alt="Logo" width="150" align="right"/>
# Foundation.Buffers

Everything about performant buffer access using Spans.

[TOC]

## CharSplitEnumerator

Splits a string but doesn't use substrings instead uses `ReadOnlySpans` which is a lot more memory efficient.

```
// example

var span = "123.4567.89".AsSpan();

var sut = new CharSplitEnumerator(span, '.');

sut.MoveNext();
var current = sut.Current; // current == ReadOnlySpan "123";

sut.MoveNext();
current = sut.Current; // current == ReadOnlySpan "4567";

sut.MoveNext();
current = sut.Current; // current == ReadOnlySpan "89");
```

## IndexSplitEnumerator

Splits a string into parts by using indices and lengths. An index means where to split the string and the lenght means how many characters starting from index.

```
// example 

var span = "123.4567.89".AsSpan();

var sut = new IndexSplitEnumerator<char>(span, new[] {(0, 3), (4, 4), (9, 2)});

sut.MoveNext();
var current = sut.Current; // current == ReadOnlySpan "123";

sut.MoveNext();
current = sut.Current; // current == ReadOnlySpan "4567";

sut.MoveNext();
current = sut.Current; // current == ReadOnlySpan "89";
```

## LineSplitEnumerator

Splits a text into lines. The lines are represented by `ReadOnlySpan`s.

```
// example

var str = "this\nis\na\ntest";
var sut = new LineSplitEnumerator(str.AsSpan());
var enumerator = sut.GetEnumerator();

enumerator.MoveNext();
var line = enumerator.Current; // current == ReadOnlySpan "this"

enumerator.MoveNext();
line = enumerator.Current; // current == ReadOnlySpan "is"

enumerator.MoveNext();
line = enumerator.Current; // current == ReadOnlySpan "a"

enumerator.MoveNext();
var line = enumerator.Current; // current == ReadOnlySpan "test";
```

## ReadOnlyMemoryExtensions

### **IndicesFromEnd**
Returns all indices of the found value starting from the end.

```
var str = "ADDDDD".AsMemory();
var indexes = str.IndicesFromEnd("DD".AsMemory()).ToArray();

// indexes[0] == 4
// indexes[1] == 3
// indexes[2] == 2
// indexes[3] == 1
```
### **IndicesOf**
Returns the indices of a search buffer.

```
var str = "ABCDABCD".AsMemory();
var indexes = str.IndicesOf("BC".AsMemory()).ToArray();

// indexes[0] == 1
// indexes[1] == 5
```
### **IndicesOfAny**
Returns tuples of selectors with the found indices.
```
// example

var numbers = "dad of dads".AsMemory();
var selectors = new[] { "dad".AsMemory(), "d".AsMemory() };

var indexes = numbers.IndicesOfAny(selectors).ToArray();

// indexes[0] == (selector: 0, index: 0)
// indexes[1] == (selector: 1, index: 0)
// indexes[2] == (selector: 1, index: 2)
// indexes[3] == (selector: 0, index: 7)
// indexes[4] == (selector: 1, index: 7)
// indexes[5] == (selector: 1, index: 9)
```