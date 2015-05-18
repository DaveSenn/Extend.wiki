# IDictionaryEx
 Class containing some extension methods for [System.Collections.Generic.IDictionary{T1, T2}](System.Collections.Generic.IDictionaryT1, T2).

*  [AddIfNotContainsKey{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Tm2)](#621542639)
*  [AddIfNotContainsKey{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Func{Tm1,Tm2})](#-710815453)
*  [AddIfNotContainsKey{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Func{Tm2})](#799884633)
*  [AddIfNotContainsKey{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Collections.Generic.KeyValuePair{Tm1,Tm2})](#-1129746627)
*  [AddOrUpdate{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Tm2)](#-1382670826)
*  [AddOrUpdate{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Func{Tm1,Tm2})](#530306845)
*  [AddOrUpdate{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Func{Tm2})](#700101259)
*  [AddOrUpdate{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Collections.Generic.KeyValuePair{Tm1,Tm2})](#-799552795)
*  [AddRange{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Collections.Generic.IDictionary{Tm1,Tm2})](#888914878)
*  [ConcatAllToDictionary{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Collections.Generic.IDictionary{Tm1,Tm2}[])](#-909777470)
*  [ConcatAllToDictionarySafe{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Collections.Generic.IDictionary{Tm1,Tm2}[])](#-680439719)
*  [ConcatToDictionary{Tm1, Tm2}(Collections.Generic.IEnumerable{Collections.Generic.KeyValuePair{Tm1,Tm2}},Collections.Generic.IEnumerable{Collections.Generic.KeyValuePair{Tm1,Tm2}})](#198564673)
*  [ConcatToDictionarySafe{Tm1, Tm2}(Collections.Generic.IEnumerable{Collections.Generic.KeyValuePair{Tm1,Tm2}},Collections.Generic.IEnumerable{Collections.Generic.KeyValuePair{Tm1,Tm2}})](#-1286342534)
*  [ContainsAllKey{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1[])](#842408359)
*  [ContainsAllKey{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Collections.Generic.IEnumerable{Tm1})](#-102564694)
*  [ContainsAnyKey{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1[])](#499072405)
*  [ContainsAnyKey{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Collections.Generic.IEnumerable{Tm1})](#322327305)
*  [GetAllKeys{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2})](#-2086125376)
*  [GetAllKeysAsList{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2})](#-1654002490)
*  [GetOrAdd{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Tm2)](#701498397)
*  [GetOrAdd{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Func{Tm1,Tm2})](#774639633)
*  [GetOrAdd{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Func{Tm2})](#1932611568)
*  [GetOrAdd{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Collections.Generic.KeyValuePair{Tm1,Tm2})](#-2113600518)
*  [StringJoin{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},String,String)](#1547131533)

# Methods

### AddIfNotContainsKey{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Tm2)
<a name="621542639" />

 Adds the given key value pair to the dictionary, if it not already contains the key.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The dictionary to which the item should get added. |
| key | Tm1 |  The key. |
| value | Tm2 |  The value. |
 True if the item was added to the dictionary, otherwise false.

### AddIfNotContainsKey{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Func{Tm1,Tm2})
<a name="-710815453" />

 Adds the key and value returned by the given factory to the dictionary, if it not already contains the key.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The dictionary to which the item should get added. |
| key | Tm1 |  The key. |
| valueFactory | Func{Tm1,Tm2} |  The factory which creates the value for the key value pair. |
 True if the item was added to the dictionary, otherwise false.

### AddIfNotContainsKey{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Func{Tm2})
<a name="799884633" />

 Adds the key and value returned by the given factory to the dictionary, if it not already contains the key.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The dictionary to which the item should get added. |
| key | Tm1 |  The key. |
| valueFactory | Func{Tm2} |  The factory which creates the value for the key value pair. |
 True if the item was added to the dictionary, otherwise false.

### AddIfNotContainsKey{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Collections.Generic.KeyValuePair{Tm1,Tm2})
<a name="-1129746627" />

 Adds the given key value pair to the dictionary, if it not already contains the key.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The dictionary to which the item should get added. |
| keyValuePair | Collections.Generic.KeyValuePair{Tm1,Tm2} |  The KeyValuePair to add. |
 True if the item was added to the dictionary, otherwise false.

### AddOrUpdate{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Tm2)
<a name="-1382670826" />

 Adds the given key value pair to the dictionary, if the key does not already exist,
                otherwise updates the value of the given key in the dictionary.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The dictionary to work on. |
| key | Tm1 |  The key to be added or whose value should be updated. |
| value | Tm2 |  The value to be added or updated. |
 The new value for the key.

### AddOrUpdate{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Func{Tm1,Tm2})
<a name="530306845" />

 Adds the given key and the value created by the value factory to the dictionary, if the key does not already exist,
                otherwise updates the value of the given key in the dictionary.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The Dictionary to work on. |
| key | Tm1 |  The Key. |
| valueFactory | Func{Tm1,Tm2} |  The factory which creates the value for the key value pair. |
 The new value for the key.

### AddOrUpdate{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Func{Tm2})
<a name="700101259" />

 Adds the given key and the value created by the value factory to the dictionary, if the key does not already exist,
                otherwise updates the value of the given key in the dictionary.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The Dictionary to work on. |
| key | Tm1 |  The Key. |
| valueFactory | Func{Tm2} |  The factory which creates the value for the key value pair. |
 The new value for the key.

### AddOrUpdate{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Collections.Generic.KeyValuePair{Tm1,Tm2})
<a name="-799552795" />

 Adds the given key value pair to the dictionary, if the key does not already exist,
                otherwise updates the value of the given key in the dictionary.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The dictionary to work on. |
| keyValuePair | Collections.Generic.KeyValuePair{Tm1,Tm2} |  The KeyValuePair to be added or updated. |
 The new value for the key.

### AddRange{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Collections.Generic.IDictionary{Tm1,Tm2})
<a name="888914878" />

 Adds the values of the given dictionary to the dictionary.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The dictionary to add the items to. |
| otherDictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The dictionary containing the items to add. |
 Returns the dictionary containing all the items..

### ConcatAllToDictionary{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Collections.Generic.IDictionary{Tm1,Tm2}[])
<a name="-909777470" />

 Concatenates the given sequences.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The first dictionary to concatenate. |
| dictionaries | Collections.Generic.IDictionary{Tm1,Tm2}[] |  The other dictionaries to concatenate. |
 Returns an [System.Collections.Generic.IDictionary{T1, T2}](System.Collections.Generic.IDictionaryT1, T2) that contains the concatenated elements of the given
                sequences.

### ConcatAllToDictionarySafe{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Collections.Generic.IDictionary{Tm1,Tm2}[])
<a name="-680439719" />

 Concatenates the given sequences in a safe manner.

> **Remarks** Duplicated key are getting removed. 

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The first dictionary to concatenate. |
| dictionaries | Collections.Generic.IDictionary{Tm1,Tm2}[] |  The other dictionaries to concatenate. |
 Returns an [System.Collections.Generic.IDictionary{T1, T2}](System.Collections.Generic.IDictionaryT1, T2) that contains the concatenated elements of the given
                sequences.

### ConcatToDictionary{Tm1, Tm2}(Collections.Generic.IEnumerable{Collections.Generic.KeyValuePair{Tm1,Tm2}},Collections.Generic.IEnumerable{Collections.Generic.KeyValuePair{Tm1,Tm2}})
<a name="198564673" />

 Concatenates the given sequences.

|Name|Type|Description|
|:---|:---|:----------|
| first | Collections.Generic.IEnumerable{Collections.Generic.KeyValuePair{Tm1,Tm2}} |  The first sequence to concatenate. |
| second | Collections.Generic.IEnumerable{Collections.Generic.KeyValuePair{Tm1,Tm2}} |  The second sequence to concatenate. |
 Returns an [System.Collections.Generic.IDictionary{T1, T2}](System.Collections.Generic.IDictionaryT1, T2) that contains the concatenated elements of the two input
                sequences.

### ConcatToDictionarySafe{Tm1, Tm2}(Collections.Generic.IEnumerable{Collections.Generic.KeyValuePair{Tm1,Tm2}},Collections.Generic.IEnumerable{Collections.Generic.KeyValuePair{Tm1,Tm2}})
<a name="-1286342534" />

 Concatenates the given sequences in a safe manner.

> **Remarks** Duplicated key are getting removed. 

|Name|Type|Description|
|:---|:---|:----------|
| first | Collections.Generic.IEnumerable{Collections.Generic.KeyValuePair{Tm1,Tm2}} |  The first sequence to concatenate. |
| second | Collections.Generic.IEnumerable{Collections.Generic.KeyValuePair{Tm1,Tm2}} |  The second sequence to concatenate. |
 Returns an [System.Collections.Generic.IDictionary{T1, T2}](System.Collections.Generic.IDictionaryT1, T2) that contains the concatenated elements of the two input
                sequences.

### ContainsAllKey{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1[])
<a name="842408359" />

 Checks if the dictionary contains all given keys.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The Dictionary to act on. |
| keys | Tm1[] |  A list of keys. |
 Returns true if the dictionary contains all keys.

### ContainsAllKey{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Collections.Generic.IEnumerable{Tm1})
<a name="-102564694" />

 Checks if the dictionary contains all given keys.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The Dictionary to act on. |
| keys | Collections.Generic.IEnumerable{Tm1} |  A list of keys. |
 Returns true if the dictionary contains all keys.

### ContainsAnyKey{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1[])
<a name="499072405" />

 Checks if the dictionary contains any of the given keys.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The dictionary to act on. |
| keys | Tm1[] |  A list of keys. |
 Returns true if the dictionary contains any of the given keys, otherwise false.

### ContainsAnyKey{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Collections.Generic.IEnumerable{Tm1})
<a name="322327305" />

 Checks if the dictionary contains any of the given keys.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The dictionary to act on. |
| keys | Collections.Generic.IEnumerable{Tm1} |  A list of keys. |
 Returns true if the dictionary contains any of the given keys, otherwise false.

### GetAllKeys{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2})
<a name="-2086125376" />

 Gets all keys of the given dictionary.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The Dictionary to act on. |
 Returns all keys of the given dictionary.

### GetAllKeysAsList{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2})
<a name="-1654002490" />

 Gets all keys of the given dictionary as list.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The Dictionary to act on. |
 Returns all keys of the given dictionary as list.

### GetOrAdd{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Tm2)
<a name="701498397" />

 Adds the given key value pair to the dictionary if the key does not already exist.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The dictionary to act on. |
| key | Tm1 |  The key of the element to add. |
| value | Tm2 |  The value to be added, if the key does not already exist. |
 Returns the value for the key.
                This will be either the existing value for the key if the key is already in the
                dictionary, or the new value if the key was not in the dictionary.

### GetOrAdd{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Func{Tm1,Tm2})
<a name="774639633" />

 Adds the key value pair to the dictionary, by using the specified function, if the key does not already exist.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The dictionary to act on. |
| key | Tm1 |  The key of the element to add. |
| valueFactory | Func{Tm1,Tm2} |  TThe function used to generate a value for the key. |
 Returns the value for the key. This will be either the existing value for the key if the key is already in the
                dictionary, or the new value for the key as returned by value factory if the key was not in the dictionary.

### GetOrAdd{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Tm1,Func{Tm2})
<a name="1932611568" />

 Adds the key value pair to the dictionary, by using the specified function, if the key does not already exist.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The dictionary to act on. |
| key | Tm1 |  The key of the element to add. |
| valueFactory | Func{Tm2} |  TThe function used to generate a value for the key. |
 Returns the value for the key. This will be either the existing value for the key if the key is already in the
                dictionary, or the new value for the key as returned by value factory if the key was not in the dictionary.

### GetOrAdd{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},Collections.Generic.KeyValuePair{Tm1,Tm2})
<a name="-2113600518" />

 Adds the given key value pair to the dictionary if the key does not already exist.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  The dictionary to act on. |
| keyValuePair | Collections.Generic.KeyValuePair{Tm1,Tm2} |  The key value pair to add or get. |
 Returns the value for the key.
                This will be either the existing value for the key if the key is already in the
                dictionary, or the new value if the key was not in the dictionary.

### StringJoin{Tm1, Tm2}(Collections.Generic.IDictionary{Tm1,Tm2},String,String)
<a name="1547131533" />

 Concatenates all the elements of a first  using the specified separator between each element.

|Name|Type|Description|
|:---|:---|:----------|
| dictionary | Collections.Generic.IDictionary{Tm1,Tm2} |  A first that contains the elements to concatenate. |
| keyValueSeparator | String |  The string to use as a separator between each key and value. |
| separator | String |  The string to use as a separator.
                The separator is included in the returned string only if the given first has more than one item. |
 A string that consists of the elements in the first delimited by the separator string.
                If the given first is empty, the method returns String.Empty.