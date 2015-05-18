# EnumEx
 Class containing some extension methods for [System.Enum](System.Enum).

*  [GetStringValues{Tm1}()](#542225585)
*  [GetValueAndStringValue{Tm1}()](#-578069500)
*  [GetValues(Type)](#-1699127310)
*  [GetValues{Tm1}()](#-993793256)

# Methods

### GetStringValues{Tm1}()
<a name="542225585" />

 Gets the values of the specified enumeration as strings.

 All values of the specified enumeration as strings.

### GetValueAndStringValue{Tm1}()
<a name="-578069500" />

 Gets a dictionary containing the string value for each value of the enumeration of the given type.

 Returns a key value pair for each value of the specified enumeration type.

### GetValues(Type)
<a name="-1699127310" />

 Gets the values of the specified enumeration.

> **Remarks** How to cast returned values: values.Cast{Object}(); values.Select( x =&gt; Convert.ChangeType( x, type ) ); 

|Name|Type|Description|
|:---|:---|:----------|
| type | Type |  The type of the enumeration. |
 All values of the specified enumeration.

### GetValues{Tm1}()
<a name="-993793256" />

 Gets the values of the specified enumeration.

 All values of the specified enumeration.