# IComparableTEx
 Class containing some extension methods for [System.IComparable{T1}](System.IComparableT1).

*  [Between{Tm1}(Tm1,Tm1,Tm1)](#1076073710)
*  [BetweenInclusive{Tm1}(Tm1,Tm1,Tm1)](#1345976826)
*  [Greater{Tm1}(Tm1,Tm1)](#-1722060286)
*  [GreaterOrEquals{Tm1}(Tm1,Tm1)](#210673593)
*  [Smaller{Tm1}(Tm1,Tm1)](#-69812205)
*  [SmallerOrEquals{Tm1}(Tm1,Tm1)](#1047988427)

# Methods

### Between{Tm1}(Tm1,Tm1,Tm1)
<a name="1076073710" />

 Checks if the given value is between (exclusive) the minValue and maxValue.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The value to check. |
| minValue | Tm1 |  The minimum value. |
| maxValue | Tm1 |  The maximum value. |
 Returns true if the given value is between the minValue and maxValue, otherwise false.

### BetweenInclusive{Tm1}(Tm1,Tm1,Tm1)
<a name="1345976826" />

 Checks if the given value is between (inclusive) the minValue and maxValue.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The value to check. |
| minValue | Tm1 |  The minimum value. |
| maxValue | Tm1 |  The maximum value. |
 Returns true if the given value is between the minValue and maxValue, otherwise false.

### Greater{Tm1}(Tm1,Tm1)
<a name="-1722060286" />

 Checks if the value is greater than the given compare value.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The value to check. |
| compareValue | Tm1 |  The value to compare with. |
 Returns true if the value is greater than the given compare value,
                otherwise false.

### GreaterOrEquals{Tm1}(Tm1,Tm1)
<a name="210673593" />

 Checks if the value is greater or equals to the given compare value.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The value to check. |
| compareValue | Tm1 |  The value to compare with. |
 Returns true if the value is greater or equals to the given compare value,
                otherwise false.

### Smaller{Tm1}(Tm1,Tm1)
<a name="-69812205" />

 Checks if the value is smaller than the given compare value.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The value to check. |
| compareValue | Tm1 |  The value to compare with. |
 Returns true if the value is smaller than the given compare value,
                otherwise false.

### SmallerOrEquals{Tm1}(Tm1,Tm1)
<a name="1047988427" />

 Checks if the value is smaller or equals to the given compare value.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The value to check. |
| compareValue | Tm1 |  The value to compare with. |
 Returns true if the value is smaller or equals to the given compare value,
                otherwise false.