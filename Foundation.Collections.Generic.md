<img style="width: 25%; float: right" src="foundation_logo_colored.png"/>

# Foundation.Collections.Generic

This corresponds to the .NET namespace counterpart System.Collections.Generic.

## Collections
Collections with the postfix `Value` act like a value object in `DDD` (domain-driven design). E.g.`ArrayValue` is an immutable array that can be compared with another `ArrayValue`. By using `Equals` each element of the collection is compared. `GetHashCode` considers all elements of the collection.

Collections | Description                                                 
----------- | -----------
[ArrayValue{T}](Foundation.Collections.Generic/ArrayValue.md) | Immutable array that compares each element on `Equals`.
CollectionValue{T} | unordered collection that compares each element on `Equals`.
CountedHashSet{T} | HashSet that counts all equal items added. If same item is added again the counter is incremented.
[DictionaryValue{TKey, TValue}](Foundation.Collections.Generic/dictionary-value.md) | Immutable dictionary that compares each element on `Equals`.
EquatableCollection{T} | unordered collection considers the equality of all elements on `Equals`.
EquatableDictionary{TKey, TValue} | This dictionary considers the equality of all keys and values `Equals`. The position of the elements are ignored.
[EquatableHashSet{T}](Foundation.Collections.Generic/EquatableHashSet.md) | This hash set considers the equality of all elements `Equals`. The position of the elements are ignored.
EquatableList{T} | This list considers the equality of all elements and their positions.
FixedKeysDictionary{TKey, TValue} | Dictionary with immutable keys.
HashMap{TKey, TValue} | This dictionary has unique keys and values. Each key and each value exist only once.
HashMapValue{TKey, TValue} | This is an immutable `HashMap`. Using `Equals` considers the equality of all keys and values.
HashSetValue{T} | Immutable unordered collection that includes only unique values and considers the equality and number of all elements `Equals`.
[ListValue{T}](Foundation.Collections.Generic/ListValue.md) | Immutable list that compares each element on `Equals`.
[MultiValueMap{TKey, TValue}](Foundation.Collections.Generic/MultiValueMap.md) | Dictionary that supports multiple values per key.
[NonEmptyArrayValue{T}](Foundation.Collections.Genericc/NonEmptyArrayValue.md)  | Immutable array that cannot be empty.
NonEmptyCollectionValue{T} | Immutable unordered collection that considers the equality of each element on `Equals`.
[NonEmptyDictionaryValue{TKey, TValue}](Foundation.Collections.Generic/non-empty-dictionary-value.md) | Immutable dictionary that cannot be empty.
[NonEmptySetValue{T}](Foundation.Collections.Generic/NonEmptyUniqueValues.md) | Same as `UniqueValues` but throws an exception if trying to create an empty. 
SortedList{T} | A sorted list implementation that supports duplicates.
SortedSetX{T} | A sorted set that can be filtered by a lambda expression.

Extensions | Description                                                 
--- | ---
[EnumerableConditionals](Foundation.Collections.Generic/EnumerableConditionals.md) | Extends `IEnumerable<T>` with ***LINQ*** like conditionals functions.
[EnumerableEvents](Foundation.Collections.Generic/EnumerableEvents.md) | Extends `IEnumerable<T>` with ***LINQ*** like events.
[RangeExtensions](Foundation.Collections.Generic/EnumerableEx.md) | Extends `System.Range`.
[EnumerableExtensions](Foundation.Collections.Generic/EnumerableExtensions.md) | Extends `IEnumerable<T>` with ***LINQ*** like functionalities.
[EnumerableTransformations](Foundation.Collections.Generic/EnumerableTransformations.md) | Extends `IEnumerable<T>` with ***LINQ*** like transformations.

Types | Description
----- | -----------
[Ordinal](Foundation.Collections.Generic/Ordinal.md) | Represents a value with an ordinal position of a list.