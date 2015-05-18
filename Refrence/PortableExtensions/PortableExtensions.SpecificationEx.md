# SpecificationEx
 Class containing some extension methods for [PortableExtensions.ISpecification{T1}](PortableExtensions.ISpecificationT1).

*  [And{Tm1}(PortableExtensions.ISpecification{Tm1},Func{Tm1,Boolean},String)](#-166837912)
*  [Or{Tm1}(PortableExtensions.ISpecification{Tm1},Func{Tm1,Boolean},String)](#-970300050)
*  [XOr{Tm1}(PortableExtensions.ISpecification{Tm1},Func{Tm1,Boolean},String)](#-778483783)

# Methods

### And{Tm1}(PortableExtensions.ISpecification{Tm1},Func{Tm1,Boolean},String)
<a name="-166837912" />

 Combines the current specification with the given expression using an AND link.

|Name|Type|Description|
|:---|:---|:----------|
| specification | PortableExtensions.ISpecification{Tm1} |  The current specification. |
| expression | Func{Tm1,Boolean} |  The expression to add. |
| message | String |  The validation error message. |
 Returns the combined specifications.

### Or{Tm1}(PortableExtensions.ISpecification{Tm1},Func{Tm1,Boolean},String)
<a name="-970300050" />

 Combines the current specification with the given expression using a OR link.

|Name|Type|Description|
|:---|:---|:----------|
| specification | PortableExtensions.ISpecification{Tm1} |  The current specification. |
| expression | Func{Tm1,Boolean} |  The expression to add. |
| message | String |  The validation error message. |
 Returns the combined specifications.

### XOr{Tm1}(PortableExtensions.ISpecification{Tm1},Func{Tm1,Boolean},String)
<a name="-778483783" />

 Combines the current specification with the given expression using a XOr link.

|Name|Type|Description|
|:---|:---|:----------|
| specification | PortableExtensions.ISpecification{Tm1} |  The current specification. |
| expression | Func{Tm1,Boolean} |  The expression to add. |
| message | String |  The validation error message. |
 Returns the combined specifications.