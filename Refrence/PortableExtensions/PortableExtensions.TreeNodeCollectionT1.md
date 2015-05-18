# TreeNodeCollection{T1}
 Class representing a collection of tree nodes.

*  [_parent](#-762956365)
*  [#ctor(PortableExtensions.ITreeNode{T1})](#-1698398572)
*  [Add(T1)](#-1805059144)
*  [Add(PortableExtensions.ITreeNode{T1})](#-773612653)
*  [Add(PortableExtensions.ITreeNode{T1},Boolean)](#1615212348)
*  [DetachFromParent()](#57529719)
*  [Remove(PortableExtensions.ITreeNode{T1})](#573363736)
*  [Remove(PortableExtensions.ITreeNode{T1},Boolean)](#-36261183)
*  [ToString()](#-1963266796)
*  [Parent](#-1079125844)

# Fields

### _parent
<a name="-762956365" />

 The parent of the tree node collection.

# Properties

### Parent
<a name="-1079125844" />

 Gets the parent of the collection.

 The parent of the collection.

# Methods

### #ctor(PortableExtensions.ITreeNode{T1})
<a name="-1698398572" />

 Initialize a new instance of the [PortableExtensions.TreeNodeCollection{T1}](PortableExtensions.TreeNodeCollectionT1) class.

|Name|Type|Description|
|:---|:---|:----------|
| parent | PortableExtensions.ITreeNode{T1} |  The parent of the node. |


### Add(T1)
<a name="-1805059144" />

 Adds the given value as new node to the list and sets it's parent to the parent of the list.

|Name|Type|Description|
|:---|:---|:----------|
| value | T1 |  The value to add. |
 Returns the new created node.

### Add(PortableExtensions.ITreeNode{T1})
<a name="-773612653" />

 Adds the given item to the list and sets it's parent to the parent of the list.

|Name|Type|Description|
|:---|:---|:----------|
| item | PortableExtensions.ITreeNode{T1} |  The item to add. |


### Add(PortableExtensions.ITreeNode{T1},Boolean)
<a name="1615212348" />

 Adds the given item to the list and sets it's parent to the parent of the list.

|Name|Type|Description|
|:---|:---|:----------|
| item | PortableExtensions.ITreeNode{T1} |  The item to add. |
| setParent | Boolean |  A value indicating weather the parent of the given item should be set to the parent of the
                collection or not. |


### DetachFromParent()
<a name="57529719" />

 Detaches the collection and all it's items form it's current parent.



### Remove(PortableExtensions.ITreeNode{T1})
<a name="573363736" />

 Removes the given item form the list and sets it's parent to null.

|Name|Type|Description|
|:---|:---|:----------|
| item | PortableExtensions.ITreeNode{T1} |  The item to remove. |
 true if item is successfully removed; otherwise, false. This method also
                returns false if item was not found in the original [System.Collections.ObjectModel.Collection{T1}](System.Collections.ObjectModel.CollectionT1).

### Remove(PortableExtensions.ITreeNode{T1},Boolean)
<a name="-36261183" />

 Removes the given item form the list and sets it's parent to null.

|Name|Type|Description|
|:---|:---|:----------|
| item | PortableExtensions.ITreeNode{T1} |  The item to remove. |
| setParent | Boolean |  A value indicating whether the parent of the item should get set to null or not. |
 true if item is successfully removed; otherwise, false. This method also
                returns false if item was not found in the original [System.Collections.ObjectModel.Collection{T1}](System.Collections.ObjectModel.CollectionT1).

### ToString()
<a name="-1963266796" />

 Returns a string that represents the current object.

 A string that represents the current object.