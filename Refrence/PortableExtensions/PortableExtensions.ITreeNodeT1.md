# ITreeNode{T1}
 Interface representing a tree node.

*  [Add(T1)](#-1805059144)
*  [Add(PortableExtensions.ITreeNode{T1})](#-773612653)
*  [FindNode(T1)](#310633387)
*  [FindNode(Func{PortableExtensions.ITreeNode{T1},Boolean})](#-1970381838)
*  [FindValue(Func{PortableExtensions.ITreeNode{T1},Boolean})](#-1333598951)
*  [SetAllDirections(PortableExtensions.TreeTraversalDirection)](#1030834787)
*  [SetParent(PortableExtensions.ITreeNode{T1},Boolean,Boolean)](#1064094635)
*  [AncestorsTraversalDirection](#150907956)
*  [Children](#-1621901053)
*  [Depth](#-1153176284)
*  [Descendants](#1115223087)
*  [DescendantsTraversalDirection](#356389927)
*  [DisposeTraversalDirection](#994717012)
*  [HasChildren](#1987479530)
*  [HasParent](#-1550078000)
*  [Parent](#-1079125844)
*  [Root](#-1966930467)
*  [SearchTraversalDirection](#-1931901763)
*  [TraversalDirection](#1210358849)
*  [Value](#-801347975)

# Properties

### AncestorsTraversalDirection
<a name="150907956" />

 Gets or sets the ancestors traversal direction.

 The ancestors traversal direction.



### Children
<a name="-1621901053" />

 Gets the children of the node.

 The children of the node.



### Depth
<a name="-1153176284" />

 Gets the depth of the node.

 The depth of the node.



### Descendants
<a name="1115223087" />

 Gets an enumeration of all tree nodes which are below the current node in the tree.

 An enumeration of all tree nodes which are below the current node in the tree.



### DescendantsTraversalDirection
<a name="356389927" />

 Gets or sets the descendants traversal direction.

 The descendants traversal direction.



### DisposeTraversalDirection
<a name="994717012" />

 Gets or sets the dispose traversal direction.

 The dispose traversal direction.



### HasChildren
<a name="1987479530" />

 Gets a value indicating whether the node has any children or not.

 A value indicating whether the node has any children or not.



### HasParent
<a name="-1550078000" />

 Gets a value indicating whether the node has a parent or not.

 A value indicating whether the node has a parent or not.



### Parent
<a name="-1079125844" />

 Gets or sets the parent of the node.

 The parent of the node.



### Root
<a name="-1966930467" />

 Gets the root of the tree.

 The root of the tree.



### SearchTraversalDirection
<a name="-1931901763" />

 Gets or sets the search traversal direction.

 The search traversal direction.



### TraversalDirection
<a name="1210358849" />

 Gets or sets the traversal direction used to enumerate the nodes.

 The traversal direction used to enumerate the nodes.



### Value
<a name="-801347975" />

 Gets or sets the value of the node.

 The value of the node.

# Methods

### Add(T1)
<a name="-1805059144" />

 Adds the given value as child to the node.

|Name|Type|Description|
|:---|:---|:----------|
| value | T1 |  The value to add. |
 Returns the added node.

### Add(PortableExtensions.ITreeNode{T1})
<a name="-773612653" />

 Adds the given node as child to the node, if it is not already a child of the node.

|Name|Type|Description|
|:---|:---|:----------|
| node | PortableExtensions.ITreeNode{T1} |  The node to add. |
 Returns the added node.

### FindNode(T1)
<a name="310633387" />

 Gets the nodes with the given value.

|Name|Type|Description|
|:---|:---|:----------|
| value | T1 |  The value to search. |
 Returns the nodes with the given value.

### FindNode(Func{PortableExtensions.ITreeNode{T1},Boolean})
<a name="-1970381838" />

 Gets the nodes which matches the given predicate.

> **Remarks** Starts the search at the current tree node and traverses down the tree (Direction based on [PortableExtensions.ITreeNode`1.SearchTraversalDirection](PortableExtensions.ITreeNode`1.SearchTraversalDirection) ). 

|Name|Type|Description|
|:---|:---|:----------|
| predicate | Func{PortableExtensions.ITreeNode{T1} |  The predicate. |
 Returns the nodes which matches the given predicate.

### FindValue(Func{PortableExtensions.ITreeNode{T1},Boolean})
<a name="-1333598951" />

 Gets the values which matches the given predicate.

> **Remarks** Starts the search at the current tree node and traverses down the tree (Direction based on [PortableExtensions.ITreeNode`1.SearchTraversalDirection](PortableExtensions.ITreeNode`1.SearchTraversalDirection) ). 

|Name|Type|Description|
|:---|:---|:----------|
| predicate | Func{PortableExtensions.ITreeNode{T1} |  The predicate. |
 Returns the values which matches the given predicate.

### SetAllDirections(PortableExtensions.TreeTraversalDirection)
<a name="1030834787" />

 Sets all directions ( [PortableExtensions.ITreeNode`1.DisposeTraversalDirection](PortableExtensions.ITreeNode`1.DisposeTraversalDirection) , [PortableExtensions.ITreeNode`1.SearchTraversalDirection](PortableExtensions.ITreeNode`1.SearchTraversalDirection) , [PortableExtensions.ITreeNode`1.AncestorsTraversalDirection](PortableExtensions.ITreeNode`1.AncestorsTraversalDirection) , [PortableExtensions.ITreeNode`1.DescendantsTraversalDirection](PortableExtensions.ITreeNode`1.DescendantsTraversalDirection) ).

|Name|Type|Description|
|:---|:---|:----------|
| direction | PortableExtensions.TreeTraversalDirection |  The new direction. |


### SetParent(PortableExtensions.ITreeNode{T1},Boolean,Boolean)
<a name="1064094635" />

 Sets the parent of the tree node.

> **Remarks** TODO: add test for detachFromOldParent 

|Name|Type|Description|
|:---|:---|:----------|
| parent | PortableExtensions.ITreeNode{T1} |  The new parent. |
| attacheToNewParent | Boolean |  A value determining whether the node should add it self to the children of the new parent
                or not. |
| detachFromOldParent | Boolean |  A value indicating whether the node should detach itself from it's old parent or not. |
