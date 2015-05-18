# BooleanEx
 Class containing some extension methods for [System.Boolean](System.Boolean).

*  [IfFalse(Boolean,Action,Action)](#-1503693248)
*  [IfFalse{Tm1}(Boolean,Tm1,Action{Tm1},Action{Tm1})](#-1720643260)
*  [IfFalse{Tm1, Tm2}(Boolean,Tm1,Tm2,Action{Tm1,Tm2},Action{Tm1,Tm2})](#-857516998)
*  [IfFalse{Tm1, Tm2, Tm3}(Boolean,Tm1,Tm2,Tm3,Action{Tm1,Tm2,Tm3},Action{Tm1,Tm2,Tm3})](#127940784)
*  [IfFalse{Tm1, Tm2, Tm3, Tm4}(Boolean,Tm1,Tm2,Tm3,Tm4,Action{Tm1,Tm2,Tm3,Tm4},Action{Tm1,Tm2,Tm3,Tm4})](#274569235)
*  [IfTrue(Boolean,Action,Action)](#1212466170)
*  [IfTrue{Tm1}(Boolean,Tm1,Action{Tm1},Action{Tm1})](#-60333275)
*  [IfTrue{Tm1, Tm2}(Boolean,Tm1,Tm2,Action{Tm1,Tm2},Action{Tm1,Tm2})](#-1148742092)
*  [IfTrue{Tm1, Tm2, Tm3}(Boolean,Tm1,Tm2,Tm3,Action{Tm1,Tm2,Tm3},Action{Tm1,Tm2,Tm3})](#722335244)
*  [IfTrue{Tm1, Tm2, Tm3, Tm4}(Boolean,Tm1,Tm2,Tm3,Tm4,Action{Tm1,Tm2,Tm3,Tm4},Action{Tm1,Tm2,Tm3,Tm4})](#299331021)
*  [SelectValue{Tm1}(Boolean,Tm1,Tm1)](#1063774645)

# Methods

### IfFalse(Boolean,Action,Action)
<a name="-1503693248" />

 Executes the specified action if the given Boolean is false,
                otherwise it executes the specified alternative action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| value | Boolean |  The Boolean to check. |
| action | Action |  The action to execute if the given value is false. |
| alternativeAction | Action |  The action to execute if the given value is true.&gt; |
 Returns the given boolean value.

### IfFalse{Tm1}(Boolean,Tm1,Action{Tm1},Action{Tm1})
<a name="-1720643260" />

 Executes the specified action if the given Boolean is false,
                otherwise it executes the specified alternative action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| value | Boolean |  The Boolean to check. |
| parameter | Tm1 |  The parameter to pass to the action with gets executed. |
| action | Action{Tm1} |  The action to execute if the given value is false. |
| alternativeAction | Action{Tm1} |  The action to execute if the given value is true.&gt; |
 Returns the given boolean value.

### IfFalse{Tm1, Tm2}(Boolean,Tm1,Tm2,Action{Tm1,Tm2},Action{Tm1,Tm2})
<a name="-857516998" />

 Executes the specified action if the given Boolean is false,
                otherwise it executes the specified alternative action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| value | Boolean |  The Boolean to check. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| action | Action{Tm1,Tm2} |  The action to execute if the given value is false. |
| alternativeAction | Action{Tm1,Tm2} |  The action to execute if the given value is true.&gt; |
 Returns the given boolean value.

### IfFalse{Tm1, Tm2, Tm3}(Boolean,Tm1,Tm2,Tm3,Action{Tm1,Tm2,Tm3},Action{Tm1,Tm2,Tm3})
<a name="127940784" />

 Executes the specified action if the given Boolean is false,
                otherwise it executes the specified alternative action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| value | Boolean |  The Boolean to check. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm3 |  The third parameter to pass to the action with gets executed. |
| action | Action{Tm1,Tm2,Tm3} |  The action to execute if the given value is false. |
| alternativeAction | Action{Tm1,Tm2,Tm3} |  The action to execute if the given value is true.&gt; |
 Returns the given boolean value.

### IfFalse{Tm1, Tm2, Tm3, Tm4}(Boolean,Tm1,Tm2,Tm3,Tm4,Action{Tm1,Tm2,Tm3,Tm4},Action{Tm1,Tm2,Tm3,Tm4})
<a name="274569235" />

 Executes the specified action if the given Boolean is false,
                otherwise it executes the specified alternative action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| value | Boolean |  The Boolean to check. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm3 |  The third parameter to pass to the action with gets executed. |
| parameter4 | Tm4 |  The fourth parameter to pass to the action with gets executed. |
| action | Action{Tm1,Tm2,Tm3,Tm4} |  The action to execute if the given value is false. |
| alternativeAction | Action{Tm1,Tm2,Tm3,Tm4} |  The action to execute if the given value is true.&gt; |
 Returns the given boolean value.

### IfTrue(Boolean,Action,Action)
<a name="1212466170" />

 Executes the specified action if the given Boolean is true,
                otherwise it executes the specified alternative action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| value | Boolean |  The Boolean to check. |
| action | Action |  The action to execute if the given value is true. |
| alternativeAction | Action |  The action to execute if the given value is false. |
 Returns the given boolean value.

### IfTrue{Tm1}(Boolean,Tm1,Action{Tm1},Action{Tm1})
<a name="-60333275" />

 Executes the specified action if the given Boolean is true,
                otherwise it executes the specified alternative action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| value | Boolean |  The Boolean to check. |
| parameter | Tm1 |  The parameter to pass to the action with gets executed. |
| action | Action{Tm1} |  The action to execute if the given value is true. |
| alternativeAction | Action{Tm1} |  The action to execute if the given value is false. |
 Returns the given boolean value.

### IfTrue{Tm1, Tm2}(Boolean,Tm1,Tm2,Action{Tm1,Tm2},Action{Tm1,Tm2})
<a name="-1148742092" />

 Executes the specified action if the given Boolean is true,
                otherwise it executes the specified alternative action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| value | Boolean |  The Boolean to check. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| action | Action{Tm1,Tm2} |  The action to execute if the given value is true. |
| alternativeAction | Action{Tm1,Tm2} |  The action to execute if the given value is false. |
 Returns the given boolean value.

### IfTrue{Tm1, Tm2, Tm3}(Boolean,Tm1,Tm2,Tm3,Action{Tm1,Tm2,Tm3},Action{Tm1,Tm2,Tm3})
<a name="722335244" />

 Executes the specified action if the given Boolean is true,
                otherwise it executes the specified alternative action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| value | Boolean |  The Boolean to check. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm3 |  The third parameter to pass to the action with gets executed. |
| action | Action{Tm1,Tm2,Tm3} |  The action to execute if the given value is true. |
| alternativeAction | Action{Tm1,Tm2,Tm3} |  The action to execute if the given value is false. |
 Returns the given boolean value.

### IfTrue{Tm1, Tm2, Tm3, Tm4}(Boolean,Tm1,Tm2,Tm3,Tm4,Action{Tm1,Tm2,Tm3,Tm4},Action{Tm1,Tm2,Tm3,Tm4})
<a name="299331021" />

 Executes the specified action if the given Boolean is true,
                otherwise it executes the specified alternative action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| value | Boolean |  The Boolean to check. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm3 |  The third parameter to pass to the action with gets executed. |
| parameter4 | Tm4 |  The fourth parameter to pass to the action with gets executed. |
| action | Action{Tm1,Tm2,Tm3,Tm4} |  The action to execute if the given value is true. |
| alternativeAction | Action{Tm1,Tm2,Tm3,Tm4} |  The action to execute if the given value is false. |
 Returns the given boolean value.

### SelectValue{Tm1}(Boolean,Tm1,Tm1)
<a name="1063774645" />

 Returns the true or false value based on the given Boolean value.

|Name|Type|Description|
|:---|:---|:----------|
| value | Boolean |  The Boolean to check |
| trueValue | Tm1 |  The true value to be returned if the given value is true. |
| falseValue | Tm1 |  The false value to be returned if the given value is false. |
 The true value if the given Boolean is true, otherwise the false value.