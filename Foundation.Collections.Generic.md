<img src="https://github.com/MarkusRaufer/Foundation/assets/22823552/30acfc28-1d22-4554-b818-3542ca996a76" width="20%" align="right"/>

# Foundation.Collections.Generic

This corresponds to the .NET namespace counterpart System.Collections.Generic.

## Value Collections
Collections which the postfix `Value` like `ArrayValue` act like immutable values that can be compared. By using `Equals` each element of the collection is compared. `GetHashCode` considers all elements of the collection.

Value Collections | Description                                                 
--- | ---
[ArrayValue](Foundation.Collections.Generic/ArrayValue.md) | Immutable array that compares each element on `Equals`.
CollectionValue | unordered collection that compares each element on `Equals`.
CountedHashSet | HashSet that counts all equal items added. If same item is added again the counter is incremented.
[DictionaryValue](Foundation.Collections.Generic/dictionary-value.md) | Immutable dictionary that compares each element on `Equals`.
EquatableCollection | unordered collection considers the equality of all elements on `Equals`.
EquatableDictionary | This dictionary considers the equality of all keys and values `Equals`. The position of the elements are ignored.
[EquatableHashSet](Foundation.Collections.Generic/EquatableHashSet.md) | This hash set considers the equality of all elements `Equals`. The position of the elements are ignored.
EquatableList | This list considers the equality of all elements and their positions.
FixedKeysDictionary | Dictionary with immutable keys.
[ListValue](Foundation.Collections.Generic/ListValue.md) | Immutable list that compares each element on `Equals`.
MultiKeyMap | Dictionary that allows duplicate keys.
[MultiValueMap](Foundation.Collections.Generic/MultiValueMap.md) | Dictionary that supports multiple values per key.
[NonEmptyArrayValue](Foundation.Collections.Genericc/NonEmptyArrayValue.md)  | Immutable array that cannot be empty.
NonEmptyCollectionValue | Immutable unordered collection that considers the equality of each element on `Equals`.
[NonEmptyDictionaryValue](Foundation.Collections.Generic/non-empty-dictionary-value.md) | Immutable dictionary that cannot be empty.
[NonEmptySetValue](Foundation.Collections.Generic/NonEmptyUniqueValues.md) | Same as `UniqueValues` but throws an exception if trying to create an empty. 
SortedList<T> | A sorted list implementation that supports duplicates.
SortedSetX<T> | A sorted set that can be filtered by a lambda expression.
UniqueValues | Immutable unordered collection that includes only unique values and considers the equality and number of all elements `Equals`.

Extensions | Description                                                 
--- | ---
[EnumerableConditionals](Foundation.Collections.Generic/EnumerableConditionals.md) | Extends `IEnumerable<T>` with ***LINQ*** like conditionals functions.
[EnumerableEvents](Foundation.Collections.Generic/EnumerableEvents.md) | Extends `IEnumerable<T>` with ***LINQ*** like events.
[EnumerableEx](Foundation.Collections.Generic/EnumerableEx.md) | Extends static Enumerable with ***LINQ*** like functionalities.
[EnumerableExtensions](Foundation.Collections.Generic/EnumerableExtensions.md) | Extends `IEnumerable<T>` with ***LINQ*** like functionalities.
[EnumerableTransformations](Foundation.Collections.Generic/EnumerableTransformations.md) | Extends `IEnumerable<T>` with ***LINQ*** like transformations.

Types | Description
--- | ---
[Ordinal](Foundation.Collections.Generic/Ordinal.md) | Represents a value with an ordinal position of a list.