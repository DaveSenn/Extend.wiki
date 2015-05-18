# DecimalEx
 Class containing some extension methods for [System.Int32](System.Int32).

*  [PercentageOf(Decimal,Decimal)](#-744069006)
*  [PercentageOf(Decimal,Int32)](#1681054036)
*  [PercentageOf(Decimal,Int64)](#1680922959)
*  [PercentOf(Decimal,Decimal)](#-464062145)
*  [PercentOf(Decimal,Int32)](#-1245263382)
*  [PercentOf(Decimal,Int64)](#-2052160116)
*  [Sum(Decimal,Decimal[])](#-1597099845)
*  [Sum(Nullable{Decimal},Nullable{Decimal}[])](#-81352800)
*  [Sum{Tm1}(Tm1,Func{Tm1,Decimal},Tm1[])](#1622650272)
*  [Sum{Tm1}(Tm1,Func{Tm1,Nullable{Decimal}},Tm1[])](#993027059)

# Methods

### PercentageOf(Decimal,Decimal)
<a name="-744069006" />

 Gets the specified percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Decimal |  The number. |
| percent | Decimal |  The percent. |
 Returns the specified percentage of the number

### PercentageOf(Decimal,Int32)
<a name="1681054036" />

 Gets the specified percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Decimal |  The number. |
| percent | Int32 |  The percent. |
 Returns the specified percentage of the number

### PercentageOf(Decimal,Int64)
<a name="1680922959" />

 Gets the specified percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Decimal |  The number. |
| percent | Int64 |  The percent. |
 Returns the specified percentage of the number

### PercentOf(Decimal,Decimal)
<a name="-464062145" />

 Gets the percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Decimal |  The number. |
| total | Decimal |  The total value. |
 Returns the percentage of the number.

### PercentOf(Decimal,Int32)
<a name="-1245263382" />

 Gets the percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Decimal |  The number. |
| total | Int32 |  The total value. |
 Returns the percentage of the number.

### PercentOf(Decimal,Int64)
<a name="-2052160116" />

 Gets the percentage of the number.

|Name|Type|Description|
|:---|:---|:----------|
| number | Decimal |  The number. |
| total | Int64 |  The total value. |
 Returns the percentage of the number.

### Sum(Decimal,Decimal[])
<a name="-1597099845" />

 Computes the sum of a sequence of the given values.

|Name|Type|Description|
|:---|:---|:----------|
| value | Decimal |  The first value. |
| values | Decimal[] |  The other values. |
 Returns the sum of the values.

### Sum(Nullable{Decimal},Nullable{Decimal}[])
<a name="-81352800" />

 Computes the sum of a sequence of the given values.

|Name|Type|Description|
|:---|:---|:----------|
| value | Nullable{Decimal} |  The first value. |
| values | Nullable{Decimal}[] |  The other values. |
 Returns the sum of the values.

### Sum{Tm1}(Tm1,Func{Tm1,Decimal},Tm1[])
<a name="1622650272" />

 Computes the sum of the sequence of [System.Decimal](System.Decimal) values that are obtained
                by invoking a transform function on each element of the input sequence.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The first value. |
| selector | Func{Tm1,Decimal} |  A transform function to apply to each element. |
| values | Tm1[] |  The other values. |
 Returns the sum of the projected values.

### Sum{Tm1}(Tm1,Func{Tm1,Nullable{Decimal}},Tm1[])
<a name="993027059" />

 Computes the sum of the sequence of nullable [System.Decimal](System.Decimal) values that are obtained
                by invoking a transform function on each element of the input sequence.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The first value. |
| selector | Func{Tm1,Nullable{Decimal}} |  A transform function to apply to each element. |
| values | Tm1[] |  The other values. |
 Returns the sum of the projected values.