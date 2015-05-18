# ExpressionEx
 Class containing some extension methods for [System.Linq.Expressions.Expression](System.Linq.Expressions.Expression).

*  [TryGetMemberExpression(Linq.Expressions.Expression,Linq.Expressions.MemberExpression@)](#1986313854)

# Methods

### TryGetMemberExpression(Linq.Expressions.Expression,Linq.Expressions.MemberExpression@)
<a name="1986313854" />

 Tries to get a [System.Linq.Expressions.MemberExpression](System.Linq.Expressions.MemberExpression) from the given expression.

|Name|Type|Description|
|:---|:---|:----------|
| expression | Linq.Expressions.Expression |  The expression. |
| memberExpression | Linq.Expressions.MemberExpression@ |  The extracted [System.Linq.Expressions.MemberExpression](System.Linq.Expressions.MemberExpression). |
 Returns true if a [System.Linq.Expressions.MemberExpression](System.Linq.Expressions.MemberExpression) could be extracted; otherwise, false.