# ExpressionSpecification{T1}
 Class representing an expression specification.

*  [_expression](#514079458)
*  [_message](#-333510312)
*  [#ctor(Func{T1,Boolean},String)](#1647151981)
*  [IsSatisfiedBy(T1)](#-276761314)
*  [IsSatisfiedByWithMessages(T1)](#1670917162)

# Fields

### _expression
<a name="514079458" />

 The predicate used to validate the given objects.



### _message
<a name="-333510312" />

 The error message.

# Methods

### #ctor(Func{T1,Boolean},String)
<a name="1647151981" />

 Initialize a new instance of the [PortableExtensions.ExpressionSpecification{T1}](PortableExtensions.ExpressionSpecificationT1) class.

|Name|Type|Description|
|:---|:---|:----------|
| expression | Func{T1,Boolean} |  The validation expression. |
| message | String |  The validation error message. |


### IsSatisfiedBy(T1)
<a name="-276761314" />

 Checks if the given objects satisfies the specification.

|Name|Type|Description|
|:---|:---|:----------|
| obj | T1 |  The object to validate. |
 Returns true if the object satisfies the specification; otherwise, false.

### IsSatisfiedByWithMessages(T1)
<a name="1670917162" />

 Checks if the given objects satisfies the specification.

|Name|Type|Description|
|:---|:---|:----------|
| obj | T1 |  The object to validate. |
 Returns a collection of error messages.