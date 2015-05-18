# EventHandlerEx
 Class containing some extension methods for [System.EventHandler](System.EventHandler) and [System.EventHandler{T1}](System.EventHandlerT1).

*  [Raise(EventHandler,Object,EventArgs)](#150817050)
*  [Raise{Tm1}(EventHandler{Tm1},Object,Tm1)](#-1177169414)

# Methods

### Raise(EventHandler,Object,EventArgs)
<a name="150817050" />

 Raises the given [System.EventHandler](System.EventHandler) with **sender** as sender and **e** as argument.

|Name|Type|Description|
|:---|:---|:----------|
| eventHandler | EventHandler |  The [System.EventHandler](System.EventHandler) to raise. |
| sender | Object |  The sender of the event. |
| e | EventArgs |  The event arguments. |
 Returns the given event handler.

### Raise{Tm1}(EventHandler{Tm1},Object,Tm1)
<a name="-1177169414" />

 Raises the given [System.EventHandler](System.EventHandler) with **sender** as sender and **e** as argument.

|Name|Type|Description|
|:---|:---|:----------|
| eventHandler | EventHandler{Tm1} |  The [System.EventHandler](System.EventHandler) to raise. |
| sender | Object |  The sender of the event. |
| e | Tm1 |  The event arguments. |
 Returns the given event handler.