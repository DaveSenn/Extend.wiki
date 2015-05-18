# ObjectEx
 Class containing some extension methods for [System.Object](System.Object).

*  [As{Tm1}(Object)](#1048379479)
*  [Chain{Tm1}(Tm1,Action{Tm1})](#-229040174)
*  [Coalesce{Tm1}(Tm1,Tm1)](#-758746970)
*  [Coalesce{Tm1}(Tm1,Tm1[])](#-297064235)
*  [CoalesceOrDefault{Tm1}(Tm1,Tm1,Tm1[])](#-2043746884)
*  [CoalesceOrDefault{Tm1}(Tm1,Func{Tm1},Tm1[])](#1461184862)
*  [ExecuteSafe{Tm1}(Tm1,Action{Tm1})](#-1058791228)
*  [ExecuteSafe{Tm1, Tm2}(Tm1,Func{Tm1,Tm2})](#980654081)
*  [GetName(Linq.Expressions.Expression)](#-1855930464)
*  [GetName{Tm1, Tm2}(Tm1,Linq.Expressions.Expression{Func{Tm1,Tm2}})](#-739369451)
*  [GetName{Tm1, Tm2}(Tm1,Linq.Expressions.Expression{Func{Tm2}})](#1241727265)
*  [GetNameChain(Linq.Expressions.Expression)](#901307642)
*  [GetNameChain{Tm1, Tm2}(Tm1,Linq.Expressions.Expression{Func{Tm1,Tm2}})](#914507124)
*  [GetNameChain{Tm1, Tm2}(Tm1,Linq.Expressions.Expression{Func{Tm2}})](#172437609)
*  [IfNull{Tm1}(Tm1,Tm1)](#-1659422685)
*  [IsDefault{Tm1}(Tm1)](#2064122445)
*  [IsIn{Tm1}(Tm1,Tm1[])](#-1963748162)
*  [IsIn{Tm1}(Tm1,Collections.Generic.IEnumerable{Tm1})](#-2113660240)
*  [IsNotIn{Tm1}(Tm1,Tm1[])](#-764531592)
*  [IsNotIn{Tm1}(Tm1,Collections.Generic.IEnumerable{Tm1})](#-1431307290)
*  [IsNotNull(Object)](#-948785804)
*  [IsNull(Object)](#1946059606)
*  [Maximum{Tm1}(Tm1,Tm1[])](#1862724564)
*  [Maximum{Tm1, Tm2}(Tm1,Func{Tm1,Tm2},Tm1[])](#-1049863655)
*  [Minimum{Tm1}(Tm1,Tm1[])](#-1991741214)
*  [Minimum{Tm1, Tm2}(Tm1,Func{Tm1,Tm2},Tm1[])](#1242852774)
*  [RefEquals(Object,Object)](#1459616039)
*  [Satisfies{Tm1}(Tm1,PortableExtensions.ISpecification{Tm1})](#-436562358)
*  [SatisfiesWithMessages{Tm1}(Tm1,PortableExtensions.ISpecification{Tm1})](#1770498085)
*  [Specification{Tm1}(Tm1,Func{Tm1,Boolean},String)](#990885313)
*  [Swap{Tm1}(Object,Tm1@,Tm1@)](#283450764)
*  [ThrowIfNull{Tm1}(Tm1,Linq.Expressions.Expression{Func{Tm1}},String)](#1062417692)
*  [ToBoolean(Object)](#-1198692275)
*  [ToBoolean(Object,IFormatProvider)](#-746363740)
*  [ToByte(Object)](#620357016)
*  [ToByte(Object,IFormatProvider)](#911112082)
*  [ToChar(Object)](#-1140659)
*  [ToCharByCode(Object)](#-806076907)
*  [ToCharByCode(Object,IFormatProvider)](#555387448)
*  [ToDateTime(Object)](#151806385)
*  [ToDateTime(Object,IFormatProvider)](#-2015862558)
*  [ToDecimal(Object)](#-1078522161)
*  [ToDecimal(Object,IFormatProvider)](#-359918883)
*  [ToDouble(Object)](#-1232984968)
*  [ToDouble(Object,IFormatProvider)](#-1912719014)
*  [ToInt16(Object)](#-1130611525)
*  [ToInt16(Object,IFormatProvider)](#1224807693)
*  [ToInt32(Object)](#-448169105)
*  [ToInt32(Object,IFormatProvider)](#-1220412765)
*  [ToInt64(Object)](#1506478869)
*  [ToInt64(Object,IFormatProvider)](#-1759440819)
*  [ToSingleItemArray{Tm1}(Tm1)](#157664429)

# Methods

### As{Tm1}(Object)
<a name="1048379479" />

 Cast the given object to the specified type.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to cast. |
 The object as the specified type.

### Chain{Tm1}(Tm1,Action{Tm1})
<a name="-229040174" />

 Executes the action specified, which the given object as parameter.

> **Remarks** &gt; Use this method to chain method calls on the same object. 

|Name|Type|Description|
|:---|:---|:----------|
| obj | Tm1 |  The object to act on. |
| action | Action{Tm1} |  The action. |
 Returns the given object.

### Coalesce{Tm1}(Tm1,Tm1)
<a name="-758746970" />

 Return the first not null value (including **value** ).

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The first value. |
| value0 | Tm1 |  The second value. |
 Returns the first not null value.

### Coalesce{Tm1}(Tm1,Tm1[])
<a name="-297064235" />

 Return the first not null value (including **value** ).

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The first value.. |
| values | Tm1[] |  A list of values. |
 Returns the first not null value.

### CoalesceOrDefault{Tm1}(Tm1,Tm1,Tm1[])
<a name="-2043746884" />

 Return the first not null value (including **value** ).
                If all values are null, returns a default value.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The first value. |
| defaultValue | Tm1 |  The default value. |
| values | Tm1[] |  A list of values. |
 Returns the first not null value.

### CoalesceOrDefault{Tm1}(Tm1,Func{Tm1},Tm1[])
<a name="1461184862" />

 Return the first not null value (including **value** ).
                If all values are null, returns a default value.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The first value. |
| defaultValueFactory | Func{Tm1} |  The default value factory. |
| values | Tm1[] |  A list of values. |
 Returns the first not null value.

### ExecuteSafe{Tm1}(Tm1,Action{Tm1})
<a name="-1058791228" />

 Executes the given action with the value as parameter and handles any exceptions during the execution.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The value. |
| action | Action{Tm1} |  The action. |
 Returns the given value as result or an exception if one is occurred.

### ExecuteSafe{Tm1, Tm2}(Tm1,Func{Tm1,Tm2})
<a name="980654081" />

 Executes the given function with the value as parameter and handles any exceptions during the execution.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The value. |
| func | Func{Tm1,Tm2} |  The function. |
 Returns the result of the function or an exception if one is occurred.

### GetName(Linq.Expressions.Expression)
<a name="-1855930464" />

 Gets the name of the member to which the given expression points.

|Name|Type|Description|
|:---|:---|:----------|
| expression | Linq.Expressions.Expression |  The expression pointing to the member. |
 Returns the name of the member to which the given expression points.

### GetName{Tm1, Tm2}(Tm1,Linq.Expressions.Expression{Func{Tm1,Tm2}})
<a name="-739369451" />

 Gets the name of the member to which the given expression points.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Tm1 |  The source object. |
| expression | Linq.Expressions.Expression{Func{Tm1,Tm2}} |  An expression pointing to the member to get the name of. |
 Returns the name of the member to which the given expression points.

### GetName{Tm1, Tm2}(Tm1,Linq.Expressions.Expression{Func{Tm2}})
<a name="1241727265" />

 Gets the name of the member to which the given expression points.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Tm1 |  The object to call the method on. |
| expression | Linq.Expressions.Expression{Func{Tm2}} |  An expression pointing to the member to get the name of. |
 Returns the name of the member to which the given expression points.

### GetNameChain(Linq.Expressions.Expression)
<a name="901307642" />

 Gets the name, including a full name chain, of the member to which the given expression points.

|Name|Type|Description|
|:---|:---|:----------|
| expression | Linq.Expressions.Expression |  The expression pointing to the member. |
 Returns the name, including a full name chain, of the member to which the given expression points.

### GetNameChain{Tm1, Tm2}(Tm1,Linq.Expressions.Expression{Func{Tm1,Tm2}})
<a name="914507124" />

 Gets the name, including a full name chain, of the member to which the given expression points.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Tm1 |  The object to call the method on. |
| expression | Linq.Expressions.Expression{Func{Tm1,Tm2}} |  An expression pointing to the member to get the name of. |
 Returns the name, including a full name chain, of the member to which the given expression points.

### GetNameChain{Tm1, Tm2}(Tm1,Linq.Expressions.Expression{Func{Tm2}})
<a name="172437609" />

 Gets the name, including a full name chain, of the member to which the given expression points.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Tm1 |  The object to call the method on. |
| expression | Linq.Expressions.Expression{Func{Tm2}} |  An expression pointing to the member to get the name of. |
 Returns the name, including a full name chain, of the member to which the given expression points.

### IfNull{Tm1}(Tm1,Tm1)
<a name="-1659422685" />

 Returns the given value if it is not null, otherwise returns the alternative value.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The value. |
| alternativeValue | Tm1 |  The alternative value. |
 Returns the value or the alternative value.

### IsDefault{Tm1}(Tm1)
<a name="2064122445" />

 Checks if the given value is the default value of it's type.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The value to check. |
 Returns true if the value is the default value of it's type.

### IsIn{Tm1}(Tm1,Tm1[])
<a name="-1963748162" />

 Checks if the value is present in the given array.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The value to search for. |
| values | Tm1[] |  A IEnumerable containing the values. |
 &gt;Returns true if the value is present in the array.

### IsIn{Tm1}(Tm1,Collections.Generic.IEnumerable{Tm1})
<a name="-2113660240" />

 Checks if the value is present in the given IEnumerable.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The value to search for. |
| values | Collections.Generic.IEnumerable{Tm1} |  A IEnumerable containing the values. |
 &gt;Returns true if the value is present in the IEnumerable.

### IsNotIn{Tm1}(Tm1,Tm1[])
<a name="-764531592" />

 Checks if the value is not present in the given array.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The value to search for. |
| values | Tm1[] |  A IEnumerable containing the values. |
 &gt;Returns true if the value is not present in the array.

### IsNotIn{Tm1}(Tm1,Collections.Generic.IEnumerable{Tm1})
<a name="-1431307290" />

 Checks if the value is not present in the given IEnumerable.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The value to search for. |
| values | Collections.Generic.IEnumerable{Tm1} |  A IEnumerable containing the values. |
 &gt;Returns true if the value is not present in the IEnumerable.

### IsNotNull(Object)
<a name="-948785804" />

 Gets whether the given [System.Object](System.Object) is NOT null or not.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The [System.Object](System.Object) to check. |
 A value of true if the [System.Object](System.Object) is NOT null, otherwise false.

### IsNull(Object)
<a name="1946059606" />

 Gets whether the given [System.Object](System.Object) is null or not.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The [System.Object](System.Object) to check. |
 A value of true if the [System.Object](System.Object) is null, otherwise false.

### Maximum{Tm1}(Tm1,Tm1[])
<a name="1862724564" />

 Returns the maximum value.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The first value. |
| values | Tm1[] |  The other values. |
 Returns the maximum value.

### Maximum{Tm1, Tm2}(Tm1,Func{Tm1,Tm2},Tm1[])
<a name="-1049863655" />

 Returns the maximum value.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The first value. |
| values | Func{Tm1,Tm2} |  The other values. |
| selector | Tm1[] |  A transform function to apply to each element. |
 Returns the maximum value.

### Minimum{Tm1}(Tm1,Tm1[])
<a name="-1991741214" />

 Returns the minimum value.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The first value. |
| values | Tm1[] |  The other values. |
 Returns the minimum value.

### Minimum{Tm1, Tm2}(Tm1,Func{Tm1,Tm2},Tm1[])
<a name="1242852774" />

 Returns the minimum value.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The first value. |
| values | Func{Tm1,Tm2} |  The other values. |
| selector | Tm1[] |  A transform function to apply to each element. |
 Returns the minimum value.

### RefEquals(Object,Object)
<a name="1459616039" />

 Determines whether the specified objects instances are the same instance.

|Name|Type|Description|
|:---|:---|:----------|
| obj0 | Object |  The first object to compare. |
| obj1 | Object |  The second object  to compare. |
 Returns true if if the objects are the same instance.

### Satisfies{Tm1}(Tm1,PortableExtensions.ISpecification{Tm1})
<a name="-436562358" />

 Checks if the objects satisfies the given specification.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Tm1 |  The object to check. |
| specification | PortableExtensions.ISpecification{Tm1} |  The specification to use. |
 Returns true if the object satisfies the specification; otherwise, false.

### SatisfiesWithMessages{Tm1}(Tm1,PortableExtensions.ISpecification{Tm1})
<a name="1770498085" />

 Checks if the objects satisfies the given specification.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Tm1 |  The object to check. |
| specification | PortableExtensions.ISpecification{Tm1} |  The specification to use. |


### Specification{Tm1}(Tm1,Func{Tm1,Boolean},String)
<a name="990885313" />

 Creates a specification with the given condition and message.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Tm1 |  The object used to create the expression. (Can be null) |
| expression | Func{Tm1,Boolean} |  An expression determining whether an object matches the specification or not. |
| message | String |  An error messaged, returned when an object doesn't match the specification. |
 Returns a specification with the given condition and message.

### Swap{Tm1}(Object,Tm1@,Tm1@)
<a name="283450764" />

 Swaps the given values.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  An object to cal the extension method on, can be null. |
| value0 | Tm1@ |  The first value. |
| value1 | Tm1@ |  The second value. |


### ThrowIfNull{Tm1}(Tm1,Linq.Expressions.Expression{Func{Tm1}},String)
<a name="1062417692" />

 Throws a [System.ArgumentNullException](System.ArgumentNullException) exception if **obj** is null.

> **Remarks** If **errorMessage** is null, this method will use the following default message: "{object name} can not be null." 

|Name|Type|Description|
|:---|:---|:----------|
| obj | Tm1 |  The object to check. |
| expression | Linq.Expressions.Expression{Func{Tm1}} |  An expression pointing to **obj**. |
| errorMessage | String |  The text used as exception message if **obj** is *null* null. |


### ToBoolean(Object)
<a name="-1198692275" />

 Converts the given object to a boolean.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
 The boolean.

### ToBoolean(Object,IFormatProvider)
<a name="-746363740" />

 Converts the given object to a boolean.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 The boolean.

### ToByte(Object)
<a name="620357016" />

 Converts the given object to a byte.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
 The byte.

### ToByte(Object,IFormatProvider)
<a name="911112082" />

 Converts the given object to a byte.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 The byte.

### ToChar(Object)
<a name="-1140659" />

 Converts the given object to a char.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
 The char.

### ToCharByCode(Object)
<a name="-806076907" />

 Converts the given object to a char using the convert class.

> **Remarks** Tries to convert the object based on ASCI codes. 

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
 The char.

### ToCharByCode(Object,IFormatProvider)
<a name="555387448" />

 Converts the given object to a char using the convert class.

> **Remarks** Tries to convert the object based on ASCI codes. 

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 The char.

### ToDateTime(Object)
<a name="151806385" />

 Converts the given object to a date time.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
 The date time.

### ToDateTime(Object,IFormatProvider)
<a name="-2015862558" />

 Converts the given object to a date time.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 The date time.

### ToDecimal(Object)
<a name="-1078522161" />

 Converts the given object to a decimal.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
 The decimal.

### ToDecimal(Object,IFormatProvider)
<a name="-359918883" />

 Converts the given object to a decimal.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 The decimal.

### ToDouble(Object)
<a name="-1232984968" />

 Converts the given object to a double.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
 The double.

### ToDouble(Object,IFormatProvider)
<a name="-1912719014" />

 Converts the given object to a double.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 The double.

### ToInt16(Object)
<a name="-1130611525" />

 Converts the given object to a Int16.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
 The Int16.

### ToInt16(Object,IFormatProvider)
<a name="1224807693" />

 Converts the given object to a Int16.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 The Int16.

### ToInt32(Object)
<a name="-448169105" />

 Converts the given object to a Int32.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
 The Int32.

### ToInt32(Object,IFormatProvider)
<a name="-1220412765" />

 Converts the given object to a Int32.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 The Int32.

### ToInt64(Object)
<a name="1506478869" />

 Converts the given object to a Int64.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
 The Int64.

### ToInt64(Object,IFormatProvider)
<a name="-1759440819" />

 Converts the given object to a Int64.

|Name|Type|Description|
|:---|:---|:----------|
| obj | Object |  The object to convert. |
| formatProvider | IFormatProvider |  The format provider. |
 The Int64.

### ToSingleItemArray{Tm1}(Tm1)
<a name="157664429" />

 Creates a array with the given value as only item.

|Name|Type|Description|
|:---|:---|:----------|
| value | Tm1 |  The value to add to teh new created array. |
 Return sthe new created array.