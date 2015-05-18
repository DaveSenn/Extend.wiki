# ActionEx
 Class containing some extension methods for [System.Action](System.Action).

*  [ExecuteIfAnyFalse(Action,Action,Boolean[])](#-791561375)
*  [ExecuteIfAnyFalse(Action,Boolean[])](#829540013)
*  [ExecuteIfAnyFalse{Tm1}(Action{Tm1},Tm1,Action{Tm1},Boolean[])](#1694427509)
*  [ExecuteIfAnyFalse{Tm1}(Action{Tm1},Tm1,Boolean[])](#-321779292)
*  [ExecuteIfAnyFalse{Tm1, Tm2}(Action{Tm1,Tm2},Tm1,Tm2,Action{Tm1,Tm2},Boolean[])](#-461253676)
*  [ExecuteIfAnyFalse{Tm1, Tm2}(Action{Tm1,Tm2},Tm1,Tm2,Boolean[])](#458276597)
*  [ExecuteIfAnyFalse{Tm1, Tm2, Tm3}(Action{Tm1,Tm2,Tm3},Tm1,Tm2,Tm3,Action{Tm1,Tm2,Tm3},Boolean[])](#660061351)
*  [ExecuteIfAnyFalse{Tm1, Tm2, Tm3}(Action{Tm1,Tm2,Tm3},Tm1,Tm2,Tm3,Boolean[])](#-261398888)
*  [ExecuteIfAnyFalse{Tm1, Tm2, Tm3, Tm4}(Action{Tm1,Tm2,Tm3,Tm4},Tm1,Tm2,Tm3,Tm4,Action{Tm1,Tm2,Tm3,Tm4},Boolean[])](#-243354225)
*  [ExecuteIfAnyFalse{Tm1, Tm2, Tm3, Tm4}(Action{Tm1,Tm2,Tm3,Tm4},Tm1,Tm2,Tm3,Tm4,Boolean[])](#-20451616)
*  [ExecuteIfAnyTrue(Action,Action,Boolean[])](#-1780978133)
*  [ExecuteIfAnyTrue(Action,Boolean[])](#1760192402)
*  [ExecuteIfAnyTrue{Tm1}(Action{Tm1},Tm1,Action{Tm1},Boolean[])](#-1329816331)
*  [ExecuteIfAnyTrue{Tm1}(Action{Tm1},Tm1,Boolean[])](#1296800)
*  [ExecuteIfAnyTrue{Tm1, Tm2}(Action{Tm1,Tm2},Tm1,Tm2,Action{Tm1,Tm2},Boolean[])](#-1096166061)
*  [ExecuteIfAnyTrue{Tm1, Tm2}(Action{Tm1,Tm2},Tm1,Tm2,Boolean[])](#-2129832022)
*  [ExecuteIfAnyTrue{Tm1, Tm2, Tm3}(Action{Tm1,Tm2,Tm3},Tm1,Tm2,Tm3,Action{Tm1,Tm2,Tm3},Boolean[])](#-43748271)
*  [ExecuteIfAnyTrue{Tm1, Tm2, Tm3}(Action{Tm1,Tm2,Tm3},Tm1,Tm2,Tm3,Boolean[])](#-1929845436)
*  [ExecuteIfAnyTrue{Tm1, Tm2, Tm3, Tm4}(Action{Tm1,Tm2,Tm3,Tm4},Tm1,Tm2,Tm3,Tm4,Action{Tm1,Tm2,Tm3,Tm4},Boolean[])](#1492424759)
*  [ExecuteIfAnyTrue{Tm1, Tm2, Tm3, Tm4}(Action{Tm1,Tm2,Tm3,Tm4},Tm1,Tm2,Tm3,Tm4,Boolean[])](#1636238195)
*  [ExecuteIfFalse(Action,Action,Boolean[])](#1018767291)
*  [ExecuteIfFalse(Action,Boolean[])](#1157624271)
*  [ExecuteIfFalse{Tm1}(Action{Tm1},Tm1,Action{Tm1},Boolean[])](#148006868)
*  [ExecuteIfFalse{Tm1}(Action{Tm1},Tm1,Boolean[])](#1138004646)
*  [ExecuteIfFalse{Tm1, Tm2}(Action{Tm1,Tm2},Tm1,Tm2,Action{Tm1,Tm2},Boolean[])](#-494547620)
*  [ExecuteIfFalse{Tm1, Tm2}(Action{Tm1,Tm2},Tm1,Tm2,Boolean[])](#-1935649325)
*  [ExecuteIfFalse{Tm1, Tm2, Tm3}(Action{Tm1,Tm2,Tm3},Tm1,Tm2,Tm3,Action{Tm1,Tm2,Tm3},Boolean[])](#1108433399)
*  [ExecuteIfFalse{Tm1, Tm2, Tm3}(Action{Tm1,Tm2,Tm3},Tm1,Tm2,Tm3,Boolean[])](#-1155043161)
*  [ExecuteIfFalse{Tm1, Tm2, Tm3, Tm4}(Action{Tm1,Tm2,Tm3,Tm4},Tm1,Tm2,Tm3,Tm4,Action{Tm1,Tm2,Tm3,Tm4},Boolean[])](#537023934)
*  [ExecuteIfFalse{Tm1, Tm2, Tm3, Tm4}(Action{Tm1,Tm2,Tm3,Tm4},Tm1,Tm2,Tm3,Tm4,Boolean[])](#-326607794)
*  [ExecuteIfTrue(Action,Action,Boolean[])](#-264653554)
*  [ExecuteIfTrue(Action,Boolean[])](#1202437488)
*  [ExecuteIfTrue{Tm1}(Action{Tm1},Tm1,Action{Tm1},Boolean[])](#1533466465)
*  [ExecuteIfTrue{Tm1}(Action{Tm1},Tm1,Boolean[])](#-686703032)
*  [ExecuteIfTrue{Tm1, Tm2}(Action{Tm1,Tm2},Tm1,Tm2,Action{Tm1,Tm2},Boolean[])](#-740008675)
*  [ExecuteIfTrue{Tm1, Tm2}(Action{Tm1,Tm2},Tm1,Tm2,Boolean[])](#-986116542)
*  [ExecuteIfTrue{Tm1, Tm2, Tm3}(Action{Tm1,Tm2,Tm3},Tm1,Tm2,Tm3,Action{Tm1,Tm2,Tm3},Boolean[])](#770938556)
*  [ExecuteIfTrue{Tm1, Tm2, Tm3}(Action{Tm1,Tm2,Tm3},Tm1,Tm2,Tm3,Boolean[])](#-909465789)
*  [ExecuteIfTrue{Tm1, Tm2, Tm3, Tm4}(Action{Tm1,Tm2,Tm3,Tm4},Tm1,Tm2,Tm3,Tm4,Action{Tm1,Tm2,Tm3,Tm4},Boolean[])](#-482520927)
*  [ExecuteIfTrue{Tm1, Tm2, Tm3, Tm4}(Action{Tm1,Tm2,Tm3,Tm4},Tm1,Tm2,Tm3,Tm4,Boolean[])](#-1888702832)
*  [SafeExecute(Action)](#-1915258444)
*  [SafeExecute(Action,Type[])](#-1402701070)
*  [SafeExecute{Tm1}(Action)](#-336110822)
*  [SafeExecute{Tm1, Tm2}(Action)](#1815181514)
*  [SafeExecute{Tm1, Tm2, Tm3}(Action)](#-46657775)
*  [SafeExecute{Tm1, Tm2, Tm3, Tm4}(Action)](#1136145900)
*  [SafeExecuteExcept(Action,Type[])](#-1742840990)
*  [SafeExecuteExcept{Tm1}(Action)](#-1656495878)
*  [SafeExecuteExcept{Tm1, Tm2}(Action)](#-150317784)
*  [SafeExecuteExcept{Tm1, Tm2, Tm3}(Action)](#-1643836459)
*  [SafeExecuteExcept{Tm1, Tm2, Tm3, Tm4}(Action)](#-1796323844)

# Methods

### ExecuteIfAnyFalse(Action,Action,Boolean[])
<a name="-791561375" />

 Executes the specified action if one of the given Boolean values is false,
                otherwise it executes the specified true action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| falseAction | Action |  The action to execute if any of the given values is false. |
| trueAction | Action |  The action to execute if all values are true. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyFalse(Action,Boolean[])
<a name="829540013" />

 Executes the specified action if one of the given Boolean values is false.

|Name|Type|Description|
|:---|:---|:----------|
| falseAction | Action |  The action to execute if any of the given values is false. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyFalse{Tm1}(Action{Tm1},Tm1,Action{Tm1},Boolean[])
<a name="1694427509" />

 Executes the specified action if one of the given Boolean values is false,
                otherwise it executes the specified true action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| falseAction | Action{Tm1} |  The action to execute if any of the given values is false. |
| parameter | Tm1 |  The parameter to pass to the action with gets executed. |
| trueAction | Action{Tm1} |  The action to execute if all values are true. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyFalse{Tm1}(Action{Tm1},Tm1,Boolean[])
<a name="-321779292" />

 Executes the specified action if one of the given Boolean values is false.

|Name|Type|Description|
|:---|:---|:----------|
| falseAction | Action{Tm1} |  The action to execute if any of the given values is false. |
| parameter | Tm1 |  The parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyFalse{Tm1, Tm2}(Action{Tm1,Tm2},Tm1,Tm2,Action{Tm1,Tm2},Boolean[])
<a name="-461253676" />

 Executes the specified action if one of the given Boolean values is false,
                otherwise it executes the specified true action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2} |  The action to execute if all values are true. |
| falseAction | Tm1 |  The action to execute if any of the given values is false. |
| parameter1 | Tm2 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Action{Tm1,Tm2} |  The second parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyFalse{Tm1, Tm2}(Action{Tm1,Tm2},Tm1,Tm2,Boolean[])
<a name="458276597" />

 Executes the specified action if one of the given Boolean values is false.

|Name|Type|Description|
|:---|:---|:----------|
| falseAction | Action{Tm1,Tm2} |  The action to execute if any of the given values is false. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyFalse{Tm1, Tm2, Tm3}(Action{Tm1,Tm2,Tm3},Tm1,Tm2,Tm3,Action{Tm1,Tm2,Tm3},Boolean[])
<a name="660061351" />

 Executes the specified action if one of the given Boolean values is false,
                otherwise it executes the specified true action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2,Tm3} |  The action to execute if all values are true. |
| falseAction | Tm1 |  The action to execute if any of the given values is false. |
| parameter1 | Tm2 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm3 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Action{Tm1,Tm2,Tm3} |  The third parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyFalse{Tm1, Tm2, Tm3}(Action{Tm1,Tm2,Tm3},Tm1,Tm2,Tm3,Boolean[])
<a name="-261398888" />

 Executes the specified action if one of the given Boolean values is false.

|Name|Type|Description|
|:---|:---|:----------|
| falseAction | Action{Tm1,Tm2,Tm3} |  The action to execute if any of the given values is false. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm3 |  The third parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyFalse{Tm1, Tm2, Tm3, Tm4}(Action{Tm1,Tm2,Tm3,Tm4},Tm1,Tm2,Tm3,Tm4,Action{Tm1,Tm2,Tm3,Tm4},Boolean[])
<a name="-243354225" />

 Executes the specified action if one of the given Boolean values is false,
                otherwise it executes the specified true action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2,Tm3,Tm4} |  The action to execute if all values are true. |
| falseAction | Tm1 |  The action to execute if any of the given values is false. |
| parameter1 | Tm2 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm3 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm4 |  The third parameter to pass to the action with gets executed. |
| parameter4 | Action{Tm1,Tm2,Tm3,Tm4} |  The fourth parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyFalse{Tm1, Tm2, Tm3, Tm4}(Action{Tm1,Tm2,Tm3,Tm4},Tm1,Tm2,Tm3,Tm4,Boolean[])
<a name="-20451616" />

 Executes the specified action if one of the given Boolean values is false.

|Name|Type|Description|
|:---|:---|:----------|
| falseAction | Action{Tm1,Tm2,Tm3,Tm4} |  The action to execute if any of the given values is false. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm3 |  The third parameter to pass to the action with gets executed. |
| parameter4 | Tm4 |  The fourth parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyTrue(Action,Action,Boolean[])
<a name="-1780978133" />

 Executes the specified action if one of the given Boolean values is true,
                otherwise it executes the specified false action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action |  The action to execute if one of the values is true. |
| falseAction | Action |  The action to execute if any of the given values is false. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyTrue(Action,Boolean[])
<a name="1760192402" />

 Executes the specified action if one of the given Boolean values is true.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action |  The action to execute if one of the values is true. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyTrue{Tm1}(Action{Tm1},Tm1,Action{Tm1},Boolean[])
<a name="-1329816331" />

 Executes the specified action if one of the given Boolean values is true,
                otherwise it executes the specified false action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1} |  The action to execute if one of the values is true. |
| falseAction | Tm1 |  The action to execute if any of the given values is false. |
| parameter | Action{Tm1} |  The parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyTrue{Tm1}(Action{Tm1},Tm1,Boolean[])
<a name="1296800" />

 Executes the specified action if one of the given Boolean values is true.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1} |  The action to execute if one of the values is true. |
| parameter | Tm1 |  The parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyTrue{Tm1, Tm2}(Action{Tm1,Tm2},Tm1,Tm2,Action{Tm1,Tm2},Boolean[])
<a name="-1096166061" />

 Executes the specified action if one of the given Boolean values is true,
                otherwise it executes the specified false action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2} |  The action to execute if one of the values is true. |
| falseAction | Tm1 |  The action to execute if any of the given values is false. |
| parameter1 | Tm2 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Action{Tm1,Tm2} |  The second parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyTrue{Tm1, Tm2}(Action{Tm1,Tm2},Tm1,Tm2,Boolean[])
<a name="-2129832022" />

 Executes the specified action if one of the given Boolean values is true.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2} |  The action to execute if one of the values is true. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyTrue{Tm1, Tm2, Tm3}(Action{Tm1,Tm2,Tm3},Tm1,Tm2,Tm3,Action{Tm1,Tm2,Tm3},Boolean[])
<a name="-43748271" />

 Executes the specified action if one of the given Boolean values is true,
                otherwise it executes the specified false action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2,Tm3} |  The action to execute if one of the values is true. |
| falseAction | Tm1 |  The action to execute if any of the given values is false. |
| parameter1 | Tm2 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm3 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Action{Tm1,Tm2,Tm3} |  The third parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyTrue{Tm1, Tm2, Tm3}(Action{Tm1,Tm2,Tm3},Tm1,Tm2,Tm3,Boolean[])
<a name="-1929845436" />

 Executes the specified action if one of the given Boolean values is true.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2,Tm3} |  The action to execute if one of the values is true. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm3 |  The third parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyTrue{Tm1, Tm2, Tm3, Tm4}(Action{Tm1,Tm2,Tm3,Tm4},Tm1,Tm2,Tm3,Tm4,Action{Tm1,Tm2,Tm3,Tm4},Boolean[])
<a name="1492424759" />

 Executes the specified action if one of the given Boolean values is true,
                otherwise it executes the specified false action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2,Tm3,Tm4} |  The action to execute if one of the values is true. |
| falseAction | Tm1 |  The action to execute if any of the given values is false. |
| parameter1 | Tm2 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm3 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm4 |  The third parameter to pass to the action with gets executed. |
| parameter4 | Action{Tm1,Tm2,Tm3,Tm4} |  The fourth parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfAnyTrue{Tm1, Tm2, Tm3, Tm4}(Action{Tm1,Tm2,Tm3,Tm4},Tm1,Tm2,Tm3,Tm4,Boolean[])
<a name="1636238195" />

 Executes the specified action if one of the given Boolean values is true.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2,Tm3,Tm4} |  The action to execute if one of the values is true. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm3 |  The third parameter to pass to the action with gets executed. |
| parameter4 | Tm4 |  The fourth parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfFalse(Action,Action,Boolean[])
<a name="1018767291" />

 Executes the specified action if the given Boolean values are false,
                otherwise it executes the specified true action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action |  The action to execute if any of the given values is true. |
| falseAction | Action |  The action to execute if the given values are false. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfFalse(Action,Boolean[])
<a name="1157624271" />

 Executes the specified action if the given Boolean values are false.

|Name|Type|Description|
|:---|:---|:----------|
| falseAction | Action |  The action to execute if the given values are false. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfFalse{Tm1}(Action{Tm1},Tm1,Action{Tm1},Boolean[])
<a name="148006868" />

 Executes the specified action if the given Boolean values are false,
                otherwise it executes the specified true action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1} |  The action to execute if any of the given values is true. |
| falseAction | Tm1 |  The action to execute if the given values are false. |
| parameter | Action{Tm1} |  The parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfFalse{Tm1}(Action{Tm1},Tm1,Boolean[])
<a name="1138004646" />

 Executes the specified action if the given Boolean values are false.

|Name|Type|Description|
|:---|:---|:----------|
| falseAction | Action{Tm1} |  The action to execute if the given values are false. |
| parameter | Tm1 |  The parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfFalse{Tm1, Tm2}(Action{Tm1,Tm2},Tm1,Tm2,Action{Tm1,Tm2},Boolean[])
<a name="-494547620" />

 Executes the specified action if the given Boolean values are false,
                otherwise it executes the specified true action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2} |  The action to execute if any of the given values is true. |
| falseAction | Tm1 |  The action to execute if the given values are false. |
| parameter1 | Tm2 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Action{Tm1,Tm2} |  The second parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfFalse{Tm1, Tm2}(Action{Tm1,Tm2},Tm1,Tm2,Boolean[])
<a name="-1935649325" />

 Executes the specified action if the given Boolean values are false.

|Name|Type|Description|
|:---|:---|:----------|
| falseAction | Action{Tm1,Tm2} |  The action to execute if the given values are false. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfFalse{Tm1, Tm2, Tm3}(Action{Tm1,Tm2,Tm3},Tm1,Tm2,Tm3,Action{Tm1,Tm2,Tm3},Boolean[])
<a name="1108433399" />

 Executes the specified action if the given Boolean values are false,
                otherwise it executes the specified true action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2,Tm3} |  The action to execute if any of the given values is true. |
| falseAction | Tm1 |  The action to execute if the given values are false. |
| parameter1 | Tm2 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm3 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Action{Tm1,Tm2,Tm3} |  The third parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfFalse{Tm1, Tm2, Tm3}(Action{Tm1,Tm2,Tm3},Tm1,Tm2,Tm3,Boolean[])
<a name="-1155043161" />

 Executes the specified action if the given Boolean values are false.

|Name|Type|Description|
|:---|:---|:----------|
| falseAction | Action{Tm1,Tm2,Tm3} |  The action to execute if the given values are false. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm3 |  The third parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfFalse{Tm1, Tm2, Tm3, Tm4}(Action{Tm1,Tm2,Tm3,Tm4},Tm1,Tm2,Tm3,Tm4,Action{Tm1,Tm2,Tm3,Tm4},Boolean[])
<a name="537023934" />

 Executes the specified action if the given Boolean values are false,
                otherwise it executes the specified true action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2,Tm3,Tm4} |  The action to execute if any of the given values is true. |
| falseAction | Tm1 |  The action to execute if the given values are false. |
| parameter1 | Tm2 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm3 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm4 |  The third parameter to pass to the action with gets executed. |
| parameter4 | Action{Tm1,Tm2,Tm3,Tm4} |  The fourth parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfFalse{Tm1, Tm2, Tm3, Tm4}(Action{Tm1,Tm2,Tm3,Tm4},Tm1,Tm2,Tm3,Tm4,Boolean[])
<a name="-326607794" />

 Executes the specified action if the given Boolean values are false.

|Name|Type|Description|
|:---|:---|:----------|
| falseAction | Action{Tm1,Tm2,Tm3,Tm4} |  The action to execute if the given values are false. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm3 |  The third parameter to pass to the action with gets executed. |
| parameter4 | Tm4 |  The fourth parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfTrue(Action,Action,Boolean[])
<a name="-264653554" />

 Executes the specified action if the given Boolean values are true,
                otherwise it executes the specified false action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action |  The action to execute if the given values are true. |
| falseAction | Action |  The action to execute if any of the given values is false. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfTrue(Action,Boolean[])
<a name="1202437488" />

 Executes the specified action if the given Boolean values are true.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action |  The action to execute if the given values are true. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfTrue{Tm1}(Action{Tm1},Tm1,Action{Tm1},Boolean[])
<a name="1533466465" />

 Executes the specified action if the given Boolean values are true,
                otherwise it executes the specified false action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1} |  The action to execute if the given values are true. |
| parameter | Tm1 |  The parameter to pass to the action with gets executed. |
| falseAction | Action{Tm1} |  The action to execute if any of the given values is false. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfTrue{Tm1}(Action{Tm1},Tm1,Boolean[])
<a name="-686703032" />

 Executes the specified action if the given Boolean values are true.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1} |  The action to execute if the given values are true. |
| parameter | Tm1 |  The parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfTrue{Tm1, Tm2}(Action{Tm1,Tm2},Tm1,Tm2,Action{Tm1,Tm2},Boolean[])
<a name="-740008675" />

 Executes the specified action if the given Boolean values are true,
                otherwise it executes the specified false action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2} |  The action to execute if the given values are true. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| falseAction | Action{Tm1,Tm2} |  The action to execute if any of the given values is false. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfTrue{Tm1, Tm2}(Action{Tm1,Tm2},Tm1,Tm2,Boolean[])
<a name="-986116542" />

 Executes the specified action if the given Boolean values are true.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2} |  The action to execute if the given values are true. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfTrue{Tm1, Tm2, Tm3}(Action{Tm1,Tm2,Tm3},Tm1,Tm2,Tm3,Action{Tm1,Tm2,Tm3},Boolean[])
<a name="770938556" />

 Executes the specified action if the given Boolean values are true,
                otherwise it executes the specified false action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2,Tm3} |  The action to execute if the given values are true. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm3 |  The third parameter to pass to the action with gets executed. |
| falseAction | Action{Tm1,Tm2,Tm3} |  The action to execute if any of the given values is false. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfTrue{Tm1, Tm2, Tm3}(Action{Tm1,Tm2,Tm3},Tm1,Tm2,Tm3,Boolean[])
<a name="-909465789" />

 Executes the specified action if the given Boolean values are true.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2,Tm3} |  The action to execute if the given values are true. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm3 |  The third parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfTrue{Tm1, Tm2, Tm3, Tm4}(Action{Tm1,Tm2,Tm3,Tm4},Tm1,Tm2,Tm3,Tm4,Action{Tm1,Tm2,Tm3,Tm4},Boolean[])
<a name="-482520927" />

 Executes the specified action if the given Boolean values are true,
                otherwise it executes the specified false action, if one is specified.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2,Tm3,Tm4} |  The action to execute if the given values are true. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm3 |  The third parameter to pass to the action with gets executed. |
| parameter4 | Tm4 |  The fourth parameter to pass to the action with gets executed. |
| falseAction | Action{Tm1,Tm2,Tm3,Tm4} |  The action to execute if any of the given values is false. |
| values | Boolean[] |  The Boolean values to check. |


### ExecuteIfTrue{Tm1, Tm2, Tm3, Tm4}(Action{Tm1,Tm2,Tm3,Tm4},Tm1,Tm2,Tm3,Tm4,Boolean[])
<a name="-1888702832" />

 Executes the specified action if the given Boolean values are true.

|Name|Type|Description|
|:---|:---|:----------|
| trueAction | Action{Tm1,Tm2,Tm3,Tm4} |  The action to execute if the given values are true. |
| parameter1 | Tm1 |  The first parameter to pass to the action with gets executed. |
| parameter2 | Tm2 |  The second parameter to pass to the action with gets executed. |
| parameter3 | Tm3 |  The third parameter to pass to the action with gets executed. |
| parameter4 | Tm4 |  The fourth parameter to pass to the action with gets executed. |
| values | Boolean[] |  The Boolean values to check. |


### SafeExecute(Action)
<a name="-1915258444" />

 Executes the given action insode of a try catch block and catches all exceptions.

|Name|Type|Description|
|:---|:---|:----------|
| action | Action |  The action to execute. |
 Returns true if the action was executed without an exception, otherwise false.

### SafeExecute(Action,Type[])
<a name="-1402701070" />

 Executes the given action insode of a try catch block. Cataches all exception types contained in the given list of
                exception types.

|Name|Type|Description|
|:---|:---|:----------|
| action | Action |  The action to execute. |
| exceptionsToCatch | Type[] |  A list of exception types to catch. |
 Returns true if the action was executed without an exception, otherwise false.

### SafeExecute{Tm1}(Action)
<a name="-336110822" />

 Executes the given action insode of a try catch block. Cataches exceptions of the given type.

|Name|Type|Description|
|:---|:---|:----------|
| action | Action |  The action to execute. |
 Returns true if the action was executed without an exception, otherwise false.

### SafeExecute{Tm1, Tm2}(Action)
<a name="1815181514" />

 Executes the given action insode of a try catch block. Cataches exceptions of the given types.

|Name|Type|Description|
|:---|:---|:----------|
| action | Action |  The action to execute. |
 Returns true if the action was executed without an exception, otherwise false.

### SafeExecute{Tm1, Tm2, Tm3}(Action)
<a name="-46657775" />

 Executes the given action insode of a try catch block. Cataches exceptions of the given types.

|Name|Type|Description|
|:---|:---|:----------|
| action | Action |  The action to execute. |
 Returns true if the action was executed without an exception, otherwise false.

### SafeExecute{Tm1, Tm2, Tm3, Tm4}(Action)
<a name="1136145900" />

 Executes the given action insode of a try catch block. Cataches exceptions of the given types.

|Name|Type|Description|
|:---|:---|:----------|
| action | Action |  The action to execute. |
 Returns true if the action was executed without an exception, otherwise false.

### SafeExecuteExcept(Action,Type[])
<a name="-1742840990" />

 Executes the given action insed of a try catch block and catches all excepton expect the given ones.

|Name|Type|Description|
|:---|:---|:----------|
| action | Action |  The action to execute. |
| exceptionsToThrow | Type[] |  The exceptions to throw. |
 Returns true if the action was executed without an exception, otherwise false.

### SafeExecuteExcept{Tm1}(Action)
<a name="-1656495878" />

 Executes the given action insed of a try catch block and catches all excepton expect the spcified type.

|Name|Type|Description|
|:---|:---|:----------|
| action | Action |  The action to execute. |
 Returns true if the action was executed without an exception, otherwise false.

### SafeExecuteExcept{Tm1, Tm2}(Action)
<a name="-150317784" />

 Executes the given action insed of a try catch block and catches all excepton expect the spcified typea.

|Name|Type|Description|
|:---|:---|:----------|
| action | Action |  The action to execute. |
 Returns true if the action was executed without an exception, otherwise false.

### SafeExecuteExcept{Tm1, Tm2, Tm3}(Action)
<a name="-1643836459" />

 Executes the given action insed of a try catch block and catches all excepton expect the spcified typea.

|Name|Type|Description|
|:---|:---|:----------|
| action | Action |  The action to execute. |
 Returns true if the action was executed without an exception, otherwise false.

### SafeExecuteExcept{Tm1, Tm2, Tm3, Tm4}(Action)
<a name="-1796323844" />

 Executes the given action insed of a try catch block and catches all excepton expect the spcified typea.

|Name|Type|Description|
|:---|:---|:----------|
| action | Action |  The action to execute. |
 Returns true if the action was executed without an exception, otherwise false.