# Int64Ex
 Class containing some extension methods for [System.Int32](System.Int32).

*  [FactorOf(Int64,Int64)](#283767158)
*  [IsEven(Int64)](#-39760210)
*  [IsMultipleOf(Int64,Int64)](#1775853053)
*  [IsOdd(Int64)](#1774418474)
*  [PercentageOf(Int64,Decimal)](#-1532794119)
*  [PercentageOf(Int64,Double)](#1279811497)
*  [PercentageOf(Int64,Int32)](#-1087480945)
*  [PercentageOf(Int64,Int64)](#-1474977130)
*  [PercentOf(Int64,Double)](#1153428264)
*  [PercentOf(Int64,Int32)](#197389530)
*  [PercentOf(Int64,Int64)](#1389030612)
*  [RangeTo(Int64,Int64)](#1196687889)
*  [Sum(Int64,Int64[])](#-1826886258)
*  [Sum(Nullable{Int64},Nullable{Int64}[])](#1734746749)
*  [Sum{Tm1}(Tm1,Func{Tm1,Int64},Tm1[])](#722295261)
*  [Sum{Tm1}(Tm1,Func{Tm1,Nullable{Int64}},Tm1[])](#1259307277)
*  [ToDays(Int64)](#-1679580230)
*  [ToHours(Int64)](#267664431)
*  [ToMilliseconds(Int64)](#-626389741)
*  [ToMinutes(Int64)](#-229346629)
*  [ToSeconds(Int64)](#1093040815)

# Methods

### FactorOf(Int64,Int64)
<a name="283767158" />

 Checks if the Int64 value is a factor of the specified factor number.

|Name|Type|Description|
|:---|:---|:----------|
| value | Int64 |  The Int64 value to check. |
| factorNumer | Int64 |  The factor number. |
 Returns true if the value is a factor of the specified factor number, otherwise false.

### IsEven(Int64)
<a name="-39760210" />

 Checks if the Int64 is even.

|Name|Type|Description|
|:---|:---|:----------|
| value | Int64 |  The Int64 to check. |
 Returns true if the Int64 is even, otherwise false.

### IsMultipleOf(Int64,Int64)
<a name="1775853053" />

 Checks if the Int64 value is a multiple of the given factor.

|Name|Type|Description|
|:---|:---|:----------|
| value | Int64 |  The Int64 to check. |
| factor | Int64 |  The factor. |
 &gt;Returns true if the Int64 value is a multiple of the given factor.

### IsOdd(Int64)
<a name="1774418474" />

 Checks if the Int64 is odd.

|Name|Type|Description|
|:---|:---|:----------|
| value | Int64 |  The Int64 to check. |
 Returns true if the Int64 is odd, otherwise false.

### PercentageOf(Int64,Decimal)
<a name="-1532794119" />

 Gets the specified percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Int64 |  The number. |
| percent | Decimal |  The percent. |
 Returns the specified percentage of the number

### PercentageOf(Int64,Double)
<a name="1279811497" />

 Gets the specified percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Int64 |  The number. |
| percent | Double |  The percent. |
 Returns the specified percentage of the number

### PercentageOf(Int64,Int32)
<a name="-1087480945" />

 Gets the specified percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Int64 |  The number. |
| percent | Int32 |  The percent. |
 Returns the specified percentage of the number

### PercentageOf(Int64,Int64)
<a name="-1474977130" />

 Gets the specified percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Int64 |  The number. |
| percent | Int64 |  The percent. |
 Returns the specified percentage of the number

### PercentOf(Int64,Double)
<a name="1153428264" />

 Gets the percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Int64 |  The number. |
| total | Double |  The total value. |
 Returns the percentage of the number.

### PercentOf(Int64,Int32)
<a name="197389530" />

 Gets the percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Int64 |  The number. |
| total | Int32 |  The total value. |
 Returns the percentage of the number.

### PercentOf(Int64,Int64)
<a name="1389030612" />

 Gets the percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Int64 |  The number. |
| total | Int64 |  The total value. |
 Returns the percentage of the number.

### RangeTo(Int64,Int64)
<a name="1196687889" />

 Returns a list containing all values of the given range.

|Name|Type|Description|
|:---|:---|:----------|
| startValue | Int64 |  The start of the range. |
| endValue | Int64 |  The end of the range. |
 Returns a list containing the specified range.

### Sum(Int64,Int64[])
<a name="-1826886258" />

 Computes the sum of a sequence of the given values.

|Name|Type|Description|
|:---|:---|:----------|
| value | Int64 |  The first value. |
| values | Int64[] |  The other values. |
 Returns the sum of the values.

### Sum(Nullable{Int64},Nullable{Int64}[])
<a name="1734746749" />

 Computes the sum of a sequence of the given values.

|Name|Type|Description|
|:---|:---|:----------|
| value | Nullable{Int64} |  The first value. |
| values | Nullable{Int64}[] |  The other values. |
 Returns the sum of the values.

### Sum{Tm1}(Tm1,Func{Tm1,Int64},Tm1[])
<a name="722295261" />

 Computes the sum of the sequence of [System.Int64](System.Int64) values that are obtained
                by invoking a transform function on each element of the input sequence.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The first value. |
| selector | Func{Tm1,Int64} |  A transform function to apply to each element. |
| values | Tm1[] |  The other values. |
 Returns the sum of the projected values.

### Sum{Tm1}(Tm1,Func{Tm1,Nullable{Int64}},Tm1[])
<a name="1259307277" />

 Computes the sum of the sequence of nullable [System.Int64](System.Int64) values that are obtained
                by invoking a transform function on each element of the input sequence.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The first value. |
| selector | Func{Tm1,Nullable{Int64}} |  A transform function to apply to each element. |
| values | Tm1[] |  The other values. |
 Returns the sum of the projected values.

### ToDays(Int64)
<a name="-1679580230" />

 Returns the given Int64 value as day.

|Name|Type|Description|
|:---|:---|:----------|
| value | Int64 |  The Int64 value. |
 Returns the given Int64 value as days.

### ToHours(Int64)
<a name="267664431" />

 Returns the given Int64 value as hours.

|Name|Type|Description|
|:---|:---|:----------|
| value | Int64 |  The Int64 value. |
 Returns the given Int64 value as hours.

### ToMilliseconds(Int64)
<a name="-626389741" />

 Returns the given Int64 value as milliseconds.

|Name|Type|Description|
|:---|:---|:----------|
| value | Int64 |  The Int64 value. |
 Returns the given Int64 value as milliseconds.

### ToMinutes(Int64)
<a name="-229346629" />

 Returns the given Int64 value as minutes.

|Name|Type|Description|
|:---|:---|:----------|
| value | Int64 |  The Int64 value. |
 Returns the given Int64 value as minutes.

### ToSeconds(Int64)
<a name="1093040815" />

 Returns the given Int64 value as seonds.

|Name|Type|Description|
|:---|:---|:----------|
| value | Int64 |  The Int64 value. |
 Returns the given Int64 value as seonds.