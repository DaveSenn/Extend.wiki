# IEnumerableTEx
 Class containing some extension methods for [System.Collections.Generic.IEnumerable{T1}](System.Collections.Generic.IEnumerableT1).

*  [AnyAndNotNull{Tm1}(Collections.Generic.IEnumerable{Tm1})](#584788062)
*  [AnyAndNotNull{Tm1}(Collections.Generic.IEnumerable{Tm1},Func{Tm1,Boolean})](#29395429)
*  [ContainsAll{Tm1}(Collections.Generic.IEnumerable{Tm1},Tm1[])](#-429916444)
*  [ContainsAll{Tm1}(Collections.Generic.IEnumerable{Tm1},Collections.Generic.IEnumerable{Tm1})](#1921831925)
*  [ContainsAny{Tm1}(Collections.Generic.IEnumerable{Tm1},Tm1[])](#-645244619)
*  [ContainsAny{Tm1}(Collections.Generic.IEnumerable{Tm1},Collections.Generic.IEnumerable{Tm1})](#2057065166)
*  [Distinct{Tm1, Tm2}(Collections.Generic.IEnumerable{Tm1},Func{Tm1,Tm2})](#746255653)
*  [EnsureNotNull{Tm1}(Collections.Generic.IEnumerable{Tm1})](#-1977714460)
*  [ForEach{Tm1}(Collections.Generic.IEnumerable{Tm1},Action{Tm1,Int32})](#-1895630639)
*  [ForEach{Tm1}(Collections.Generic.IEnumerable{Tm1},Action{Tm1})](#-457834325)
*  [ForEachReverse{Tm1}(Collections.Generic.IEnumerable{Tm1},Action{Tm1})](#2141259264)
*  [IsNotNullOrEmpty{Tm1}(Collections.Generic.IEnumerable{Tm1})](#1136191353)
*  [IsNullOrEmpty{Tm1}(Collections.Generic.IEnumerable{Tm1})](#-1851601598)
*  [Many{Tm1}(Collections.Generic.IEnumerable{Tm1})](#-389269301)
*  [Many{Tm1}(Collections.Generic.IEnumerable{Tm1},Func{Tm1,Boolean})](#-925046718)
*  [MinimumOf{Tm1}(Collections.Generic.IEnumerable{Tm1},Int32)](#-906673204)
*  [MinimumOf{Tm1}(Collections.Generic.IEnumerable{Tm1},Int32,Func{Tm1,Boolean})](#1037932610)
*  [NotAny{Tm1}(Collections.Generic.IEnumerable{Tm1})](#-1516654134)
*  [NotAny{Tm1}(Collections.Generic.IEnumerable{Tm1},Func{Tm1,Boolean})](#-1571080830)
*  [Randomize{Tm1}(Collections.Generic.IEnumerable{Tm1})](#1438150263)
*  [SpecificationForItems{Tm1}(Collections.Generic.IEnumerable{Tm1},Func{Tm1,Boolean},String)](#1581697031)
*  [StringJoin{Tm1}(Collections.Generic.IEnumerable{Tm1},String)](#142397860)
*  [TakeUntil{Tm1}(Collections.Generic.IEnumerable{Tm1},Func{Tm1,Boolean})](#950328166)
*  [ToDictionary{Tm1, Tm2}(Collections.Generic.IEnumerable{Linq.IGrouping{Tm1,Tm2}})](#-1830696088)
*  [ToObservableCollection{Tm1}(Collections.Generic.IEnumerable{Tm1})](#59560443)
*  [Where{Tm1}(Collections.Generic.IEnumerable{Tm1},PortableExtensions.ISpecification{Tm1})](#1274691174)
*  [WhereIf{Tm1}(Collections.Generic.IEnumerable{Tm1},Boolean,Func{Tm1,Boolean})](#-430395823)
*  [WhereIf{Tm1}(Collections.Generic.IEnumerable{Tm1},Boolean,Func{Tm1,Int32,Boolean})](#-828808920)
*  [WhereNot{Tm1}(Collections.Generic.IEnumerable{Tm1},PortableExtensions.ISpecification{Tm1})](#169363131)

# Methods

### AnyAndNotNull{Tm1}(Collections.Generic.IEnumerable{Tm1})
<a name="584788062" />

 Checks if the given IEnumerable is not null and contains some items.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable to act on. |
 Returns true if the IEnumerable is not null or empty, otherwise false.

### AnyAndNotNull{Tm1}(Collections.Generic.IEnumerable{Tm1},Func{Tm1,Boolean})
<a name="29395429" />

 Checks if the given IEnumerable is not null and contains some items
                which mates the given predicate.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable to act on. |
| predicate | Func{Tm1,Boolean} |  The predicate. |
 Returns true if the IEnumerable is not null or empty, otherwise false.

### ContainsAll{Tm1}(Collections.Generic.IEnumerable{Tm1},Tm1[])
<a name="-429916444" />

 s
                Checks if the IEnumerable contains all given values.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable to act on. |
| values | Tm1[] |  The values to search for. |
 Returns true if the IEnumerable contains all given values, otherwise false.

### ContainsAll{Tm1}(Collections.Generic.IEnumerable{Tm1},Collections.Generic.IEnumerable{Tm1})
<a name="1921831925" />

 s
                Checks if the IEnumerable contains all values of the given IEnumerable.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable to act on. |
| values | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable containing the values to search for. |
 Returns true if the IEnumerable contains all given values, otherwise false.

### ContainsAny{Tm1}(Collections.Generic.IEnumerable{Tm1},Tm1[])
<a name="-645244619" />

 Checks if the IEnumerable contains any of the given values.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable to act on. |
| values | Tm1[] |  The values to search for. |
 Returns true if the IEnumerable contains any of the given values, otherwise false.

### ContainsAny{Tm1}(Collections.Generic.IEnumerable{Tm1},Collections.Generic.IEnumerable{Tm1})
<a name="2057065166" />

 Checks if the IEnumerable contains any of the values of the given IEnumerable.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable to act on. |
| values | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable containing the values to search for. |
 Returns true if the IEnumerable contains any of the values of the given IEnumerable,
                otherwise false.

### Distinct{Tm1, Tm2}(Collections.Generic.IEnumerable{Tm1},Func{Tm1,Tm2})
<a name="746255653" />

 Returns all unique items, based on the given predicate.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable. |
| predicate | Func{Tm1,Tm2} |  The Predicate. |


### EnsureNotNull{Tm1}(Collections.Generic.IEnumerable{Tm1})
<a name="-1977714460" />

 Ensures that the given [System.Collections.Generic.IEnumerable{T1}](System.Collections.Generic.IEnumerableT1) is not null.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable. |
 Returns the given IEnumerable if it's not null, otherwise an empty array of type T.

### ForEach{Tm1}(Collections.Generic.IEnumerable{Tm1},Action{Tm1,Int32})
<a name="-1895630639" />

 Performs the specified action on each object in the given enumerable.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The enumerable containing all the items. |
| action | Action{Tm1,Int32} |  The action to perform on each item of the given enumerable.
                The action takes a item of the given enumerable and it's index as parameter. |


### ForEach{Tm1}(Collections.Generic.IEnumerable{Tm1},Action{Tm1})
<a name="-457834325" />

 Performs the specified action on each object in the given enumerable.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The enumerable containing all the items. |
| action | Action{Tm1} |  The action to perform on each item of the given enumerable. |


### ForEachReverse{Tm1}(Collections.Generic.IEnumerable{Tm1},Action{Tm1})
<a name="2141259264" />

 Executes the given action for each item in the IEnumerable in a reversed order.

> **Remarks** It's save to remove items from the IEnumerable within the loop. 

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable to act on. |
| action | Action{Tm1} |  The action to execute for each item in the IEnumerable. |


### IsNotNullOrEmpty{Tm1}(Collections.Generic.IEnumerable{Tm1})
<a name="1136191353" />

 Checks if the collection is not empty or null.

|Name|Type|Description|
|:---|:---|:----------|
| collection | Collections.Generic.IEnumerable{Tm1} |  The collection to check. |
 Returns true if the collection is not empty or null, otherwise false.

### IsNullOrEmpty{Tm1}(Collections.Generic.IEnumerable{Tm1})
<a name="-1851601598" />

 Checks if the enumerable is empty or null.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The enumerable to check. |
 Returns true if the enumerable is empty or null, otherwise false.

### Many{Tm1}(Collections.Generic.IEnumerable{Tm1})
<a name="-389269301" />

 Gets whether the IEnumerable contains more than one item.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable. |
 Returns true if the IEnumerable contains more than one item, otherwise false.

### Many{Tm1}(Collections.Generic.IEnumerable{Tm1},Func{Tm1,Boolean})
<a name="-925046718" />

 Gets whether the IEnumerable contains more than one item matching the given predicate.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable. |
| predicate | Func{Tm1,Boolean} |  The predicate. |
 Returns true if the IEnumerable contains more than one item matching the given predicate, otherwise false.

### MinimumOf{Tm1}(Collections.Generic.IEnumerable{Tm1},Int32)
<a name="-906673204" />

 Gets whether the IEnumerable contains at least the specified number of items.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable. |
| count | Int32 |  The minimum number of items. |
 Returns true if the IEnumerable contains at least the specified number of items, otherwise false.

### MinimumOf{Tm1}(Collections.Generic.IEnumerable{Tm1},Int32,Func{Tm1,Boolean})
<a name="1037932610" />

 Gets whether the the IEnumerable contains at least the specified number of items matching the specified predicate.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable. |
| count | Int32 |  The minimum number of items. |
| predicate | Func{Tm1,Boolean} |  The predicate. |
 Returns true if the IEnumerable contains at least the specified number of items matching the specified
                predicate, otherwise false.

### NotAny{Tm1}(Collections.Generic.IEnumerable{Tm1})
<a name="-1516654134" />

 Determines whether the given IEnumerable contains no items, or not.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable to check. |
 Returns true if the IEnumerable doesn't contain any items, otherwise false.

### NotAny{Tm1}(Collections.Generic.IEnumerable{Tm1},Func{Tm1,Boolean})
<a name="-1571080830" />

 Determines whether the given IEnumerable contains no items matching the given predicate, or not.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable to check. |
| predicate | Func{Tm1,Boolean} |  The predicate. |
 Returns true if the IEnumerable doesn't contain any items, otherwise false.

### Randomize{Tm1}(Collections.Generic.IEnumerable{Tm1})
<a name="1438150263" />

 Orders the items in the IEnumerable randomly.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable. |


### SpecificationForItems{Tm1}(Collections.Generic.IEnumerable{Tm1},Func{Tm1,Boolean},String)
<a name="1581697031" />

 Creates a specification with the given condition and message.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The enumerable to create the expression on. |
| expression | Func{Tm1,Boolean} |  An expression determining whether an object matches the specification or not. |
| message | String |  An error messaged, returned when an object doesn't match the specification. |
 Returns a specification with the given condition and message.

### StringJoin{Tm1}(Collections.Generic.IEnumerable{Tm1},String)
<a name="142397860" />

 Concatenates all the elements of a IEnumerable, using the specified separator between each element.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  An IEnumerable that contains the elements to concatenate. |
| separator | String |  The string to use as a separator.
                The separator is included in the returned string only if the given IEnumerable has more than one item. |
 A string that consists of the elements in the IEnumerable delimited by the separator string.
                If the given IEnumerable is empty, the method returns String.Empty.

### TakeUntil{Tm1}(Collections.Generic.IEnumerable{Tm1},Func{Tm1,Boolean})
<a name="950328166" />

 Takes items from the given IEnumerable until the first item matches the specified predicate.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable. |
| predicate | Func{Tm1,Boolean} |  The predicate. |
 Returns the items from the start of the IEnumerable until the first item matching the predicate.

### ToDictionary{Tm1, Tm2}(Collections.Generic.IEnumerable{Linq.IGrouping{Tm1,Tm2}})
<a name="-1830696088" />

 Converts the IEnumerable containing the groupings into a Dictionary of those groupings.

|Name|Type|Description|
|:---|:---|:----------|
| groupings | Collections.Generic.IEnumerable{Linq.IGrouping{Tm1,Tm2}} |  The enumeration of groupings from a GroupBy() clause. |
 Returns a dictionary of groupings such that the key of the dictionary is TKey type and the value is List of
                TValue type.

### ToObservableCollection{Tm1}(Collections.Generic.IEnumerable{Tm1})
<a name="59560443" />

 Converts the given IEnumerable to a ObservableCollection.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable. |
 The given IEnumerable as ObservableCollection.

### Where{Tm1}(Collections.Generic.IEnumerable{Tm1},PortableExtensions.ISpecification{Tm1})
<a name="1274691174" />

 Returns all items of the given enumerable which satisfy the given specification.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The enumerable. |
| specification | PortableExtensions.ISpecification{Tm1} |  The specification. |
 Returns the items which satisfy the given specification.

### WhereIf{Tm1}(Collections.Generic.IEnumerable{Tm1},Boolean,Func{Tm1,Boolean})
<a name="-430395823" />

 Performs a where predicate on the IEnumerable, if the given condition is true,
                otherwise returns all items of the IEnumerable.

|Name|Type|Description|
|:---|:---|:----------|
| source | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable containing the items. |
| condition | Boolean |  The condition determining whether the where predicate gets applied or not. |
| predicate | Func{Tm1,Boolean} |  The where predicate. |
 Returns the result of the predicate if the condition is true, otherwise the source IEnumerable.

### WhereIf{Tm1}(Collections.Generic.IEnumerable{Tm1},Boolean,Func{Tm1,Int32,Boolean})
<a name="-828808920" />

 Performs a where predicate on the IEnumerable, if the given condition is true,
                otherwise returns all items of the IEnumerable.

|Name|Type|Description|
|:---|:---|:----------|
| source | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable containing the items. |
| condition | Boolean |  The condition determining whether the where predicate gets applied or not. |
| predicate | Func{Tm1,Int32,Boolean} |  The where predicate. |
 Returns the result of the predicate if the condition is true, otherwise the source IEnumerable.

### WhereNot{Tm1}(Collections.Generic.IEnumerable{Tm1},PortableExtensions.ISpecification{Tm1})
<a name="169363131" />

 Returns all items of the given enumerable which doesn't satisfy the given specification.

|Name|Type|Description|
|:---|:---|:----------|
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The enumerable. |
| specification | PortableExtensions.ISpecification{Tm1} |  The specification. |
 Returns the items which doesn't satisfy the given specification.