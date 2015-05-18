# CollectionTEx
 Class containing some extension methods for [System.Collections.Generic.ICollection{T1}](System.Collections.Generic.ICollectionT1).

*  [AddIf{Tm1}(Collections.Generic.ICollection{Tm1},Func{Tm1,Boolean},Tm1)](#127499854)
*  [AddIfNotContains{Tm1}(Collections.Generic.ICollection{Tm1},Tm1)](#122945414)
*  [AddRange{Tm1}(Collections.Generic.ICollection{Tm1},Tm1[])](#-668660737)
*  [AddRange{Tm1}(Collections.Generic.ICollection{Tm1},Collections.Generic.IEnumerable{Tm1})](#1325110222)
*  [AddRangeIf{Tm1}(Collections.Generic.ICollection{Tm1},Func{Tm1,Boolean},Tm1[])](#1202131140)
*  [AddRangeIf{Tm1}(Collections.Generic.ICollection{Tm1},Func{Tm1,Boolean},Collections.Generic.IEnumerable{Tm1})](#-561760156)
*  [AddRangeIfNotContains{Tm1}(Collections.Generic.ICollection{Tm1},Tm1[])](#880024894)
*  [AddRangeIfNotContains{Tm1}(Collections.Generic.ICollection{Tm1},Collections.Generic.IEnumerable{Tm1})](#-872475275)
*  [RemoveIf{Tm1}(Collections.Generic.ICollection{Tm1},Tm1,Func{Tm1,Boolean})](#1235057840)
*  [RemoveRange{Tm1}(Collections.Generic.ICollection{Tm1},Tm1[])](#-225967835)
*  [RemoveRange{Tm1}(Collections.Generic.ICollection{Tm1},Collections.Generic.IEnumerable{Tm1})](#-22317117)
*  [RemoveRangeIf{Tm1}(Collections.Generic.ICollection{Tm1},Func{Tm1,Boolean},Tm1[])](#1712475884)
*  [RemoveRangeIf{Tm1}(Collections.Generic.ICollection{Tm1},Func{Tm1,Boolean},Collections.Generic.IEnumerable{Tm1})](#-925944030)

# Methods

### AddIf{Tm1}(Collections.Generic.ICollection{Tm1},Func{Tm1,Boolean},Tm1)
<a name="127499854" />

 Adds the specified value to the given value it it satisfies the predicated provided.

|Name|Type|Description|
|:---|:---|:----------|
| collection | Collections.Generic.ICollection{Tm1} |  The collection to which the item should get added. |
| predicate | Func{Tm1,Boolean} |  The predicate. |
| value | Tm1 |  The value to add. |
 True if the value was added to the collection, otherwise false.

### AddIfNotContains{Tm1}(Collections.Generic.ICollection{Tm1},Tm1)
<a name="122945414" />

 Adds the given value to the collection if the collection doesn't contains it already.

|Name|Type|Description|
|:---|:---|:----------|
| collection | Collections.Generic.ICollection{Tm1} |  The collection to which the item should get added. |
| value | Tm1 |  The value. to add |
 True if the value was added to the collection, otherwise false.

### AddRange{Tm1}(Collections.Generic.ICollection{Tm1},Tm1[])
<a name="-668660737" />

 Adds the given range of values to the collection.

|Name|Type|Description|
|:---|:---|:----------|
| collection | Collections.Generic.ICollection{Tm1} |  The collection to which the values should get added. |
| values | Tm1[] |  The values to add. |
 Returns the given collection.

### AddRange{Tm1}(Collections.Generic.ICollection{Tm1},Collections.Generic.IEnumerable{Tm1})
<a name="1325110222" />

 Adds the items of the given IEnumerable to the collection.

|Name|Type|Description|
|:---|:---|:----------|
| collection | Collections.Generic.ICollection{Tm1} |  The collection to which the values should get added. |
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable containing the items. |
 Returns the given collection.

### AddRangeIf{Tm1}(Collections.Generic.ICollection{Tm1},Func{Tm1,Boolean},Tm1[])
<a name="1202131140" />

 Adds all given values who satisfies the predicate to the collection.

|Name|Type|Description|
|:---|:---|:----------|
| collection | Collections.Generic.ICollection{Tm1} |  The collection to which the values should get added. |
| predicate | Func{Tm1,Boolean} |  The predicate. |
| values | Tm1[] |  The values to add. |
 Returns the given collection.

### AddRangeIf{Tm1}(Collections.Generic.ICollection{Tm1},Func{Tm1,Boolean},Collections.Generic.IEnumerable{Tm1})
<a name="-561760156" />

 Adds all items of the given IEnumerable who satisfies the predicate to the collection.

|Name|Type|Description|
|:---|:---|:----------|
| collection | Collections.Generic.ICollection{Tm1} |  The collection to which the values should get added. |
| predicate | Func{Tm1,Boolean} |  The predicate. |
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable containing the items. |
 Returns the given collection.

### AddRangeIfNotContains{Tm1}(Collections.Generic.ICollection{Tm1},Tm1[])
<a name="880024894" />

 Adds the given values to the collection, if it not already contains it.

|Name|Type|Description|
|:---|:---|:----------|
| collection | Collections.Generic.ICollection{Tm1} |  The collection to which the values should get added. |
| values | Tm1[] |  The values to add. |
 Returns the given collection.

### AddRangeIfNotContains{Tm1}(Collections.Generic.ICollection{Tm1},Collections.Generic.IEnumerable{Tm1})
<a name="-872475275" />

 Adds all items of the given IEnumerable to the collection, if it not already contains it.

|Name|Type|Description|
|:---|:---|:----------|
| collection | Collections.Generic.ICollection{Tm1} |  The collection to which the values should get added. |
| enumerable | Collections.Generic.IEnumerable{Tm1} |  The IEnumerable containing the items. |
 Returns the given collection.

### RemoveIf{Tm1}(Collections.Generic.ICollection{Tm1},Tm1,Func{Tm1,Boolean})
<a name="1235057840" />

 Removes the given value from the collection, if it matches the predicate.

|Name|Type|Description|
|:---|:---|:----------|
| collection | Collections.Generic.ICollection{Tm1} |  The collection to act on. |
| value | Tm1 |  The value to remove. |
| predicate | Func{Tm1,Boolean} |  The predicate. |
 Returns the given collection.

### RemoveRange{Tm1}(Collections.Generic.ICollection{Tm1},Tm1[])
<a name="-225967835" />

 Removes the given values from the collection.

|Name|Type|Description|
|:---|:---|:----------|
| collection | Collections.Generic.ICollection{Tm1} |  The collection, from which the values should get removed. |
| values | Tm1[] |  The values to remove. |
 Returns the given collection.

### RemoveRange{Tm1}(Collections.Generic.ICollection{Tm1},Collections.Generic.IEnumerable{Tm1})
<a name="-22317117" />

 Removes the given values from the collection.

|Name|Type|Description|
|:---|:---|:----------|
| collection | Collections.Generic.ICollection{Tm1} |  The collection, from which the values should get removed. |
| enumerable | Collections.Generic.IEnumerable{Tm1} |  A IEnumerable containing the items to remove from the collection. |
 Returns the given collection.

### RemoveRangeIf{Tm1}(Collections.Generic.ICollection{Tm1},Func{Tm1,Boolean},Tm1[])
<a name="1712475884" />

 Removes the given values that satisfy the predicate from the collection.

|Name|Type|Description|
|:---|:---|:----------|
| collection | Collections.Generic.ICollection{Tm1} |  The collection, from which the values should get removed. |
| predicate | Func{Tm1,Boolean} |  The predicate. |
| values | Tm1[] |  The values to remove. |
 Returns the given collection.

### RemoveRangeIf{Tm1}(Collections.Generic.ICollection{Tm1},Func{Tm1,Boolean},Collections.Generic.IEnumerable{Tm1})
<a name="-925944030" />

 Removes the items of the given IEnumerable that satisfy the predicate from the collection.

|Name|Type|Description|
|:---|:---|:----------|
| collection | Collections.Generic.ICollection{Tm1} |  The collection, from which the values should get removed. |
| predicate | Func{Tm1,Boolean} |  The predicate. |
| enumerable | Collections.Generic.IEnumerable{Tm1} |  A IEnumerable containing the items to remove from the collection. |
 Returns the given collection.