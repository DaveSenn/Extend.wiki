# ArrayEx
 Class containing some extension methods for [System.Array](System.Array).

*  [Clear(Array,Int32,Int32)](#712654836)
*  [Clear{Tm1}(Tm1[],Int32,Int32)](#565424969)
*  [ClearAll(Array)](#1499156080)
*  [ClearAll{Tm1}(Tm1[])](#161779211)
*  [Copy(Array,Array,Int32)](#2073643110)
*  [Copy(Array,Int32,Array,Int32,Int32)](#-1230132193)
*  [IndexOf(Array,Object)](#611615593)
*  [IndexOf(Array,Object,Int32)](#-1770512213)
*  [IndexOf(Array,Object,Int32,Int32)](#13088369)
*  [IndexOf{Tm1}(Tm1[],Tm1)](#161345188)
*  [IndexOf{Tm1}(Tm1[],Tm1,Int32)](#-186039638)
*  [IndexOf{Tm1}(Tm1[],Tm1,Int32,Int32)](#469057828)
*  [LastIndexOf(Array,Object)](#-1665585324)
*  [LastIndexOf(Array,Object,Int32)](#-64484496)
*  [LastIndexOf(Array,Object,Int32,Int32)](#-814607882)
*  [LastIndexOf{Tm1}(Tm1[],Tm1)](#-107677872)
*  [LastIndexOf{Tm1}(Tm1[],Tm1,Int32)](#1848051883)
*  [LastIndexOf{Tm1}(Tm1[],Tm1,Int32,Int32)](#-1081314667)
*  [Populate{Tm1}(Tm1[],Tm1)](#-1512553548)
*  [Resize{Tm1}(Tm1[],Int32)](#524766315)
*  [Reverse(Array)](#-1047263800)
*  [Reverse(Array,Int32,Int32)](#-157296126)
*  [Reverse{Tm1}(Tm1[])](#-153710437)
*  [Reverse{Tm1}(Tm1[],Int32,Int32)](#-398373627)
*  [Slice{Tm1}(Tm1[],Int32)](#867555811)
*  [Slice{Tm1}(Tm1[],Int32,Tm1[])](#244384027)
*  [Slice{Tm1}(Tm1[],Int32,Int32)](#-1670946962)
*  [Slice{Tm1}(Tm1[],Int32,Int32,Tm1[])](#-791988216)
*  [ToGenericList{Tm1, Tm2}(Tm1[],Func{Tm1,Tm2})](#1665398543)
*  [ToList{Tm1}(Array,Func{Object,Tm1})](#-857553241)
*  [WithinIndex(Array,Int32)](#-955205489)

# Methods

### Clear(Array,Int32,Int32)
<a name="712654836" />

 Sets a range of elements in the array to zero, to false, or to null, depending on the element type.

|Name|Type|Description|
|:---|:---|:----------|
| array | Array |  The array whose elements need to be cleared. |
| index | Int32 |  The starting index of the range of elements to clear. |
| length | Int32 |  The number of elements to clear. |


### Clear{Tm1}(Tm1[],Int32,Int32)
<a name="565424969" />

 Sets a range of elements in the array to zero, to false, or to null, depending on the element type.

|Name|Type|Description|
|:---|:---|:----------|
| array | Tm1[] |  The array whose elements need to be cleared. |
| index | Int32 |  The starting index of the range of elements to clear. |
| length | Int32 |  The number of elements to clear. |
 Returns the cleard array.

### ClearAll(Array)
<a name="1499156080" />

 Clears the given array.

|Name|Type|Description|
|:---|:---|:----------|
| array | Array |  The array to clear. |


### ClearAll{Tm1}(Tm1[])
<a name="161779211" />

 Clears the given array.

|Name|Type|Description|
|:---|:---|:----------|
| array | Tm1[] |  The array to clear. |
 Returns the cleared array.

### Copy(Array,Array,Int32)
<a name="2073643110" />

 Copies a range of elements from an array starting at the first element and pastes them into another array starting
                at
                the first element. The length is specified as a 32-bit integer.

|Name|Type|Description|
|:---|:---|:----------|
| sourceArray | Array |  The array that contains the data to copy. |
| destinationArray | Array |  The array that receives the data. |
| length | Int32 |  A 32-bit integer that represents the number of elements to copy. |


### Copy(Array,Int32,Array,Int32,Int32)
<a name="-1230132193" />

 Copies a range of elements from an array starting at the specified source index and pastes them to another array
                starting at the specified destination index. The length and the indexes are specified as 32-bit integers.

|Name|Type|Description|
|:---|:---|:----------|
| sourceArray | Array |  The array that contains the data to copy. |
| sourceIndex | Int32 |  A 32-bit integer that represents the index in the  at which copying begins. |
| destinationArray | Array |  The array that receives the data. |
| destinationIndex | Int32 |  A 32-bit integer that represents the index in the  at which storing begins. |
| length | Int32 |  A 32-bit integer that represents the number of elements to copy. |


### IndexOf(Array,Object)
<a name="611615593" />

 Searches for the specified object and returns the index of its first occurrence in a one-dimensional array.

|Name|Type|Description|
|:---|:---|:----------|
| array | Array |  The one-dimensional  to search. |
| value | Object |  The object to locate in **array**. |
 The index of the first occurrence of value in array, if found; otherwise, the lower bound of the array minus 1.

### IndexOf(Array,Object,Int32)
<a name="-1770512213" />

 Searches for the specified object in a range of elements of a one-dimensional array, and returns the index of its
                first occurrence. The range extends from a specified index to the end of the array.

|Name|Type|Description|
|:---|:---|:----------|
| array | Array |  The one-dimensional  to search. |
| value | Object |  The object to locate in **array**. |
| startIndex | Int32 |  The starting index of the search. 0 (zero) is valid in an empty array. |
 The index of the first occurrence of value, if it’s found, within the range of elements in array that extends from
                startIndex to the last element; otherwise, the lower bound of the array minus 1.

### IndexOf(Array,Object,Int32,Int32)
<a name="13088369" />

 Searches for the specified object in a range of elements of a one-dimensional array, and returns the index of ifs
                first occurrence. The range extends from a specified index for a specified number of elements.

|Name|Type|Description|
|:---|:---|:----------|
| array | Array |  The one-dimensional  to search. |
| value | Object |  The object to locate in **array**. |
| startIndex | Int32 |  The starting index of the search. 0 (zero) is valid in an empty array. |
| count | Int32 |  The number of elements to search. |
 The index of the first occurrence of value, if it’s found, in the array from index startIndex to startIndex + count
                - 1; otherwise, the lower bound of the array minus 1.

### IndexOf{Tm1}(Tm1[],Tm1)
<a name="161345188" />

 Searches for the specified object and returns the index of its first occurrence in a one-dimensional array.

|Name|Type|Description|
|:---|:---|:----------|
| array | Tm1[] |  The one-dimensional  to search. |
| value | Tm1 |  The object to locate in **array**. |
 The index of the first occurrence of  within the entire , if found; otherwise, the lower bound of the array
                minus 1.

### IndexOf{Tm1}(Tm1[],Tm1,Int32)
<a name="-186039638" />

 Searches for the specified object in a range of elements of a one dimensional array, and returns the index of its
                first occurrence. The range extends from a specified index to the end of the array.

|Name|Type|Description|
|:---|:---|:----------|
| array | Tm1[] |  The one-dimensional  to search. |
| value | Tm1 |  The object to locate in **array**. |
| startIndex | Int32 |  The starting index of the search. 0 (zero) is valid in an empty array. |
 The index of the first occurrence of  within the range of elements in  that extends from  to the last element,
                if found; otherwise, the lower bound of the array minus 1.

### IndexOf{Tm1}(Tm1[],Tm1,Int32,Int32)
<a name="469057828" />

 Searches for the specified object in a range of elements of a one-dimensional array, and returns the index of its
                first occurrence. The range extends from a specified index for a specified number of elements.

|Name|Type|Description|
|:---|:---|:----------|
| array | Tm1[] |  The one-dimensional  to search. |
| value | Tm1 |  The object to locate in **array**. |
| startIndex | Int32 |  The starting index of the search. 0 (zero) is valid in an empty array. |
| count | Int32 |  The number of elements in the section to search. |
 The index of the first occurrence of  within the range of elements in  that starts at  and contains the
                number of elements specified in , if found; otherwise, the lower bound of the array minus 1.

### LastIndexOf(Array,Object)
<a name="-1665585324" />

 Searches for the specified object and returns the index of the last occurrence within the entire one-dimensional
                Array.

|Name|Type|Description|
|:---|:---|:----------|
| array | Array |  The one-dimensional  to search. |
| value | Object |  The object to locate in . |
 The index of the last occurrence of  within the entire , if found; otherwise, the lower bound of the array
                minus 1.

### LastIndexOf(Array,Object,Int32)
<a name="-64484496" />

 Searches for the specified object and returns the index of the last occurrence within the range of elements in the
                one-dimensional Array that extends from the first element to the specified index.

|Name|Type|Description|
|:---|:---|:----------|
| array | Array |  The one-dimensional  to search. |
| value | Object |  The object to locate in . |
| startIndex | Int32 |  The starting index of the backward search. |
 The index of the last occurrence of  within the range of elements in  that extends from the first element to ,
                if found; otherwise, the lower bound of the array minus 1.

### LastIndexOf(Array,Object,Int32,Int32)
<a name="-814607882" />

 Searches for the specified object and returns the index of the last occurrence within the range of elements in the
                one-dimensional
                Array that contains the specified number of elements and ends at the specified index.

|Name|Type|Description|
|:---|:---|:----------|
| array | Array |  The one-dimensional  to search. |
| value | Object |  The object to locate in . |
| startIndex | Int32 |  The starting index of the backward search. |
| count | Int32 |  The number of elements in the section to search. |
 The index of the last occurrence of  within the range of elements in  that contains the number of elements
                specified in  and ends at , if found; otherwise, the lower bound of the array minus 1.

### LastIndexOf{Tm1}(Tm1[],Tm1)
<a name="-107677872" />

 Searches for the specified object and returns the index of the last occurrence within the entire [System.Array](System.Array).

|Name|Type|Description|
|:---|:---|:----------|
| array | Tm1[] |  The one-dimensional  to search. |
| value | Tm1 |  The object to locate in . |
 The index of the last occurrence of  within the entire , if found; otherwise, the lower bound of the array
                minus 1.

### LastIndexOf{Tm1}(Tm1[],Tm1,Int32)
<a name="1848051883" />

 Searches for the specified object and returns the index of the last occurrence within the range of elements in the [System.Array](System.Array) that extends from the first element to the specified index.

|Name|Type|Description|
|:---|:---|:----------|
| array | Tm1[] |  The one-dimensional  to search. |
| value | Tm1 |  The object to locate in . |
| startIndex | Int32 |  The starting index of the backward search. |
 The index of the last occurrence of  within the range of elements in  that extends from the first element to ,
                if found; otherwise, the lower bound of the array minus 1.

### LastIndexOf{Tm1}(Tm1[],Tm1,Int32,Int32)
<a name="-1081314667" />

 Searches for the specified object and returns the index of the last occurrence within the range of elements in the [System.Array](System.Array) that contains the specified number of elements and ends at the specified index.

|Name|Type|Description|
|:---|:---|:----------|
| array | Tm1[] |  The one-dimensional  to search. |
| value | Tm1 |  The object to locate in . |
| startIndex | Int32 |  The starting index of the backward search. |
| count | Int32 |  The number of elements in the section to search. |
 The index of the last occurrence of  within the range of elements in  that contains the number of elements
                specified in  and ends at , if found; otherwise, the lower bound of the array minus 1.

### Populate{Tm1}(Tm1[],Tm1)
<a name="-1512553548" />

 Populaes the given array with the specified value.

|Name|Type|Description|
|:---|:---|:----------|
| array | Tm1[] |  The array. |
| value | Tm1 |  The value. |
 Returns the given array.

### Resize{Tm1}(Tm1[],Int32)
<a name="524766315" />

 Resizes the given array to the specified size.

|Name|Type|Description|
|:---|:---|:----------|
| array | Tm1[] |  The array to resize. |
| newSize | Int32 |  The new size of the array. |
 Returns the given array with the new size.

### Reverse(Array)
<a name="-1047263800" />

 Reverses the sequence of the elements in the entire one-dimensional array.

|Name|Type|Description|
|:---|:---|:----------|
| array | Array |  The one-dimensional array to reverse. |


### Reverse(Array,Int32,Int32)
<a name="-157296126" />

 Reverses the sequence of the elements in a range of elements in the one-dimensional array.

|Name|Type|Description|
|:---|:---|:----------|
| array | Array |  The one-dimensional array to reverse. |
| index | Int32 |  The starting index of the section to reverse. |
| length | Int32 |  The number of elements in the section to reverse. |


### Reverse{Tm1}(Tm1[])
<a name="-153710437" />

 Reverses the sequence of the elements in the entire one-dimensional array.

|Name|Type|Description|
|:---|:---|:----------|
| array | Tm1[] |  The one-dimensional array to reverse. |
 Returns the reversed array.

### Reverse{Tm1}(Tm1[],Int32,Int32)
<a name="-398373627" />

 Reverses the sequence of the elements in a range of elements in the one-dimensional .

|Name|Type|Description|
|:---|:---|:----------|
| array | Tm1[] |  The one-dimensional array to reverse. |
| index | Int32 |  The starting index of the section to reverse. |
| length | Int32 |  The number of elements in the section to reverse. |
 Returns the reversed array.

### Slice{Tm1}(Tm1[],Int32)
<a name="867555811" />

 Cpoies the spcified range of items from the source array to the given arget array.

|Name|Type|Description|
|:---|:---|:----------|
| array | Tm1[] |  The source array. |
| itemsToCpoy | Int32 |  The number of items to cpoy, starting at the given start index. |
 Returns the target array.

### Slice{Tm1}(Tm1[],Int32,Tm1[])
<a name="244384027" />

 Cpoies the spcified range of items from the source array to the given arget array.

|Name|Type|Description|
|:---|:---|:----------|
| array | Tm1[] |  The source array. |
| itemsToCpoy | Int32 |  The number of items to cpoy, starting at the given start index. |
| targetArray | Tm1[] |  The tartget array. |
 Returns the target array.

### Slice{Tm1}(Tm1[],Int32,Int32)
<a name="-1670946962" />

 Copies the spcified range of items from the source array to the given arget array.

|Name|Type|Description|
|:---|:---|:----------|
| array | Tm1[] |  The source array. |
| startIndex | Int32 |  The start index of the items range. |
| itemsToCpoy | Int32 |  The number of items to cpoy, starting at the given start index. |
 Returns the target array.

### Slice{Tm1}(Tm1[],Int32,Int32,Tm1[])
<a name="-791988216" />

 Copies the spcified range of items from the source array to the given arget array.

|Name|Type|Description|
|:---|:---|:----------|
| array | Tm1[] |  The source array. |
| startIndex | Int32 |  The start index of the items range. |
| itemsToCpoy | Int32 |  The number of items to cpoy, starting at the given start index. |
| targetArray | Tm1[] |  The tartget array. |
 Returns the target array.

### ToGenericList{Tm1, Tm2}(Tm1[],Func{Tm1,Tm2})
<a name="1665398543" />

 Converts the given array to a list using the specified selector.

|Name|Type|Description|
|:---|:---|:----------|
| items | Tm1[] |  The array containing the items. |
| selector | Func{Tm1,Tm2} |  The selector. |
 The items of the array as list.

### ToList{Tm1}(Array,Func{Object,Tm1})
<a name="-857553241" />

 Converts the given array to a list using the specified selector.

|Name|Type|Description|
|:---|:---|:----------|
| items | Array |  The array containing the items. |
| selector | Func{Object,Tm1} |  The selector. |
 The items of the array as list.

### WithinIndex(Array,Int32)
<a name="-955205489" />

 Checks if the given index is within the array or not.

|Name|Type|Description|
|:---|:---|:----------|
| array | Array |  The array to check. |
| index | Int32 |  a Zero-based index. |
 Ture if the index is within the array, otherwise false.