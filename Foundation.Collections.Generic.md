<img src="foundation_logo_colored.png" alt="Logo" width="150" align="right"/>

# Foundation.Collections.Generic

TThis contains types which correspond to the .NET namespace `System.Collections.Generic`.

- [Foundation.Collections.Generic](#foundationcollectionsgeneric)
  - [Collections](#collections)
    - [Lists](#lists)
    - [Dictionaries](#dictionaries)
  - [Extensions](#extensions)
  - [Types](#types)


## Collections

Collections with the postfix `Value` act like a value object in `DDD` (domain-driven design). E.g.`ArrayValue` is an immutable array that can be compared with another `ArrayValue`. By using `Equals` each element of the collection is compared as well as the position of each element. `GetHashCode` considers all elements of the collection. This is important when you are using records with collection properties. Using standard .NET collections as property of a record makes that record invalid.

### Lists

Lists | Description                                                 
----------- | -----------
[[ArrayValue{T}]] | Immutable array that compares each element on `Equals`.
[[CircularArray{T}]] | A circular array with a fixed size. If capacity reached, older elements will be overwritten.
CollectionValue{T} | Immutable, unordered collection that compares each element on `Equals`. The position is ignored.
CountedHashSet{T} | HashSet that counts all equal items added. If same item is added again the counter is incremented.
EquatableCollection{T} | unordered collection compares all elements on `Equals`.
EquatableDictionary{TKey, TValue} | A dictionary that compares all keys and values on `Equals`.
[[EquatableHashSet{T}]] | This hash set that compares all elements on `Equals`. The position of the elements are ignored.
EquatableList{T} | This list considers the equality of all elements and their positions.
HashSetValue{T} | Immutable unordered collection that includes only unique values and considers the equality and number of all elements `Equals`.
[[ListValue{T}]] | Immutable list that compares each element and its position on `Equals`.
[[NonEmptyArrayValue{T}]] | Immutable array that cannot be empty.
NonEmptyCollectionValue{T} | Immutable unordered collection that considers the equality of each element on `Equals`.
[[NonEmptySetValue{T}]] | Same as `HashSetValue` but throws an exception if trying to create an empty one. 
[[SortedList{T}]] | A sorted list implementation that supports duplicates.
SortedSetX{T} | A sorted set that can be filtered by a lambda expression.

### Dictionaries

Dictionaries | Description                                                 
----------- | -----------
[[DictionaryValue{TKey, TValue}]] | Immutable dictionary that compares each element on `Equals`.
EquatableDictionary{TKey, TValue} | This dictionary considers the equality of all keys and values `Equals`. The position of the elements are ignored.
FixedKeysDictionary{TKey, TValue} | Dictionary with immutable keys.
HashMap{TKey, TValue} | This dictionary has unique keys and values. Each key and each value exist only once.
HashMapValue{TKey, TValue} | This is an immutable `HashMap`. Using `Equals` considers the equality of all keys and values.
[[MultiMap{TKey, TValue}]] | Dictionary that supports multiple values per key.
[[NonEmptyDictionaryValue{TKey, TValue}]] | Immutable dictionary that cannot be empty.

## Extensions
Extensions | Description                                                 
--- | ---
[[EnumerableConditionals]] | Extends `IEnumerable<T>` with ***LINQ*** like conditionals functions.
[[EnumerableEvents]] | Extends `IEnumerable<T>` with ***LINQ*** like events.
[[EnumerableExtensions]] | Extends `IEnumerable<T>` with ***LINQ*** like functionalities.
[[EnumerableTransformations]] | Extends `IEnumerable<T>` with ***LINQ*** like transformations.
[[RangeExtensions]] | Extends `System.Range`.

## Types
Types | Description
----- | -----------
[[Ordinal]] | Represents a value with an ordinal position of a list.