# StringEx
 Class containing some extension methods for [System.String](System.String).

*  [ChangeType(String,Type)](#-1932784055)
*  [ChangeType(String,Type,IFormatProvider)](#546158692)
*  [ChangeType{Tm1}(String)](#-1222134490)
*  [ChangeType{Tm1}(String,IFormatProvider)](#-61979836)
*  [CompareOrdinal(String,String)](#-1805929578)
*  [CompareOrdinalIgnoreCase(String,String)](#-917887725)
*  [ConcatAll(Object[])](#1756320101)
*  [ConcatAll(String,Object[])](#-210340664)
*  [ConcatAll(String,String[])](#-723139885)
*  [ConcatAll(String[])](#1556428118)
*  [ContainsAll(String,String[])](#-510683450)
*  [ContainsAll(String,StringComparison,String[])](#123819274)
*  [ContainsAny(String,String[])](#-198133033)
*  [ContainsAny(String,StringComparison,String[])](#635731712)
*  [Extract(String,Func{Char,Boolean})](#1126057678)
*  [ExtractAllDecimal(String,Int32)](#-66951571)
*  [ExtractAllDouble(String,Int32)](#-1491891025)
*  [ExtractAllFloatingNumbers(String,Int32)](#-1769590406)
*  [ExtractAllInt16(String,Int32)](#779324974)
*  [ExtractAllInt32(String,Int32)](#-2011190036)
*  [ExtractAllInt64(String,Int32)](#-1344227702)
*  [ExtractAllNumbers(String,Int32)](#1131526893)
*  [ExtractFirstDecimal(String,Int32)](#946394645)
*  [ExtractFirstDouble(String,Int32)](#1294295997)
*  [ExtractFirstInt16(String,Int32)](#-863078640)
*  [ExtractFirstInt32(String,Int32)](#-119246935)
*  [ExtractFirstInt64(String,Int32)](#703872734)
*  [ExtractFloatingNumber(String,Int32)](#-1264304036)
*  [ExtractLetters(String)](#-1080773088)
*  [ExtractNumber(String,Int32)](#-815307819)
*  [ExtractNumbers(String)](#-1416752450)
*  [F(String,IFormatProvider,Object[])](#-201972894)
*  [F(String,Object)](#140354590)
*  [F(String,Object,Object)](#123434545)
*  [F(String,Object,Object,Object)](#-1484046315)
*  [F(String,Object[])](#-316843547)
*  [FormatFileExtension(String)](#-991016891)
*  [GetAfter(String,Char,Int32)](#-1657762990)
*  [GetAfter(String,Char,Int32,Int32)](#-833351256)
*  [GetAfter(String,String,Int32)](#59088498)
*  [GetAfter(String,String,Int32,Int32)](#500349740)
*  [GetBefore(String,Char,Int32)](#238905717)
*  [GetBefore(String,Char,Int32,Int32)](#-1411880411)
*  [GetBefore(String,String,Int32)](#1183260741)
*  [GetBefore(String,String,Int32,Int32)](#1511413491)
*  [GetBetween(String,Char,Char,Int32)](#1088576667)
*  [GetBetween(String,Char,Char,Int32,Int32)](#-225146135)
*  [GetBetween(String,String,String,Int32)](#-1771573574)
*  [GetBetween(String,String,String,Int32,Int32)](#-1100710161)
*  [GetFileExtension(String)](#-1332637371)
*  [IfNotEmpty(String,String)](#354316401)
*  [IsAlpha(String)](#-1530957085)
*  [IsAlphaNumeric(String)](#875149311)
*  [IsEmpty(String)](#749622332)
*  [IsMatch(String,String)](#1873162479)
*  [IsMatch(String,String,Text.RegularExpressions.RegexOptions)](#1275084559)
*  [IsMatch(String,String,Text.RegularExpressions.RegexOptions,TimeSpan)](#1085539144)
*  [IsNotEmpty(String)](#-1888150203)
*  [IsNotMatch(String,String)](#1121154969)
*  [IsNotMatch(String,String,Text.RegularExpressions.RegexOptions)](#-1852193588)
*  [IsNotMatch(String,String,Text.RegularExpressions.RegexOptions,TimeSpan)](#1190862097)
*  [IsNumeric(String)](#-378537140)
*  [Join(String,Object[])](#1718058967)
*  [Join(String,String[])](#-1580115950)
*  [Join(String,String[],Int32,Int32)](#-1637503814)
*  [Join{Tm1}(String,Collections.Generic.IEnumerable{Tm1})](#-254502670)
*  [KeepLetters(String)](#-275451735)
*  [KeepLettersAndNumbers(String)](#730166021)
*  [KeepNumbers(String)](#-792717691)
*  [KeepWhere(String,Func{Char,Boolean})](#514469802)
*  [Match(String,String)](#-1726125350)
*  [Match(String,String,Text.RegularExpressions.RegexOptions)](#833809689)
*  [Match(String,String,Text.RegularExpressions.RegexOptions,TimeSpan)](#2143808240)
*  [Matches(String,String)](#-328584351)
*  [Matches(String,String,Text.RegularExpressions.RegexOptions)](#-871066373)
*  [Matches(String,String,Text.RegularExpressions.RegexOptions,TimeSpan)](#1652987603)
*  [RemoveLetters(String)](#2127919849)
*  [RemoveLettersAndNumbers(String)](#168032780)
*  [RemoveNumbers(String)](#2133214734)
*  [RemoveWhere(String,Func{Char,Boolean})](#-1697649645)
*  [Repeat(String,Int32)](#1130701630)
*  [ReplaceByEmpty(String,String[])](#56558269)
*  [Reverse(String)](#-1513471580)
*  [SafeToInt(String)](#1755681381)
*  [SaveToBoolean(String,Nullable{Boolean})](#-533243622)
*  [SaveToByte(String,Globalization.NumberStyles,IFormatProvider,Nullable{Byte})](#735907028)
*  [SaveToByte(String,Nullable{Byte})](#-1060070701)
*  [SaveToChar(String,Nullable{Char})](#1906892386)
*  [SaveToDateTime(String,IFormatProvider,Globalization.DateTimeStyles,Nullable{DateTime})](#-33883487)
*  [SaveToDateTime(String,Nullable{DateTime})](#-2033942719)
*  [SaveToDecimal(String,Globalization.NumberStyles,IFormatProvider,Nullable{Decimal})](#-634382464)
*  [SaveToDecimal(String,Nullable{Decimal})](#595880006)
*  [SaveToDouble(String,Globalization.NumberStyles,IFormatProvider,Nullable{Double})](#-426866669)
*  [SaveToDouble(String,Nullable{Double})](#-339920018)
*  [SaveToInt16(String,Globalization.NumberStyles,IFormatProvider,Nullable{Int16})](#1021407025)
*  [SaveToInt16(String,Nullable{Int16})](#-1952655947)
*  [SaveToInt32(String,Globalization.NumberStyles,IFormatProvider,Nullable{Int32})](#146358623)
*  [SaveToInt32(String,Nullable{Int32})](#1726436756)
*  [SaveToInt64(String,Globalization.NumberStyles,IFormatProvider,Nullable{Int64})](#-589430077)
*  [SaveToInt64(String,Nullable{Int64})](#-580956850)
*  [Split(String,String,StringSplitOptions)](#1064755536)
*  [Split(String,StringSplitOptions,String[])](#1207699791)
*  [SplitLines(String)](#326863239)
*  [SplitLines(String,StringSplitOptions)](#-2097434428)
*  [SubstringLeft(String,Int32)](#-890609941)
*  [SubstringLeftSafe(String,Int32)](#-1712883926)
*  [SubstringLeftSafe(String,Int32,Int32)](#-1578799922)
*  [SubstringRight(String,Int32)](#-957049968)
*  [SubstringRightSafe(String,Int32)](#-473296642)
*  [TakeAndRemove(Int32,String@)](#353154963)
*  [ToBoolean(String)](#371650016)
*  [ToBoolean(String,IFormatProvider)](#-1172449517)
*  [ToByte(String)](#-1200679607)
*  [ToByte(String,IFormatProvider)](#-1085286199)
*  [ToChar(String)](#1687250812)
*  [ToChar(String,IFormatProvider)](#2111690947)
*  [ToDateTime(String)](#-367863244)
*  [ToDateTime(String,IFormatProvider)](#-1366061573)
*  [ToDecimal(String)](#-1200992820)
*  [ToDecimal(String,IFormatProvider)](#445507951)
*  [ToDouble(String)](#-791377283)
*  [ToDouble(String,IFormatProvider)](#-1136983003)
*  [ToEnum{Tm1}(String,Boolean)](#1984615176)
*  [ToInt16(String)](#-338283198)
*  [ToInt16(String,IFormatProvider)](#-786204402)
*  [ToInt32(String)](#-242645082)
*  [ToInt32(String,IFormatProvider)](#-23239724)
*  [ToInt64(String)](#882143292)
*  [ToInt64(String,IFormatProvider)](#1761425223)
*  [Truncate(String,Int32,String)](#974910119)
*  [TryParsBoolean(String,Boolean@)](#1848302408)
*  [TryParsByte(String,Byte@)](#2137604270)
*  [TryParsByte(String,Globalization.NumberStyles,IFormatProvider,Byte@)](#-1789464014)
*  [TryParsChar(String,Char@)](#1689881885)
*  [TryParsDateTime(String,DateTime@)](#-523331705)
*  [TryParsDateTime(String,IFormatProvider,Globalization.DateTimeStyles,DateTime@)](#-784339637)
*  [TryParsDateTimeExact(String,String,IFormatProvider,Globalization.DateTimeStyles,DateTime@)](#665132035)
*  [TryParsDateTimeExact(String,String[],IFormatProvider,Globalization.DateTimeStyles,DateTime@)](#41696990)
*  [TryParsDecimal(String,Decimal@)](#1939010654)
*  [TryParsDecimal(String,Globalization.NumberStyles,IFormatProvider,Decimal@)](#-2118679434)
*  [TryParsDouble(String,Double@)](#1488798254)
*  [TryParsDouble(String,Globalization.NumberStyles,IFormatProvider,Double@)](#-1230569089)
*  [TryParsInt16(String,Globalization.NumberStyles,IFormatProvider,Int16@)](#-1933485653)
*  [TryParsInt16(String,Int16@)](#-193299966)
*  [TryParsInt32(String,Globalization.NumberStyles,IFormatProvider,Int32@)](#931522086)
*  [TryParsInt32(String,Int32@)](#1135587761)
*  [TryParsInt64(String,Globalization.NumberStyles,IFormatProvider,Int64@)](#-1948911016)
*  [TryParsInt64(String,Int64@)](#-1994634693)
*  [TryToEnum{Tm1}(String,Tm1@,Boolean)](#-1484230718)

# Methods

### ChangeType(String,Type)
<a name="-1932784055" />

 Returns an object of the specified type and whose value is equivalent to
                the specified object.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  An object that implements the System.IConvertible interface. |
| type | Type |  The type of object to return. |
 An object whose type is conversionType and whose value is equivalent to value.-or-A
                null reference (Nothing in Visual Basic), if value is null and conversionType
                is not a value type.

### ChangeType(String,Type,IFormatProvider)
<a name="546158692" />

 Returns an object of the specified type and whose value is equivalent to
                the specified object.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  An object that implements the System.IConvertible interface. |
| type | Type |  The type of object to return. |
| formatProvider | IFormatProvider |  An object that supplies culture-specific formatting information. |
 An object whose type is conversionType and whose value is equivalent to value.-or-A
                null reference (Nothing in Visual Basic), if value is null and conversionType
                is not a value type.

### ChangeType{Tm1}(String)
<a name="-1222134490" />

 Returns an object of the specified type and whose value is equivalent to
                the specified object.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  An object that implements the System.IConvertible interface. |
 An object whose type is conversionType and whose value is equivalent to value.-or-A
                null reference (Nothing in Visual Basic), if value is null and conversionType
                is not a value type.

### ChangeType{Tm1}(String,IFormatProvider)
<a name="-61979836" />

 Returns an object of the specified type and whose value is equivalent to
                the specified object.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  An object that implements the System.IConvertible interface. |
| formatProvider | IFormatProvider |  An object that supplies culture-specific formatting information. |
 An object whose type is conversionType and whose value is equivalent to value.-or-A
                null reference (Nothing in Visual Basic), if value is null and conversionType
                is not a value type.

### CompareOrdinal(String,String)
<a name="-1805929578" />

 Compares the given strings using [System.StringComparison.Ordinal](System.StringComparison.Ordinal).

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The first string to compare. |
| compareValue | String |  The second string to compare. |
 Returns true if the given strings are equals, otherwise false.

### CompareOrdinalIgnoreCase(String,String)
<a name="-917887725" />

 Compares the given strings using [System.StringComparison.OrdinalIgnoreCase](System.StringComparison.OrdinalIgnoreCase).

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The first string to compare. |
| compareValue | String |  The second string to compare. |
 Returns true if the given strings are equals, otherwise false.

### ConcatAll(Object[])
<a name="1756320101" />

 Concatenates all given values.

|Name|Type|Description|
|:---|:---|:----------|
| values | Object[] |  All values to concatenate. |
 The concatenation of all values.

### ConcatAll(String,Object[])
<a name="-210340664" />

 Concatenates all given values.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The first string to concatenate. |
| values | Object[] |  All values to concatenate. |
 The concatenation of all values.

### ConcatAll(String,String[])
<a name="-723139885" />

 Concatenates all given strings.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The first string to concatenate. |
| strings | String[] |  All strings to concatenate. |
 The concatenation of all strings.

### ConcatAll(String[])
<a name="1556428118" />

 Concatenates all given strings.

|Name|Type|Description|
|:---|:---|:----------|
| strings | String[] |  All strings to concatenate. |
 The concatenation of all strings.

### ContainsAll(String,String[])
<a name="-510683450" />

 Checks if the string contains all values given.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to check. |
| values | String[] |  A list of string values. |
 Returns true if the string contains all values, otherwise false.

### ContainsAll(String,StringComparison,String[])
<a name="123819274" />

 Checks if the string contains all values given.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to check. |
| comparisonType | StringComparison |  Type of the comparison. |
| values | String[] |  A list of string values. |
 Returns true if the string contains all values, otherwise false.

### ContainsAny(String,String[])
<a name="-198133033" />

 Checks if the string contains any of the values given.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to check. |
| values | String[] |  The values to search for. |
 Returns true if the string contains any of the values given, otherwise false.

### ContainsAny(String,StringComparison,String[])
<a name="635731712" />

 Checks if the string contains any of the values given.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to check. |
| values | StringComparison |  The values to search for. |
| comparisonType | String[] |  The string comparison type. |
 Returns true if the string contains any of the values given, otherwise false.

### Extract(String,Func{Char,Boolean})
<a name="1126057678" />

 Extracts parts of the input string, based on the predicate given.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to extract. |
| predicate | Func{Char,Boolean} |  The predicate. |
 The extracted parts of the input string.

### ExtractAllDecimal(String,Int32)
<a name="-66951571" />

 Extracts all Decimals from the the given string.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to extract the decimals from. |
| startIndex | Int32 |  The start index of the string. |
 The extracted decimals.

### ExtractAllDouble(String,Int32)
<a name="-1491891025" />

 Extracts all Doubles from the the given string.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to extract the doubles from. |
| startIndex | Int32 |  The start index of the string. |
 The extracted doubles.

### ExtractAllFloatingNumbers(String,Int32)
<a name="-1769590406" />

 Extracts all floating point numbers from the the given string.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to extract the decimal from. |
| startIndex | Int32 |  The start index of the string. |
 The extracted floating point numbers as strings.

### ExtractAllInt16(String,Int32)
<a name="779324974" />

 Extracts all Int16 from the the given string.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to extract the decimal from. |
| startIndex | Int32 |  The start index of the string. |
 The extracted Int16.

### ExtractAllInt32(String,Int32)
<a name="-2011190036" />

 Extracts all Int32 from the the given string.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to extract the decimal from. |
| startIndex | Int32 |  The start index of the string. |
 The extracted Int32.

### ExtractAllInt64(String,Int32)
<a name="-1344227702" />

 Extracts all Int64 from the the given string.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to extract the decimal from. |
| startIndex | Int32 |  The start index of the string. |
 The extracted Int64.

### ExtractAllNumbers(String,Int32)
<a name="1131526893" />

 Extracts all numbers from the the given string.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to extract the decimal from. |
| startIndex | Int32 |  The start index of the string. |
 The extracted numbers as string.

### ExtractFirstDecimal(String,Int32)
<a name="946394645" />

 Extracts the first Decimal from the the given string.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to extract the decimal from. |
| startIndex | Int32 |  The start index of the string. |
 The extracted decimal.

### ExtractFirstDouble(String,Int32)
<a name="1294295997" />

 Extracts the first double from the the given string.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to extract the decimal from. |
| startIndex | Int32 |  The start index of the string. |
 The extracted double.

### ExtractFirstInt16(String,Int32)
<a name="-863078640" />

 Extracts the first Int16 from the the given string.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to extract the decimal from. |
| startIndex | Int32 |  The start index of the string. |
 The extracted Int16.

### ExtractFirstInt32(String,Int32)
<a name="-119246935" />

 Extracts the first Int32 from the the given string.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to extract the decimal from. |
| startIndex | Int32 |  The start index of the string. |
 The extracted Int32.

### ExtractFirstInt64(String,Int32)
<a name="703872734" />

 Extracts the first Int64 from the the given string.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to extract the decimal from. |
| startIndex | Int32 |  The start index of the string. |
 The extracted Int64.

### ExtractFloatingNumber(String,Int32)
<a name="-1264304036" />

 Extracts the first floating point number from the the given string.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to extract the number from. |
| startIndex | Int32 |  The start index of the string. |
 The extracted floating point number as string.

### ExtractLetters(String)
<a name="-1080773088" />

 Extracts all letters of the input string.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to extract the letters from. |
 The extracted letters.

### ExtractNumber(String,Int32)
<a name="-815307819" />

 Extracts the first none floating point number from the the given string.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to extract the number from. |
| startIndex | Int32 |  The start index of the string. |
 The extracted number as string.

### ExtractNumbers(String)
<a name="-1416752450" />

 Extracts all numbers of the input string.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to extract the numbers from. |
 The extracted numbers.

### F(String,IFormatProvider,Object[])
<a name="-201972894" />

 Replaces the format item in a specified [System.String](System.String) with the [System.String](System.String) representation of a
                corresponding [System.Object](System.Object) in a specified array.

|Name|Type|Description|
|:---|:---|:----------|
| format | String |  The [System.String](System.String) containing the format items. |
| args | IFormatProvider |  The array containing all the corresponding values. |
| formatProvider | Object[] |  The format provider. |
 A copy of format in which the format items have been replaced by the [System.String](System.String) representation of the corresponding objects in **args**.

### F(String,Object)
<a name="140354590" />

 Replaces one or more format items in a specified string with the string representation of a specified object.

|Name|Type|Description|
|:---|:---|:----------|
| format | String |  The [System.String](System.String) containing the format items. |
| arg0 | Object |  The first argument. |
 A copy of format in which the format items have been replaced by the [System.String](System.String) representation of the corresponding argument.

### F(String,Object,Object)
<a name="123434545" />

 Replaces one or more format items in a specified string with the string representation of a specified object.

|Name|Type|Description|
|:---|:---|:----------|
| format | String |  The [System.String](System.String) containing the format items. |
| arg0 | Object |  The first argument. |
| arg1 | Object |  The second argument. |
 A copy of format in which the format items have been replaced by the [System.String](System.String) representation of the corresponding argument.

### F(String,Object,Object,Object)
<a name="-1484046315" />

 Replaces one or more format items in a specified string with the string representation of a specified object.

|Name|Type|Description|
|:---|:---|:----------|
| format | String |  The [System.String](System.String) containing the format items. |
| arg0 | Object |  The first argument. |
| arg1 | Object |  The second argument. |
| arg2 | Object |  The third argument. |
 A copy of format in which the format items have been replaced by the [System.String](System.String) representation of the corresponding argument.

### F(String,Object[])
<a name="-316843547" />

 Replaces the format item in a specified [System.String](System.String) with the [System.String](System.String) representation of a
                corresponding [System.Object](System.Object) in a specified array.

|Name|Type|Description|
|:---|:---|:----------|
| format | String |  The [System.String](System.String) containing the format items. |
| args | Object[] |  The array containing all the corresponding values. |
 A copy of format in which the format items have been replaced by the [System.String](System.String) representation of the corresponding objects in **args**.

### FormatFileExtension(String)
<a name="-991016891" />

 Formats the given file extension.

> **Remarks** Formatted extension will have the following format: ".txt". 

|Name|Type|Description|
|:---|:---|:----------|
| fileExtension | String |  The file extension to format. |
 The correct formatted file extension.

### GetAfter(String,Char,Int32)
<a name="-1657762990" />

 Gets the part of the string after the specified value, starting at the given start index.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
| value | Char |  The value to search. |
| startIndex | Int32 |  The start index of the substring. |
 The string after the specified value.

### GetAfter(String,Char,Int32,Int32)
<a name="-833351256" />

 Gets the part of the string after the specified value, starting at the given start index
                and ending after the specified number of characters.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
| value | Char |  The value to search. |
| startIndex | Int32 |  The start index of the string. |
| length | Int32 |  The length of the string, from the start index. |
 The string after the specified value.

### GetAfter(String,String,Int32)
<a name="59088498" />

 Gets the part of the string after the specified value, starting at the given start index.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
| value | String |  The value to search. |
| startIndex | Int32 |  The start index of the substring. |
 The string after the specified value.

### GetAfter(String,String,Int32,Int32)
<a name="500349740" />

 Gets the part of the string after the specified value, starting at the given start index
                and ending after the specified number of characters.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
| value | String |  The value to search. |
| startIndex | Int32 |  The start index of the string. |
| length | Int32 |  The length of the string, from the start index. |
 The string after the specified value.

### GetBefore(String,Char,Int32)
<a name="238905717" />

 Gets the part of the string before the specified value, starting at the given start index.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
| value | Char |  The value to search for. |
| startIndex | Int32 |  The start index of the string. |
 The part of the string before the specified value, starting at the given start index.
                Or an empty string if the given string doesn't contain the given value.

### GetBefore(String,Char,Int32,Int32)
<a name="-1411880411" />

 Gets the part of the string before the specified value, starting at the given start index
                and ending after the specified number of characters.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
| value | Char |  The value to search for. |
| startIndex | Int32 |  The start index of the string. |
| length | Int32 |  The length of the string, from the start index. |
 The part of the string before the specified value, starting at the given start index.
                Or an empty string if the given string doesn't contain the given value.

### GetBefore(String,String,Int32)
<a name="1183260741" />

 Gets the part of the string before the specified value, starting at the given start index.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
| value | String |  The value to search for. |
| startIndex | Int32 |  The start index of the string. |
 The part of the string before the specified value, starting at the given start index.
                Or an empty string if the given string doesn't contain the given value.

### GetBefore(String,String,Int32,Int32)
<a name="1511413491" />

 Gets the part of the string before the specified value, starting at the given start index
                and ending after the specified number of characters.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
| value | String |  The value to search for. |
| startIndex | Int32 |  The start index of the string. |
| length | Int32 |  The length of the string, from the start index. |
 The part of the string before the specified value, starting at the given start index.
                Or an empty string if the given string doesn't contain the given value.

### GetBetween(String,Char,Char,Int32)
<a name="1088576667" />

 Gets the part of the input string between the before and after value, starting at the given start index.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
| before | Char |  The before value. |
| after | Char |  The after value. |
| startIndex | Int32 |  The start index of the string. |
 The part of the string between the before and after value.

### GetBetween(String,Char,Char,Int32,Int32)
<a name="-225146135" />

 Gets the part of the input string between the before and after value, starting at the given start index,
                and ending after the specified number of characters.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
| before | Char |  The before value. |
| after | Char |  The after value. |
| startIndex | Int32 |  The start index of the string. |
| length | Int32 |  The length of the string, from the start index. |
 The part of the string between the before and after value.

### GetBetween(String,String,String,Int32)
<a name="-1771573574" />

 Gets the part of the input string between the before and after value, starting at the given start index.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
| before | String |  The before value. |
| after | String |  The after value. |
| startIndex | Int32 |  The start index of the string. |
 The part of the string between the before and after value.

### GetBetween(String,String,String,Int32,Int32)
<a name="-1100710161" />

 Gets the part of the input string between the before and after value, starting at the given start index,
                and ending after the specified number of characters.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
| before | String |  The before value. |
| after | String |  The after value. |
| startIndex | Int32 |  The start index of the string. |
| length | Int32 |  The length of the string, from the start index. |
 The part of the string between the before and after value.

### GetFileExtension(String)
<a name="-1332637371" />

 Gets the extension of the given file.

|Name|Type|Description|
|:---|:---|:----------|
| fileName | String |  The name of the file. |
 The file extension.

### IfNotEmpty(String,String)
<a name="354316401" />

 Returns the input value if it's not empty, otherwise the alternative value.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The input string. |
| alternativeValue | String |  The alternative value. |
 The input or the alternative value.

### IsAlpha(String)
<a name="-1530957085" />

 Checks if the string is alpha.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to check. |
 Returns true if the string is alpha only, otherwise false.

### IsAlphaNumeric(String)
<a name="875149311" />

 Checks if the string is alpha numeric.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to check. |
 Returns true if the string is alpha numeric, otherwise false.

### IsEmpty(String)
<a name="749622332" />

 Gets whether the given [System.String](System.String) is empty or not.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The [System.String](System.String) to check. |
 A value of true if the given [System.String](System.String) is empty, otherwise false.

### IsMatch(String,String)
<a name="1873162479" />

 Gets whether a [System.Text.RegularExpressions.Regex](System.Text.RegularExpressions.Regex) with the specified pattern finds a match in the specified input [System.String](System.String).

|Name|Type|Description|
|:---|:---|:----------|
| input | String |  The [System.String](System.String) to search for a match. |
| pattern | String |  The regular expression pattern used by the [System.Text.RegularExpressions.Regex](System.Text.RegularExpressions.Regex). |
 A value of true if the regular expression finds a match, otherwise false.

### IsMatch(String,String,Text.RegularExpressions.RegexOptions)
<a name="1275084559" />

 Gets whether a [System.Text.RegularExpressions.Regex](System.Text.RegularExpressions.Regex) with the specified pattern finds a match in the specified input [System.String](System.String).

|Name|Type|Description|
|:---|:---|:----------|
| input | String |  The [System.String](System.String) to search for a match. |
| pattern | String |  The regular expression pattern used by the [System.Text.RegularExpressions.Regex](System.Text.RegularExpressions.Regex). |
| options | Text.RegularExpressions.RegexOptions |  The regular expression options used by the [System.Text.RegularExpressions.Regex](System.Text.RegularExpressions.Regex). |
 A value of true if the regular expression finds a match, otherwise false.

### IsMatch(String,String,Text.RegularExpressions.RegexOptions,TimeSpan)
<a name="1085539144" />

 Gets whether a [System.Text.RegularExpressions.Regex](System.Text.RegularExpressions.Regex) with the specified pattern finds a match in the specified input [System.String](System.String).

|Name|Type|Description|
|:---|:---|:----------|
| input | String |  The [System.String](System.String) to search for a match. |
| pattern | String |  The regular expression pattern used by the [System.Text.RegularExpressions.Regex](System.Text.RegularExpressions.Regex). |
| options | Text.RegularExpressions.RegexOptions |  The regular expression options used by the [System.Text.RegularExpressions.Regex](System.Text.RegularExpressions.Regex). |
| timeOut | TimeSpan |  The timeout for the match operation. |
 A value of true if the regular expression finds a match, otherwise false.

### IsNotEmpty(String)
<a name="-1888150203" />

 Gets whether the given [System.String](System.String) is empty or not.

|Name|Type|Description|
|:---|:---|:----------|
| input | String |  The [System.String](System.String) to check. |
 A value of true if the given [System.String](System.String) is not empty, otherwise false.

### IsNotMatch(String,String)
<a name="1121154969" />

 Gets whether a [System.Text.RegularExpressions](System.Text.RegularExpressions) with the specified pattern finds not a match in the
                specified input [System.String](System.String).

|Name|Type|Description|
|:---|:---|:----------|
| input | String |  The [System.String](System.String) to search for a match. |
| pattern | String |  The regular expression pattern used by the [System.Text.RegularExpressions.Regex](System.Text.RegularExpressions.Regex). |
 A value of true if the regular expression doesn't find a match, otherwise false.

### IsNotMatch(String,String,Text.RegularExpressions.RegexOptions)
<a name="-1852193588" />

 Gets whether a [System.Text.RegularExpressions.Regex](System.Text.RegularExpressions.Regex) with the specified pattern finds not a match in the specified input [System.String](System.String).

|Name|Type|Description|
|:---|:---|:----------|
| input | String |  The [System.String](System.String) to search for a match. |
| pattern | String |  The regular expression pattern used by the [System.Text.RegularExpressions.Regex](System.Text.RegularExpressions.Regex). |
| options | Text.RegularExpressions.RegexOptions |  The regular expression options used by the [System.Text.RegularExpressions.Regex](System.Text.RegularExpressions.Regex). |
 A value of true if the regular expression doesn't find a match, otherwise false.

### IsNotMatch(String,String,Text.RegularExpressions.RegexOptions,TimeSpan)
<a name="1190862097" />

 Gets whether a [System.Text.RegularExpressions.Regex](System.Text.RegularExpressions.Regex) with the specified pattern finds not a match in the specified input [System.String](System.String).

|Name|Type|Description|
|:---|:---|:----------|
| input | String |  The [System.String](System.String) to search for a match. |
| pattern | String |  The regular expression pattern used by the [System.Text.RegularExpressions.Regex](System.Text.RegularExpressions.Regex). |
| options | Text.RegularExpressions.RegexOptions |  The regular expression options used by the [System.Text.RegularExpressions.Regex](System.Text.RegularExpressions.Regex). |
| timeOut | TimeSpan |  The timeout for the match operation. |
 A value of true if the regular expression doesn't find a match, otherwise false.

### IsNumeric(String)
<a name="-378537140" />

 Checks if the string is numeric.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to check. |
 Returns true if the string is numeric only, otherwise false.

### Join(String,Object[])
<a name="1718058967" />

 Concatenates all the elements of a object array, using the specified separator between each element.

|Name|Type|Description|
|:---|:---|:----------|
| separator | String |  The string to use as a separator.
                Is included in the returned string only if it has more than one element. |
| values | Object[] |  An array that contains the elements to concatenate. |
 A string that consists of the elements in  delimited by the  string.
                If is an empty array, the method returns String.Empty.

### Join(String,String[])
<a name="-1580115950" />

 Concatenates all the elements of a string array, using the specified separator between each element.

|Name|Type|Description|
|:---|:---|:----------|
| separator | String |  The string to use as a separator.
                Is included in the returned string only if it has more than one element. |
| values | String[] |  An array that contains the elements to concatenate. |
 A string that consists of the elements in  delimited by the  string.
                If is an empty array, the method returns String.Empty.

### Join(String,String[],Int32,Int32)
<a name="-1637503814" />

 Concatenates all the elements of a string array, using the specified separator between each element.

|Name|Type|Description|
|:---|:---|:----------|
| separator | String |  The string to use as a separator.
                Is included in the returned string only if it has more than one element. |
| values | String[] |  An array that contains the elements to concatenate. |
| startIndex | Int32 |  The first element in to use. |
| count | Int32 |  The number of elements of to use. |
 A string that consists of the elements in  delimited by the  string.
                If is an empty array, the method returns String.Empty.

### Join{Tm1}(String,Collections.Generic.IEnumerable{Tm1})
<a name="-254502670" />

 Concatenates all the elements of a IEnumerable, using the specified separator between each element.

|Name|Type|Description|
|:---|:---|:----------|
| separator | String |  The string to use as a separator.
                Is included in the returned string only if it has more than one element. |
| values | Collections.Generic.IEnumerable{Tm1} |  An IEnumerable that contains the elements to concatenate. |
 A string that consists of the elements in  delimited by the string.
                If is an empty IEnumerable, the method returns String.Empty.

### KeepLetters(String)
<a name="-275451735" />

 Removes all characters which aren't letters.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
 A new string containing the letters of the input string.

### KeepLettersAndNumbers(String)
<a name="730166021" />

 Removes all characters which aren't letters or numbers.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
 A new string containing the letters and numbers of the input string.

### KeepNumbers(String)
<a name="-792717691" />

 Removes all characters which aren't numbers.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
 A new string containing the numbers of the input string.

### KeepWhere(String,Func{Char,Boolean})
<a name="514469802" />

 Returns a string which only contains the characters matching the given predicate.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
| predicate | Func{Char,Boolean} |  The predicate. |
 Returns a string which only contains the characters matching the given predicate.

### Match(String,String)
<a name="-1726125350" />

 Searches the specified input string for the first occurrence of the specified regular expression.

|Name|Type|Description|
|:---|:---|:----------|
| input | String |  The string to search for a match. |
| pattern | String |  The regular expression pattern to match. |
 An object that contains information about the match.

### Match(String,String,Text.RegularExpressions.RegexOptions)
<a name="833809689" />

 Searches the input string for the first occurrence of the specified regular expression, using the specified
                matching options.

|Name|Type|Description|
|:---|:---|:----------|
| input | String |  The string to search for a match. |
| pattern | String |  The regular expression pattern to match. |
| options | Text.RegularExpressions.RegexOptions |  A bitwise combination of the enumeration values that provide options for matching. |
 An object that contains information about the match.

### Match(String,String,Text.RegularExpressions.RegexOptions,TimeSpan)
<a name="2143808240" />

 Searches the input string for the first occurrence of the specified regular expression, using the specified
                matching options.

|Name|Type|Description|
|:---|:---|:----------|
| input | String |  The string to search for a match. |
| pattern | String |  The regular expression pattern to match. |
| options | Text.RegularExpressions.RegexOptions |  A bitwise combination of the enumeration values that provide options for matching. |
| timeOut | TimeSpan |  The timeout for the regular expression operation. |
 An object that contains information about the match.

### Matches(String,String)
<a name="-328584351" />

 Searches the specified input string for all occurrences of a specified regular expression.

|Name|Type|Description|
|:---|:---|:----------|
| input | String |  The string to search for a match. |
| pattern | String |  The regular expression pattern to match. |
 A collection of the  objects found by the search. If no matches are found, the method returns an empty
                collection object.

### Matches(String,String,Text.RegularExpressions.RegexOptions)
<a name="-871066373" />

 Searches the specified input string for all occurrences of a specified regular expression, using the
                specified matching options.

|Name|Type|Description|
|:---|:---|:----------|
| input | String |  The string to search for a match. |
| pattern | String |  The regular expression pattern to match. |
| options | Text.RegularExpressions.RegexOptions |  A bitwise combination of the enumeration values that specify options for matching. |
 A collection of the  objects found by the search. If no matches are found, the method returns an empty
                collection object.

### Matches(String,String,Text.RegularExpressions.RegexOptions,TimeSpan)
<a name="1652987603" />

 Searches the specified input string for all occurrences of a specified regular expression, using the
                specified matching options.

|Name|Type|Description|
|:---|:---|:----------|
| input | String |  The string to search for a match. |
| pattern | String |  The regular expression pattern to match. |
| options | Text.RegularExpressions.RegexOptions |  A bitwise combination of the enumeration values that specify options for matching. |
| timeOut | TimeSpan |  The timeout for the regular expression operation. |
 A collection of the  objects found by the search. If no matches are found, the method returns an empty
                collection object.

### RemoveLetters(String)
<a name="2127919849" />

 Removes all letters from the given string.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
 The given string without any letters.

### RemoveLettersAndNumbers(String)
<a name="168032780" />

 Removes all letters and numbers from the given string.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
 The given string without any letters or numbers.

### RemoveNumbers(String)
<a name="2133214734" />

 Removes all numbers from the given string.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
 The given string without any numbers.

### RemoveWhere(String,Func{Char,Boolean})
<a name="-1697649645" />

 Removes some characters from the given string, based on the predicate specified.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
| predicate | Func{Char,Boolean} |  The predicate. |
 The input string without any of the removed characters.

### Repeat(String,Int32)
<a name="1130701630" />

 Repeats the given string a specified number of times.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
| repeatCount | Int32 |  The number of repeats. |
 The repeated string.

### ReplaceByEmpty(String,String[])
<a name="56558269" />

 Replace all given values by an empty string.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The input string. |
| values | String[] |  A list of all values to replace. |
 A string with all specified values replaced by an empty string.

### Reverse(String)
<a name="-1513471580" />

 Reverses the given string.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to reverse. |
 The reversed string.

### SafeToInt(String)
<a name="1755681381" />

 Tries to convert the given [System.String](System.String) into a [System.Int32](System.Int32).

|Name|Type|Description|
|:---|:---|:----------|
| input | String |  The [System.String](System.String) to convert. |
 If the conversion is successfully the content of the given [System.String](System.String) as [System.Int32](System.Int32) ,
                otherwise null.

### SaveToBoolean(String,Nullable{Boolean})
<a name="-533243622" />

 Converts the given string to a boolean.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| defaultValue | Nullable{Boolean} |  The default value, returned if the parsing fails. |
 The boolean.

### SaveToByte(String,Globalization.NumberStyles,IFormatProvider,Nullable{Byte})
<a name="735907028" />

 Converts the given string to a byte.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| numberStyle | Globalization.NumberStyles |  The number format. |
| formatProvider | IFormatProvider |  The format formatProvider. |
| defaultValue | Nullable{Byte} |  The default value, returned if the parsing fails. |
 The byte.

### SaveToByte(String,Nullable{Byte})
<a name="-1060070701" />

 Converts the given string to a byte.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| defaultValue | Nullable{Byte} |  The default value, returned if the parsing fails. |
 The byte.

### SaveToChar(String,Nullable{Char})
<a name="1906892386" />

 Converts the given string to a char.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| defaultValue | Nullable{Char} |  The default value, returned if the parsing fails. |
 The char.

### SaveToDateTime(String,IFormatProvider,Globalization.DateTimeStyles,Nullable{DateTime})
<a name="-33883487" />

 Converts the given string to a date time value.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| formatProvider | IFormatProvider |  The format provider. |
| dateTimeStyle | Globalization.DateTimeStyles |  The date time style. |
| defaultValue | Nullable{DateTime} |  The default value, returned if the parsing fails. |
 The date time value.

### SaveToDateTime(String,Nullable{DateTime})
<a name="-2033942719" />

 Converts the given string to a date time value.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| defaultValue | Nullable{DateTime} |  The default value, returned if the parsing fails. |
 The date time value.

### SaveToDecimal(String,Globalization.NumberStyles,IFormatProvider,Nullable{Decimal})
<a name="-634382464" />

 Converts the given string to a decimal.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| numberStyle | Globalization.NumberStyles |  A bitwise combination of enumeration values that indicates the permitted
                format of value. A typical value to specify is System.Globalization.NumberStyles.Number. |
| formatProvider | IFormatProvider |  An object that supplies culture-specific parsing information about value. |
| defaultValue | Nullable{Decimal} |  The default value, returned if the parsing fails. |
 The decimal.

### SaveToDecimal(String,Nullable{Decimal})
<a name="595880006" />

 Converts the given string to a decimal.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| defaultValue | Nullable{Decimal} |  The default value, returned if the parsing fails. |
 The decimal.

### SaveToDouble(String,Globalization.NumberStyles,IFormatProvider,Nullable{Double})
<a name="-426866669" />

 Converts the given string to a double.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| numberStyle | Globalization.NumberStyles |  A bitwise combination of [System.Globalization.NumberStyles](System.Globalization.NumberStyles) values that indicates
                the permitted format of s. A typical value to specify is [System.Globalization.NumberStyles.Float](System.Globalization.NumberStyles.Float) combined with [System.Globalization.NumberStyles.AllowThousands](System.Globalization.NumberStyles.AllowThousands) |
| formatProvider | IFormatProvider |  An [System.IFormatProvider](System.IFormatProvider) that supplies culture-specific formatting information
                about s. |
| defaultValue | Nullable{Double} |  The default value, returned if the parsing fails. |
 The double.

### SaveToDouble(String,Nullable{Double})
<a name="-339920018" />

 Converts the given string to a double.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| defaultValue | Nullable{Double} |  The default value, returned if the parsing fails. |
 The double.

### SaveToInt16(String,Globalization.NumberStyles,IFormatProvider,Nullable{Int16})
<a name="1021407025" />

 Converts the given string to a Int16.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| numberStyle | Globalization.NumberStyles |  A bitwise combination of enumeration values that indicates the numberStyle elements
                that can be present in value. A typical value to specify is [System.Globalization.NumberStyles.Integer](System.Globalization.NumberStyles.Integer). |
| formatProvider | IFormatProvider |  An object that supplies culture-specific formatting information about value. |
| defaultValue | Nullable{Int16} |  The default value, returned if the parsing fails. |
 Returns the converted Int16.

### SaveToInt16(String,Nullable{Int16})
<a name="-1952655947" />

 Converts the given string to a Int16.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| defaultValue | Nullable{Int16} |  The default value, returned if the parsing fails. |
 Returns the converted Int16.

### SaveToInt32(String,Globalization.NumberStyles,IFormatProvider,Nullable{Int32})
<a name="146358623" />

 Converts the given string to a Int32.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| numberStyle | Globalization.NumberStyles |  A bitwise combination of enumeration values that indicates the numberStyle elements
                that can be present in value. A typical value to specify is [System.Globalization.NumberStyles.Integer](System.Globalization.NumberStyles.Integer). |
| formatProvider | IFormatProvider |  An object that supplies culture-specific formatting information about value. |
| defaultValue | Nullable{Int32} |  The default value, returned if the parsing fails. |
 Returns the converted Int32.

### SaveToInt32(String,Nullable{Int32})
<a name="1726436756" />

 Converts the given string to a Int32.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| defaultValue | Nullable{Int32} |  The default value, returned if the parsing fails. |
 Returns the converted Int32.

### SaveToInt64(String,Globalization.NumberStyles,IFormatProvider,Nullable{Int64})
<a name="-589430077" />

 Converts the given string to a Int64.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| numberStyle | Globalization.NumberStyles |  A bitwise combination of enumeration values that indicates the numberStyle elements
                that can be present in value. A typical value to specify is [System.Globalization.NumberStyles.Integer](System.Globalization.NumberStyles.Integer). |
| formatProvider | IFormatProvider |  An object that supplies culture-specific formatting information about value. |
| defaultValue | Nullable{Int64} |  The default value, returned if the parsing fails. |
 Returns the converted Int64.

### SaveToInt64(String,Nullable{Int64})
<a name="-580956850" />

 Converts the given string to a Int64.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| defaultValue | Nullable{Int64} |  The default value, returned if the parsing fails. |
 Returns the converted Int64.

### Split(String,String,StringSplitOptions)
<a name="1064755536" />

 Returns a string array that contains the substrings in this string that are
                delimited by the given separator. A parameter specifies
                whether to return empty array elements.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to split. |
| separator | String |  A string that delimit the substrings in this string. |
| stringSplitOption | StringSplitOptions |  [System.StringSplitOptions.RemoveEmptyEntries](System.StringSplitOptions.RemoveEmptyEntries) to omit empty array elements
                from the array returned; or System.StringSplitOptions.None to include empty
                array elements in the array returned. |
 Returns an array whose elements contain the substrings in this string that are delimited by the separator.

### Split(String,StringSplitOptions,String[])
<a name="1207699791" />

 Returns a string array that contains the substrings in this string that are
                delimited by elements of a specified string array. A parameter specifies
                whether to return empty array elements.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to split. |
| separators | StringSplitOptions |  An array of strings that delimit the substrings in this string, an empty
                array that contains no delimiters, or null. |
| stringSplitOption | String[] |  [System.StringSplitOptions.RemoveEmptyEntries](System.StringSplitOptions.RemoveEmptyEntries) to omit empty array elements
                from the array returned; or System.StringSplitOptions.None to include empty
                array elements in the array returned. |
 Returns an array whose elements contain the substrings in this string that are delimited
                by one or more strings in separator.

### SplitLines(String)
<a name="326863239" />

 Splits the given string at each line break ( [System.Environment.NewLine](System.Environment.NewLine) ).

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to split. |
 Returns an array whose elements contain the substrings in this string that are delimited by [System.Environment.NewLine](System.Environment.NewLine).

### SplitLines(String,StringSplitOptions)
<a name="-2097434428" />

 Splits the given string at each line break ( [System.Environment.NewLine](System.Environment.NewLine) ).

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to split. |
| stringSplitOptions | StringSplitOptions |  [System.StringSplitOptions.RemoveEmptyEntries](System.StringSplitOptions.RemoveEmptyEntries) to omit empty array elements
                from the array returned; or System.StringSplitOptions.None to include empty
                array elements in the array returned. |
 Returns an array whose elements contain the substrings in this string that are delimited by [System.Environment.NewLine](System.Environment.NewLine).

### SubstringLeft(String,Int32)
<a name="-890609941" />

 Returns the specified number of characters from the start of the string.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to get the substring of. |
| length | Int32 |  The number of characters. |
 Returns the specified number of characters from the start of the string.

### SubstringLeftSafe(String,Int32)
<a name="-1712883926" />

 Returns the specified number of characters from the start of the string.
                Checks if the given length is valid, if not it uses the length of the string.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to get the substring of. |
| length | Int32 |  The number of characters. |
 Returns the specified number of characters from the start of the string.

### SubstringLeftSafe(String,Int32,Int32)
<a name="-1578799922" />

 Returns the specified number of characters from the start index.
                Checks if the given start index and length is valid, if not it uses the length of the string.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to get the substring of. |
| startIndex | Int32 |  The start index. |
| length | Int32 |  The number of characters. |
 Returns the specified number of characters from the start index of the string.

### SubstringRight(String,Int32)
<a name="-957049968" />

 Returns the specified number of characters from the end of the string.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to get the substring of. |
| length | Int32 |  The number of characters. |
 Returns the specified number of characters from the end of the string.

### SubstringRightSafe(String,Int32)
<a name="-473296642" />

 Returns the specified number of characters from the end of the string.
                Checks if the given length is valid, if not it uses the length of the string.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to get the substring of. |
| length | Int32 |  The number of characters. |
 Returns the specified number of characters from the end of the string.

### TakeAndRemove(Int32,String@)
<a name="353154963" />

 Returns a specified number of characters from the start of the given value
                and removes the returned characters from the value.

|Name|Type|Description|
|:---|:---|:----------|
| value | Int32 |  The source value. |
| count | String@ |  The numbers of characters to return. |
 A [System.String](System.String) that contains the specified number of chars.

### ToBoolean(String)
<a name="371650016" />

 Converts the given string to a boolean.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
 The boolean.

### ToBoolean(String,IFormatProvider)
<a name="-1172449517" />

 Converts the given string to a boolean.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 The boolean.

### ToByte(String)
<a name="-1200679607" />

 Converts the given string to a byte.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
 The byte.

### ToByte(String,IFormatProvider)
<a name="-1085286199" />

 Converts the given string to a byte.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 The byte.

### ToChar(String)
<a name="1687250812" />

 Converts the given string to a char.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
 The char.

### ToChar(String,IFormatProvider)
<a name="2111690947" />

 Converts the given string to a char.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 The char.

### ToDateTime(String)
<a name="-367863244" />

 Converts the given string to a date time value.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
 The date time value.

### ToDateTime(String,IFormatProvider)
<a name="-1366061573" />

 Converts the given string to a date time value.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 The date time value.

### ToDecimal(String)
<a name="-1200992820" />

 Converts the given string to a decimal.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
 The decimal.

### ToDecimal(String,IFormatProvider)
<a name="445507951" />

 Converts the given string to a decimal.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 The decimal.

### ToDouble(String)
<a name="-791377283" />

 Converts the given string to a double.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
 The double.

### ToDouble(String,IFormatProvider)
<a name="-1136983003" />

 Converts the given string to a double.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 The double.

### ToEnum{Tm1}(String,Boolean)
<a name="1984615176" />

 Converts a string to an enumeration.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The String value to convert. |
| ignoreCase | Boolean |  Determines whether or not to ignore the casing of the string. |
 Returns the converted enumeration value.

### ToInt16(String)
<a name="-338283198" />

 Converts the given string to a Int16.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
 Returns the converted Int16.

### ToInt16(String,IFormatProvider)
<a name="-786204402" />

 Converts the given string to a Int16.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 Returns the converted Int16.

### ToInt32(String)
<a name="-242645082" />

 Converts the given string to a Int32.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
 The Int32.

### ToInt32(String,IFormatProvider)
<a name="-23239724" />

 Converts the given string to a Int32.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 The Int32.

### ToInt64(String)
<a name="882143292" />

 Converts the given string to a Int64.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
 Returns the converted Int64.

### ToInt64(String,IFormatProvider)
<a name="1761425223" />

 Converts the given string to a Int64.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 Returns the converted Int64.

### Truncate(String,Int32,String)
<a name="974910119" />

 A string extension method that truncates.

|Name|Type|Description|
|:---|:---|:----------|
| str | String |  The string to truncate. |
| maxLength | Int32 |  The maximum length of the truncated string. |
| suffix | String |  The stuffix of the truncated string. |
 The truncated string.

### TryParsBoolean(String,Boolean@)
<a name="1848302408" />

 Tries to convert the specified string representation of a logical value to
                its System.Boolean equivalent. A return value indicates whether the conversion
                succeeded or failed.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  A string containing the value to convert. |
| outValue | Boolean@ |  When this method returns, if the conversion succeeded, contains true if value
                is equal to System.Boolean.TrueString or false if value is equal to System.Boolean.FalseString.
                If the conversion failed, contains false. The conversion fails if value is
                null or is not equal to the value of either the System.Boolean.TrueString
                or System.Boolean.FalseString field.
                The parsed value. |
 Returns true if the parsing was successful, otherwise false.

### TryParsByte(String,Byte@)
<a name="2137604270" />

 Tries to convert the string representation of a number to its System.Byte
                equivalent, and returns a value that indicates whether the conversion succeeded.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  A string that contains a number to convert. The string is interpreted using
                the System.Globalization.NumberStyles.Integer numberStyle.
                The string to pars. |
| outValue | Byte@ |  The parsed value.
                When this method returns, contains the System.Byte value equivalent to the
                number contained in s if the conversion succeeded, or zero if the conversion
                failed. This parameter is passed uninitialized. |
 Returns true if the parsing was successful, otherwise false.

### TryParsByte(String,Globalization.NumberStyles,IFormatProvider,Byte@)
<a name="-1789464014" />

 Converts the string representation of a number in a specified numberStyle and culture-specific
                format to its System.Byte equivalent. A return value indicates whether the
                conversion succeeded or failed.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  A string containing a number to convert. The string is interpreted using
                the numberStyle specified by numberStyle. |
| numberStyle | Globalization.NumberStyles |  A bitwise combination of enumeration values that indicates the numberStyle elements
                that can be present in s. A typical value to specify is System.Globalization.NumberStyles.Integer. |
| formatProvider | IFormatProvider |  An object that supplies culture-specific formatting information about s.
                If formatProvider is null, the thread current culture is used. |
| outValue | Byte@ |  When this method returns, contains the 8-bit unsigned integer value equivalent
                to the number contained in s if the conversion succeeded, or zero if the
                conversion failed. The conversion fails if the s parameter is null or System.String.Empty,
                is not of the correct format, or represents a number less than System.Byte.MinValue
                or greater than System.Byte.MaxValue. This parameter is passed uninitialized. |
 Returns true if the parsing was successful, otherwise false.

### TryParsChar(String,Char@)
<a name="1689881885" />

 Converts the value of the specified string to its equivalent Unicode character.
                A return code indicates whether the conversion succeeded or failed.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  A string that contains a single character. |
| outValue | Char@ |  When this method returns, contains a Unicode character equivalent to the
                sole character in s, if the conversion succeeded, or an undefined value if
                the conversion failed. The conversion fails if the s parameter is null or
                the length of s is not 1. This parameter is passed uninitialized. |
 Returns true if the parsing was successful, otherwise false.

### TryParsDateTime(String,DateTime@)
<a name="-523331705" />

 Converts the specified string representation of a date and time to its [System.DateTime](System.DateTime) equivalent and
                returns a value that
                indicates whether the conversion succeeded.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  A [System.String](System.String) containing a date and time to convert. |
| result | DateTime@ |  When this method returns, contains the [System.DateTime](System.DateTime) value equivalent to the date and time contained in **value** , if the conversion succeeded, or [System.DateTime.MinValue](System.DateTime.MinValue) if the conversion failed. The conversion fails if the **value** parameter is *null* null , is an empty string (""),
                or does not contain a valid string representation of a date and time. This parameter is passed uninitialized. |
 *true* true if the s parameter was converted successfully; otherwise, *false* false.

### TryParsDateTime(String,IFormatProvider,Globalization.DateTimeStyles,DateTime@)
<a name="-784339637" />

 Converts the specified string representation of a date and time to its [System.DateTime](System.DateTime) equivalent using the
                specified culture-specific format information and formatting style, and returns a value that indicates whether the
                conversion succeeded.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  A [System.String](System.String) containing a date and time to convert. |
| formatProvider | IFormatProvider |  An object that supplies culture-specific formatting information about **value**. |
| dateTimeStyle | Globalization.DateTimeStyles |  A bitwise combination of enumeration values that defines how to interpret the parsed date in relation to the
                current time zone or the current date.
                A typical value to specify is [System.Globalization.DateTimeStyles.None](System.Globalization.DateTimeStyles.None). |
| result | DateTime@ |  When this method returns, contains the [System.DateTime](System.DateTime) value equivalent to the date and time contained in **value** , if the conversion succeeded, or [System.DateTime.MinValue](System.DateTime.MinValue) if the conversion failed. The conversion fails if the **value** parameter is *null* null , is an empty string (""),
                or does not contain a valid string representation of a date and time. This parameter is passed uninitialized. |
 *true* true if the s parameter was converted successfully; otherwise, *false* false.

### TryParsDateTimeExact(String,String,IFormatProvider,Globalization.DateTimeStyles,DateTime@)
<a name="665132035" />

 Converts the specified string representation of a date and time to its DateTime equivalent using the specified
                format,
                culture-specific format information, and style.
                The format of the string representatiomust match the specified format exactly.
                The method returns a value that indicates whether the conversion succeeded.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  A [System.String](System.String) containing a date and time to convert. |
| format | String |  The required format of s. See the Remarks section for more information. |
| formatProvider | IFormatProvider |  An object that supplies culture-specific formatting information about **value**. |
| dateTimeStyle | Globalization.DateTimeStyles |  A bitwise combination of one or more enumeration values that indicate the permitted format
                of **value**. |
| outValue | DateTime@ |  When this method returns, contains the s [System.DateTime](System.DateTime) value equivalent to the date and time contained in **value** ,
                if the conversion succeeded, or [System.DateTime.MinValue](System.DateTime.MinValue) if the conversion failed.
                The conversion fails if either the s or format parameter is null, is an empty string, or does not contain a date
                and time that correspond to the pattern specified in format.
                This parameter is passed uninitialized. |
 Returns true if the parsing was successful, otherwise false.

### TryParsDateTimeExact(String,String[],IFormatProvider,Globalization.DateTimeStyles,DateTime@)
<a name="41696990" />

 Converts the specified string representation of a date and time to its [System.DateTime](System.DateTime) equivalent using the
                specified array of formats,
                culture-specific format information, and style. The format of the string representation must match at least one of
                the specified formats exactly.
                The method returns a value that indicates whether the conversion succeeded.

> **Remarks** The DateTime.TryParseExact(String, String[], IFormatProvider, DateTimeStyles, DateTime) method parses the string representation of a date that matches any one of the patterns assigned to the formats parameter. It is like the DateTime.ParseExact(String, String[], IFormatProvider, DateTimeStyles) method, except the TryParseExact method does not throw an exception if the conversion fails. 

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  A [System.String](System.String) containing a date and time to convert. |
| formats | String[] |  An array of allowable formats of s. See the Remarks section for more information. |
| formatProvider | IFormatProvider |  An object that supplies culture-specific formatting information about **value**. |
| dateTimeStyle | Globalization.DateTimeStyles |  A bitwise combination of one or more enumeration values that indicate the permitted format
                of **value**. |
| outValue | DateTime@ |  When this method returns, contains the s [System.DateTime](System.DateTime) value equivalent to the date and time contained in **value** ,
                if the conversion succeeded, or [System.DateTime.MinValue](System.DateTime.MinValue) if the conversion failed.
                The conversion fails if either the s or format parameter is null, is an empty string, or does not contain a date
                and time that correspond to the pattern specified in format.
                This parameter is passed uninitialized. |
 Returns true if the parsing was successful, otherwise false.

### TryParsDecimal(String,Decimal@)
<a name="1939010654" />

 Converts the string representation of a number to its System.Decimal equivalent.
                A return value indicates whether the conversion succeeded or failed.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string representation of the number to convert. |
| outValue | Decimal@ |  The parsed value.
                When this method returns, contains the System.Decimal number that is equivalent
                to the numeric value contained in s, if the conversion succeeded, or is zero
                if the conversion failed. The conversion fails if the s parameter is null
                or System.String.Empty, is not a number in a valid format, or represents
                a number less than System.Decimal.MinValue or greater than System.Decimal.MaxValue.
                This parameter is passed uninitialized. |
 Returns true if the parsing was successful, otherwise false.

### TryParsDecimal(String,Globalization.NumberStyles,IFormatProvider,Decimal@)
<a name="-2118679434" />

 Converts the string representation of a number to its System.Decimal equivalent
                using the specified numberStyle and culture-specific format. A return value indicates
                whether the conversion succeeded or failed.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The string representation of the number to convert. |
| numberStyle | Globalization.NumberStyles |  A bitwise combination of enumeration values that indicates the permitted
                format of value. A typical value to specify is System.Globalization.NumberStyles.Number. |
| formatProvider | IFormatProvider |  An object that supplies culture-specific parsing information about value. |
| outValue | Decimal@ |  When this method returns, contains the System.Decimal number that is equivalent
                to the numeric value contained in s, if the conversion succeeded, or is zero
                if the conversion failed. The conversion fails if the s parameter is null
                or System.String.Empty, is not in a format compliant with numberStyle, or represents
                a number less than System.Decimal.MinValue or greater than System.Decimal.MaxValue.
                This parameter is passed uninitialized. |
 Returns true if the parsing was successful, otherwise false.

### TryParsDouble(String,Double@)
<a name="1488798254" />

 Converts the string representation of a number to its double-precision floating-point
                number equivalent. A return value indicates whether the conversion succeeded
                or failed.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  A string containing a number to convert. |
| outValue | Double@ |  When this method returns, contains the double-precision floating-point number
                equivalent of the s parameter, if the conversion succeeded, or zero if the
                conversion failed. The conversion fails if the s parameter is null or System.String.Empty,
                is not a number in a valid format, or represents a number less than System.Double.MinValue
                or greater than System.Double.MaxValue. This parameter is passed uninitialized. |
 Returns true if the parsing was successful, otherwise false.

### TryParsDouble(String,Globalization.NumberStyles,IFormatProvider,Double@)
<a name="-1230569089" />

 Converts the string representation of a number in a specified numberStyle and culture-specific
                format to its double-precision floating-point number equivalent. A return
                value indicates whether the conversion succeeded or failed.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  A string containing a number to convert. |
| numberStyle | Globalization.NumberStyles |  A bitwise combination of System.Globalization.NumberStyles values that indicates
                the permitted format of s. A typical value to specify is System.Globalization.NumberStyles.Float
                combined with System.Globalization.NumberStyles.AllowThousands. |
| formatProvider | IFormatProvider |  An System.IFormatProvider that supplies culture-specific formatting information
                about s. |
| outValue | Double@ |  When this method returns, contains a double-precision floating-point number
                equivalent of the numeric value or symbol contained in s, if the conversion
                succeeded, or zero if the conversion failed. The conversion fails if the
                s parameter is null or System.String.Empty, is not in a format compliant
                with numberStyle, represents a number less than System.SByte.MinValue or greater
                than System.SByte.MaxValue, or if numberStyle is not a valid combination of System.Globalization.NumberStyles
                enumerated constants. This parameter is passed uninitialized. |


### TryParsInt16(String,Globalization.NumberStyles,IFormatProvider,Int16@)
<a name="-1933485653" />

 Converts the string representation of a number in a specified numberStyle and culture-specific
                format to its 16-bit signed integer equivalent. A return value indicates
                whether the conversion succeeded or failed.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  A string containing a number to convert. The string is interpreted using |
| numberStyle | Globalization.NumberStyles |  A bitwise combination of enumeration values that indicates the numberStyle elements
                that can be present in value. A typical value to specify is [System.Globalization.NumberStyles.Integer](System.Globalization.NumberStyles.Integer). |
| formatProvider | IFormatProvider |  An object that supplies culture-specific formatting information about value. |
| outValue | Int16@ |  When this method returns, contains the 16-bit signed integer value equivalent
                to the number contained in s, if the conversion succeeded, or zero if the
                conversion failed. The conversion fails if the s parameter is null or System.String.Empty,
                is not in a format compliant with numberStyle, or represents a number less than
                System.Int16.MinValue or greater than System.Int16.MaxValue. This parameter
                is passed uninitialized. |
 Returns true if the parsing was successful, otherwise false.

### TryParsInt16(String,Int16@)
<a name="-193299966" />

 Converts the string representation of a number to its 16-bit signed integer
                equivalent. A return value indicates whether the conversion succeeded or
                failed.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  A string containing a number to convert. |
| outValue | Int16@ |  When this method returns, contains the 16-bit signed integer value equivalent
                to the number contained in s, if the conversion succeeded, or zero if the
                conversion failed. The conversion fails if the s parameter is null or System.String.Empty,
                is not of the correct format, or represents a number less than System.Int16.MinValue
                or greater than System.Int16.MaxValue. This parameter is passed uninitialized. |
 Returns true if the parsing was successful, otherwise false.

### TryParsInt32(String,Globalization.NumberStyles,IFormatProvider,Int32@)
<a name="931522086" />

 Converts the string representation of a number in a specified numberStyles and culture-specific
                format to its 32-bit signed integer equivalent. A return value indicates
                whether the conversion succeeded or failed.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  A string containing a number to convert. The string is interpreted using |
| numberStyles | Globalization.NumberStyles |  A bitwise combination of enumeration values that indicates the numberStyles elements
                that can be present in value. A typical value to specify is [System.Globalization.NumberStyles.Integer](System.Globalization.NumberStyles.Integer). |
| formatProvider | IFormatProvider |  An object that supplies culture-specific formatting information about value. |
| outValue | Int32@ |  When this method returns, contains the 32-bit signed integer value equivalent
                to the number contained in s, if the conversion succeeded, or zero if the
                conversion failed. The conversion fails if the s parameter is null or System.String.Empty,
                is not in a format compliant with numberStyles, or represents a number less than
                System.Int32.MinValue or greater than System.Int32.MaxValue. This parameter
                is passed uninitialized. |
 Returns true if the parsing was successful, otherwise false.

### TryParsInt32(String,Int32@)
<a name="1135587761" />

 Converts the string representation of a number to its 32-bit signed integer
                equivalent. A return value indicates whether the conversion succeeded or
                failed.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  A string containing a number to convert. |
| outValue | Int32@ |  When this method returns, contains the 32-bit signed integer value equivalent
                to the number contained in s, if the conversion succeeded, or zero if the
                conversion failed. The conversion fails if the s parameter is null or System.String.Empty,
                is not of the correct format, or represents a number less than System.Int32.MinValue
                or greater than System.Int32.MaxValue. This parameter is passed uninitialized. |
 Returns true if the parsing was successful, otherwise false.

### TryParsInt64(String,Globalization.NumberStyles,IFormatProvider,Int64@)
<a name="-1948911016" />

 Converts the string representation of a number in a specified numberStyle and culture-specific
                format to its 64-bit signed integer equivalent. A return value indicates
                whether the conversion succeeded or failed.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  A string containing a number to convert. The string is interpreted using |
| numberStyle | Globalization.NumberStyles |  A bitwise combination of enumeration values that indicates the numberStyle elements
                that can be present in value. A typical value to specify is [System.Globalization.NumberStyles.Integer](System.Globalization.NumberStyles.Integer). |
| formatProvider | IFormatProvider |  An object that supplies culture-specific formatting information about value. |
| outValue | Int64@ |  When this method returns, contains the 64-bit signed integer value equivalent
                to the number contained in s, if the conversion succeeded, or zero if the
                conversion failed. The conversion fails if the s parameter is null or System.String.Empty,
                is not in a format compliant with numberStyle, or represents a number less than
                System.Int64.MinValue or greater than System.Int64.MaxValue. This parameter
                is passed uninitialized. |
 Returns true if the parsing was successful, otherwise false.

### TryParsInt64(String,Int64@)
<a name="-1994634693" />

 Converts the string representation of a number to its 64-bit signed integer
                equivalent. A return value indicates whether the conversion succeeded or
                failed.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  A string containing a number to convert. |
| outValue | Int64@ |  When this method returns, contains the 64-bit signed integer value equivalent
                to the number contained in s, if the conversion succeeded, or zero if the
                conversion failed. The conversion fails if the s parameter is null or System.String.Empty,
                is not of the correct format, or represents a number less than System.Int64.MinValue
                or greater than System.Int64.MaxValue. This parameter is passed uninitialized. |
 Returns true if the parsing was successful, otherwise false.

### TryToEnum{Tm1}(String,Tm1@,Boolean)
<a name="-1484230718" />

 Tries to convert a string value to an enum.

|Name|Type|Description|
|:---|:---|:----------|
| value | String |  The String value to convert. |
| ignoreCase | Tm1@ |  Determines whether or not to ignore the casing of the string. |
| outValue | Boolean |  The output value. |
 Returns the converted enum value.