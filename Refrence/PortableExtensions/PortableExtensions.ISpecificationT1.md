# ISpecification{T1}
 Interface representing a specification.

*  [And(PortableExtensions.ISpecification{T1})](#-1346129107)
*  [IsSatisfiedBy(T1)](#-276761314)
*  [IsSatisfiedByWithMessages(T1)](#1670917162)
*  [Or(PortableExtensions.ISpecification{T1})](#-247963558)
*  [XOr(PortableExtensions.ISpecification{T1})](#-1855950013)

# Methods

### And(PortableExtensions.ISpecification{T1})
<a name="-1346129107" />

 Combines the current specification with the given specification using an AND link.

|Name|Type|Description|
|:---|:---|:----------|
| specification | PortableExtensions.ISpecification{T1} |  The specification to add. |
 Returns the combined specifications.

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

### Or(PortableExtensions.ISpecification{T1})
<a name="-247963558" />

 Combines the current specification with the given specification using a OR link.

|Name|Type|Description|
|:---|:---|:----------|
| specification | PortableExtensions.ISpecification{T1} |  The specification to add. |
 Returns the combined specifications.

### XOr(PortableExtensions.ISpecification{T1})
<a name="-1855950013" />

 Combines the current specification with the given specification using a XOR link.

|Name|Type|Description|
|:---|:---|:----------|
| specification | PortableExtensions.ISpecification{T1} |  The specification to add. |
 Returns the combined specifications.