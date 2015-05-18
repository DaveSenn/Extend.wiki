# RandomValueEx
 Class containing some methods to generate random values.

*  [Random](#-353152975)
*  [SyncLock](#-1816774574)
*  [GetRandomBoolean()](#1942944500)
*  [GetRandomDateTime(Nullable{DateTime},Nullable{DateTime})](#806983352)
*  [GetRandomEnum{Tm1}()](#-2125798792)
*  [GetRandomInt16(Int16,Int16)](#-1796337049)
*  [GetRandomInt32(Int32,Int32)](#-1218492069)
*  [GetRandomInt64(Int64,Int64)](#-977227133)
*  [GetRandomString()](#1022423471)
*  [GetRandomStrings(Nullable{Int32})](#-2053499445)
*  [Rnd](#-1028829980)

# Fields

### Random
<a name="-353152975" />

 The object used to generate random values.



### SyncLock
<a name="-1816774574" />

 The object used to synchronize accesses to [PortableExtensions.RandomValueEx.Rnd](PortableExtensions.RandomValueEx.Rnd) across different threads.

# Properties

### Rnd
<a name="-1028829980" />

 Gets the random object used to create the random values.



# Methods

### GetRandomBoolean()
<a name="1942944500" />

 Gets a random Boolean value.

 A random Boolean value.

### GetRandomDateTime(Nullable{DateTime},Nullable{DateTime})
<a name="806983352" />

 Gets a random date-time value between the given minimum and maximum.

> **Remarks** Default value for minimum is: 01.01.1753. Default value for maximum is: 31.12.9999. 

|Name|Type|Description|
|:---|:---|:----------|
| min | Nullable{DateTime} |  The minimum value. |
| max | Nullable{DateTime} |  The maximum value. |
 Returns the generated random date-time value.

### GetRandomEnum{Tm1}()
<a name="-2125798792" />

 Gets a random value of the enumeration of the specified type.

 A random value of the enumeration of the specified type.

### GetRandomInt16(Int16,Int16)
<a name="-1796337049" />

 Gets a random integer value which is in the specified range.

|Name|Type|Description|
|:---|:---|:----------|
| min | Int16 |  The inclusive min bound. *Int16.MinValue* Int16.MinValue |
| max | Int16 |  The exclusive maximum bound. Must be greater than min. *Int16.MaxValue* Int16.MaxValue |
 A random integer value.

### GetRandomInt32(Int32,Int32)
<a name="-1218492069" />

 Gets a random integer value which is in the specified range.

|Name|Type|Description|
|:---|:---|:----------|
| min | Int32 |  The inclusive min bound. *Int32.MinValue* Int32.MinValue |
| max | Int32 |  The exclusive maximum bound. Must be greater than min. *Int32.MaxValue* Int32.MaxValue |
 A random integer value.

### GetRandomInt64(Int64,Int64)
<a name="-977227133" />

 Gets a random long value which is in the specified range.

|Name|Type|Description|
|:---|:---|:----------|
| min | Int64 |  The inclusive min bound. *Int64.MinValue* Int64.MinValue |
| max | Int64 |  The exclusive maximum bound. Must be greater than min. *Int64.MaxValue* Int64.MaxValue |
 A random long value.

### GetRandomString()
<a name="1022423471" />

 Gets random string.

 A random string.

### GetRandomStrings(Nullable{Int32})
<a name="-2053499445" />

 Gets a list of random strings.

|Name|Type|Description|
|:---|:---|:----------|
| numberOfItems | Nullable{Int32} |  The number of items to generate. |
 A list of random strings.