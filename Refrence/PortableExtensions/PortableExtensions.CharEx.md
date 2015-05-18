# CharEx
 Class containing some extension methods for [System.Char](System.Char).

*  [IsDigit(Char)](#-1366120432)
*  [IsLetter(Char)](#-222451629)
*  [IsLetterOrDigit(Char)](#-927494883)
*  [IsLower(Char)](#-1345363298)
*  [IsNumber(Char)](#1896739903)
*  [IsUpper(Char)](#-1764769869)
*  [IsWhiteSpace(Char)](#8329622)
*  [Repeat(Char,Int32)](#1975554553)
*  [ToLower(Char)](#436025758)
*  [ToUpper(Char)](#16608561)

# Methods

### IsDigit(Char)
<a name="-1366120432" />

 Indicates whether the specified Unicode character is categorized as a decimal digit.

|Name|Type|Description|
|:---|:---|:----------|
| c | Char |  The Unicode character to evaluate. |
 True if the given char is a decimal digit, otherwise false.

### IsLetter(Char)
<a name="-222451629" />

 Indicates whether the specified Unicode character is categorized as a Unicode letter.

|Name|Type|Description|
|:---|:---|:----------|
| c | Char |  The Unicode character to evaluate. |
 True if the given char is a letter, otherwise false.

### IsLetterOrDigit(Char)
<a name="-927494883" />

 Indicates whether the specified Unicode character is categorized as a letter or a decimal digit.

|Name|Type|Description|
|:---|:---|:----------|
| c | Char |  The Unicode character to evaluate. |
 True if the given char is a letter or a decimal digit, otherwise false.

### IsLower(Char)
<a name="-1345363298" />

 Indicates whether the specified Unicode character is categorized as a lowercase letter.

|Name|Type|Description|
|:---|:---|:----------|
| c | Char |  The Unicode character to evaluate. |
 True if the given char is a lowercase letter, otherwise false.

### IsNumber(Char)
<a name="1896739903" />

 Indicates whether the specified Unicode character is categorized as a number.

|Name|Type|Description|
|:---|:---|:----------|
| c | Char |  The Unicode character to evaluate. |
 True if the given char is a number, otherwise false.

### IsUpper(Char)
<a name="-1764769869" />

 Indicates whether the specified Unicode character is categorized as an uppercase letter.

|Name|Type|Description|
|:---|:---|:----------|
| c | Char |  The Unicode character to evaluate. |
 True if the given char is an uppercase letter, otherwise false.

### IsWhiteSpace(Char)
<a name="8329622" />

 Indicates whether the specified Unicode character is categorized as white space.

|Name|Type|Description|
|:---|:---|:----------|
| c | Char |  The Unicode character to evaluate. |
 True if the given char is a white space, otherwise false.

### Repeat(Char,Int32)
<a name="1975554553" />

 Reapeats the given Char the specified number of times.

|Name|Type|Description|
|:---|:---|:----------|
| c | Char |  The Char to repeat. |
| repeatCount | Int32 |  Number of repeats. |
 The repeated Char as String.

### ToLower(Char)
<a name="436025758" />

 Converts the value of a Unicode character to its lowercase equivalent.

|Name|Type|Description|
|:---|:---|:----------|
| c | Char |  The Unicode character to convert. |
 The lowercase equivalent of **c** , or the unchanged value of **c** , if **c** is already lowercase or not alphabetic.

### ToUpper(Char)
<a name="16608561" />

 Converts the value of a Unicode character to its uppercase equivalent.

|Name|Type|Description|
|:---|:---|:----------|
| c | Char |  The Unicode character to convert. |
 The uppercase equivalent of **c** , or the unchanged value of **c** if **c** is already uppercase, has no uppercase equivalent, or is not alphabetic.