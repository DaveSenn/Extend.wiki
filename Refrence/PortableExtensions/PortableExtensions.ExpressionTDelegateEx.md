# ExpressionTDelegateEx
 Class containing some extension methods for [System.Linq.Expressions.Expression{T1}](System.Linq.Expressions.ExpressionT1).

*  [GetMemberInfoFromExpression{Tm1, Tm2}(Linq.Expressions.Expression{Func{Tm1,Tm2}})](#1575650409)

# Methods

### GetMemberInfoFromExpression{Tm1, Tm2}(Linq.Expressions.Expression{Func{Tm1,Tm2}})
<a name="1575650409" />

 Gets the member info of from the given member expression.

> **Remarks** Contains logic to work with unary expressions: E.g. to work with expressions containing a Convert node. 

|Name|Type|Description|
|:---|:---|:----------|
| expression | Linq.Expressions.Expression{Func{Tm1,Tm2}} |  The member expression. |
 Returns the member info from the given expression, or null if the expression is not valid.