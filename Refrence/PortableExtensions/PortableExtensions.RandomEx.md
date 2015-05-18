# RandomEx
 Class containing some extension methods for [System.Random](System.Random).

*  [CoinToss(Random)](#1049145584)
*  [RandomOne{Tm1}(Random,Tm1[])](#1065667115)
*  [RandomOne{Tm1}(Random,Collections.Generic.IEnumerable{Tm1})](#432838122)

# Methods

### CoinToss(Random)
<a name="1049145584" />

 Returns randomly true or false.

|Name|Type|Description|
|:---|:---|:----------|
| random | Random |  The random to use. |
 Returns true or false (random value).

### RandomOne{Tm1}(Random,Tm1[])
<a name="1065667115" />

 Returns randomly one of the given values.

|Name|Type|Description|
|:---|:---|:----------|
| random | Random |  The random to use. |
| values | Tm1[] |  A list of values. |
 Returns randomly one of the given values.

### RandomOne{Tm1}(Random,Collections.Generic.IEnumerable{Tm1})
<a name="432838122" />

 Returns randomly one of the given values.

|Name|Type|Description|
|:---|:---|:----------|
| random | Random |  The random to use. |
| values | Collections.Generic.IEnumerable{Tm1} |  A IEnumerable containing the values. |
 Returns randomly one of the given values.