# DoubleEx
 Class containing some extension methods for [System.Double](System.Double).

*  [IsInfinity(Double)](#-1956476522)
*  [IsNaN(Double)](#-1016212567)
*  [IsNegativeInfinity(Double)](#1597596725)
*  [IsPositiveInfinity(Double)](#-1540986964)
*  [PercentageOf(Double,Double)](#-2108070937)
*  [PercentageOf(Double,Int32)](#1663748736)
*  [PercentageOf(Double,Int64)](#89770618)
*  [PercentOf(Double,Double)](#318073299)
*  [PercentOf(Double,Int32)](#1048687661)
*  [PercentOf(Double,Int64)](#1048556594)
*  [Sum(Double,Double[])](#-1688449190)
*  [Sum(Nullable{Double},Nullable{Double}[])](#567051541)
*  [Sum{Tm1}(Tm1,Func{Tm1,Double},Tm1[])](#-526608445)
*  [Sum{Tm1}(Tm1,Func{Tm1,Nullable{Double}},Tm1[])](#1834619338)
*  [ToDays(Double)](#292708683)
*  [ToHours(Double)](#1573644167)
*  [ToMilliseconds(Double)](#946560578)
*  [ToMinutes(Double)](#1158135401)
*  [ToSeconds(Double)](#1507555978)

# Methods

### IsInfinity(Double)
<a name="-1956476522" />

 Returns whether the specified number evaluates to negative or positive infinity.

|Name|Type|Description|
|:---|:---|:----------|
| value | Double |  The double to check. |
 Returns true if the given double is infinity, otherwise false.

### IsNaN(Double)
<a name="-1016212567" />

 Returns whether the specified value is not a number.

|Name|Type|Description|
|:---|:---|:----------|
| value | Double |  The double to check. |
 Returns true if the value is not a number, otherwise false.

### IsNegativeInfinity(Double)
<a name="1597596725" />

 Returns whether the specified number evaluates to negative infinity.

|Name|Type|Description|
|:---|:---|:----------|
| value | Double |  The double to check. |
 Returns true if the given double is negative infinity, otherwise false.

### IsPositiveInfinity(Double)
<a name="-1540986964" />

 Returns whether the specified number evaluates to positive infinity.

|Name|Type|Description|
|:---|:---|:----------|
| value | Double |  The double to check. |
 Returns true if the given double is positive infinity, otherwise false.

### PercentageOf(Double,Double)
<a name="-2108070937" />

 Gets the specified percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Double |  The number. |
| percent | Double |  The percent. |
 Returns the specified percentage of the number

### PercentageOf(Double,Int32)
<a name="1663748736" />

 Gets the specified percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Double |  The number. |
| percent | Int32 |  The percent. |
 Returns the specified percentage of the number

### PercentageOf(Double,Int64)
<a name="89770618" />

 Gets the specified percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Double |  The number. |
| percent | Int64 |  The percent. |
 Returns the specified percentage of the number

### PercentOf(Double,Double)
<a name="318073299" />

 Gets the percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Double |  The number. |
| total | Double |  The total value. |
 Returns the percentage of the number.

### PercentOf(Double,Int32)
<a name="1048687661" />

 Gets the percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Double |  The number. |
| total | Int32 |  The total value. |
 Returns the percentage of the number.

### PercentOf(Double,Int64)
<a name="1048556594" />

 Gets the percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Double |  The number. |
| total | Int64 |  The total value. |
 Returns the percentage of the number.

### Sum(Double,Double[])
<a name="-1688449190" />

 Computes the sum of a sequence of the given values.

|Name|Type|Description|
|:---|:---|:----------|
| value | Double |  The first value. |
| values | Double[] |  The other values. |
 Returns the sum of the values.

### Sum(Nullable{Double},Nullable{Double}[])
<a name="567051541" />

 Computes the sum of a sequence of the given values.

|Name|Type|Description|
|:---|:---|:----------|
| value | Nullable{Double} |  The first value. |
| values | Nullable{Double}[] |  The other values. |
 Returns the sum of the values.

### Sum{Tm1}(Tm1,Func{Tm1,Double},Tm1[])
<a name="-526608445" />

 Computes the sum of the sequence of [System.Double](System.Double) values that are obtained
                by invoking a transform function on each element of the input sequence.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The first value. |
| selector | Func{Tm1,Double} |  A transform function to apply to each element. |
| values | Tm1[] |  The other values. |
 Returns the sum of the projected values.

### Sum{Tm1}(Tm1,Func{Tm1,Nullable{Double}},Tm1[])
<a name="1834619338" />

 Computes the sum of the sequence of nullable [System.Double](System.Double) values that are obtained
                by invoking a transform function on each element of the input sequence.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The first value. |
| selector | Func{Tm1,Nullable{Double}} |  A transform function to apply to each element. |
| values | Tm1[] |  The other values. |
 Returns the sum of the projected values.

### ToDays(Double)
<a name="292708683" />

 Returns the given Double value as day.

|Name|Type|Description|
|:---|:---|:----------|
| value | Double |  The Double value. |
 Returns the given Double value as days.

### ToHours(Double)
<a name="1573644167" />

 Returns the given Double value as hours.

|Name|Type|Description|
|:---|:---|:----------|
| value | Double |  The Double value. |
 Returns the given Double value as hours.

### ToMilliseconds(Double)
<a name="946560578" />

 Returns the given Double value as milliseconds.

|Name|Type|Description|
|:---|:---|:----------|
| value | Double |  The Double value. |
 Returns the given Double value as milliseconds.

### ToMinutes(Double)
<a name="1158135401" />

 Returns the given Double value as minutes.

|Name|Type|Description|
|:---|:---|:----------|
| value | Double |  The Double value. |
 Returns the given Double value as minutes.

### ToSeconds(Double)
<a name="1507555978" />

 Returns the given Double value as seconds.

|Name|Type|Description|
|:---|:---|:----------|
| value | Double |  The Double value. |
 Returns the given Double value as seconds.