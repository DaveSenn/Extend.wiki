# AndSpecification{T1}
 AND specification.

*  [#ctor(PortableExtensions.ISpecification{T1},PortableExtensions.ISpecification{T1})](#-2010823345)
*  [IsSatisfiedBy(T1)](#-276761314)
*  [IsSatisfiedByWithMessages(T1)](#1670917162)

# Methods

### #ctor(PortableExtensions.ISpecification{T1},PortableExtensions.ISpecification{T1})
<a name="-2010823345" />

 Initialize a new instance of the [PortableExtensions.AndSpecification{T1}](PortableExtensions.AndSpecificationT1) class.

|Name|Type|Description|
|:---|:---|:----------|
| left | PortableExtensions.ISpecification{T1} |  The left specification. |
| right | PortableExtensions.ISpecification{T1} |  The right specification. |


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