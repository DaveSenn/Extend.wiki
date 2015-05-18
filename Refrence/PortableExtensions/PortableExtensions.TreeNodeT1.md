# TreeNode{T1}
 Class representing a node of a tree.

*  [_ancestorsTraversalDirection](#-566676322)
*  [_children](#1455153524)
*  [_descendantsTraversalDirection](#56042764)
*  [_disposeTraversalDirection](#-1754388309)
*  [_parent](#-762956365)
*  [_searchTraversalDirection](#1978203527)
*  [_traversalDirection](#-1115063048)
*  [_value](#797879737)
*  [#ctor()](#-26569336)
*  [#ctor(T1)](#-1946265843)
*  [#ctor(T1,PortableExtensions.ITreeNode{T1})](#107757074)
*  [#ctor(T1,PortableExtensions.ITreeNode{T1},PortableExtensions.ITreeNodeCollection{T1})](#83268347)
*  [#ctor(T1,PortableExtensions.ITreeNodeCollection{T1})](#-1092333584)
*  [#ctor(PortableExtensions.ITreeNode{T1})](#-1698398572)
*  [#ctor(PortableExtensions.ITreeNodeCollection{T1})](#-1131030809)
*  [Add(T1)](#-1805059144)
*  [Add(PortableExtensions.ITreeNode{T1})](#-773612653)
*  [Dispose()](#-1214217067)
*  [Dispose(Boolean)](#-1672028724)
*  [Finalize()](#256041785)
*  [FindNode(T1)](#310633387)
*  [FindNode(Func{PortableExtensions.ITreeNode{T1},Boolean})](#-1970381838)
*  [FindValue(Func{PortableExtensions.ITreeNode{T1},Boolean})](#-1333598951)
*  [GetAncestors()](#-1375799752)
*  [GetDescendants(Collections.Generic.List{PortableExtensions.ITreeNode{T1}})](#-1747779414)
*  [GetEnumerator()](#1990363824)
*  [GetEnumeratorInternal()](#1935837100)
*  [SetAllDirections(PortableExtensions.TreeTraversalDirection)](#1030834787)
*  [SetParent(PortableExtensions.ITreeNode{T1},Boolean,Boolean)](#1064094635)
*  [System#Collections#IEnumerable#GetEnumerator()](#1827552375)
*  [ToString()](#-1963266796)
*  [Ancestors](#293961528)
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

# Fields

### _ancestorsTraversalDirection
<a name="-566676322" />

 The ancestors traversal direction.



### _children
<a name="1455153524" />

 The children of the node.



### _descendantsTraversalDirection
<a name="56042764" />

 The descendants traversal direction.



### _disposeTraversalDirection
<a name="-1754388309" />

 The disposable traversal direction.



### _parent
<a name="-762956365" />

 The parent of the node.



### _searchTraversalDirection
<a name="1978203527" />

 The search traversal direction.



### _traversalDirection
<a name="-1115063048" />

 The traversal direction.



### _value
<a name="797879737" />

 The value of the node.

# Properties

### Ancestors
<a name="293961528" />

 Gets an enumeration of all tree nodes which are above the current node in the tree.

 An enumeration of all tree nodes which are above the current node in the tree.



### AncestorsTraversalDirection
<a name="150907956" />

 Gets or sets the ancestors traversal direction.

 The ancestors traversal direction.



### Children
<a name="-1621901053" />

 Gets or sets the children of the node.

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

### #ctor()
<a name="-26569336" />

 Creates a new instance of the [PortableExtensions.TreeNode{T1}](PortableExtensions.TreeNodeT1) class.



### #ctor(T1)
<a name="-1946265843" />

 Creates a new instance of the [PortableExtensions.TreeNode{T1}](PortableExtensions.TreeNodeT1) class.

|Name|Type|Description|
|:---|:---|:----------|
| value | T1 |  The value of the node. |


### #ctor(T1,PortableExtensions.ITreeNode{T1})
<a name="107757074" />

 Creates a new instance of the [PortableExtensions.TreeNode{T1}](PortableExtensions.TreeNodeT1) class.

|Name|Type|Description|
|:---|:---|:----------|
| value | T1 |  The value of the node. |
| parent | PortableExtensions.ITreeNode{T1} |  The parent of the node. |


### #ctor(T1,PortableExtensions.ITreeNode{T1},PortableExtensions.ITreeNodeCollection{T1})
<a name="83268347" />

 Creates a new instance of the [PortableExtensions.TreeNode{T1}](PortableExtensions.TreeNodeT1) class.

|Name|Type|Description|
|:---|:---|:----------|
| value | T1 |  The value of the node. |
| parent | PortableExtensions.ITreeNode{T1} |  The parent of the node. |
| children | PortableExtensions.ITreeNodeCollection{T1} |  The children of the node. |


### #ctor(T1,PortableExtensions.ITreeNodeCollection{T1})
<a name="-1092333584" />

 Creates a new instance of the [PortableExtensions.TreeNode{T1}](PortableExtensions.TreeNodeT1) class.

|Name|Type|Description|
|:---|:---|:----------|
| value | T1 |  The value of the node. |
| children | PortableExtensions.ITreeNodeCollection{T1} |  The children of the node. |


### #ctor(PortableExtensions.ITreeNode{T1})
<a name="-1698398572" />

 Creates a new instance of the [PortableExtensions.TreeNode{T1}](PortableExtensions.TreeNodeT1) class.

|Name|Type|Description|
|:---|:---|:----------|
| parent | PortableExtensions.ITreeNode{T1} |  The parent of the node. |


### #ctor(PortableExtensions.ITreeNodeCollection{T1})
<a name="-1131030809" />

 Creates a new instance of the [PortableExtensions.TreeNode{T1}](PortableExtensions.TreeNodeT1) class.

|Name|Type|Description|
|:---|:---|:----------|
| children | PortableExtensions.ITreeNodeCollection{T1} |  The children of the node. |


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

### Dispose()
<a name="-1214217067" />

 Release all resources hold by the node.



### Dispose(Boolean)
<a name="-1672028724" />

 Releases the managed and unmanaged resource hold by the node.

|Name|Type|Description|
|:---|:---|:----------|
| disposing | Boolean |  A value of true to release managed resources, false to release unmanaged resources. |


### Finalize()
<a name="256041785" />

 Destructs the tree node..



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

> **Remarks** Starts the search at the current tree node and traverses down the tree (Direction based on [PortableExtensions.TreeNode`1.SearchTraversalDirection](PortableExtensions.TreeNode`1.SearchTraversalDirection) ). 

|Name|Type|Description|
|:---|:---|:----------|
| predicate | Func{PortableExtensions.ITreeNode{T1} |  The predicate. |
 Returns the nodes which matches the given predicate.

### FindValue(Func{PortableExtensions.ITreeNode{T1},Boolean})
<a name="-1333598951" />

 Gets the values which matches the given predicate.

> **Remarks** Starts the search at the current tree node and traverses down the tree (Direction based on [PortableExtensions.TreeNode`1.SearchTraversalDirection](PortableExtensions.TreeNode`1.SearchTraversalDirection) ). 

|Name|Type|Description|
|:---|:---|:----------|
| predicate | Func{PortableExtensions.ITreeNode{T1} |  The predicate. |
 Returns the values which matches the given predicate.

### GetAncestors()
<a name="-1375799752" />

 Gets the ancestors of the node.

 Returns the given ancestors, including the parent of the current node if it has one.

### GetDescendants(Collections.Generic.List{PortableExtensions.ITreeNode{T1}})
<a name="-1747779414" />

 Gets the descendants of the node.

|Name|Type|Description|
|:---|:---|:----------|
| descendants | Collections.Generic.List{PortableExtensions.ITreeNode{T1}} |  A collection of descendants of the parent(s) of the current node. |
 Returns the given descendants, including the children of the current node if it has any.

### GetEnumerator()
<a name="1990363824" />

 Returns an enumerator that iterates through the collection.

 A [System.Collections.Generic.IEnumerator{T1}](System.Collections.Generic.IEnumeratorT1) that can be used to iterate through the collection.

### GetEnumeratorInternal()
<a name="1935837100" />

 Internal implementation to get a enumeration in the specified order.

 Returns a  enumeration of all nodes.

### SetAllDirections(PortableExtensions.TreeTraversalDirection)
<a name="1030834787" />

 Sets all directions ( [PortableExtensions.TreeNode`1.DisposeTraversalDirection](PortableExtensions.TreeNode`1.DisposeTraversalDirection) , [PortableExtensions.TreeNode`1.SearchTraversalDirection](PortableExtensions.TreeNode`1.SearchTraversalDirection) , [PortableExtensions.TreeNode`1.AncestorsTraversalDirection](PortableExtensions.TreeNode`1.AncestorsTraversalDirection) , [PortableExtensions.TreeNode`1.DescendantsTraversalDirection](PortableExtensions.TreeNode`1.DescendantsTraversalDirection) ).

|Name|Type|Description|
|:---|:---|:----------|
| direction | PortableExtensions.TreeTraversalDirection |  The new direction. |


### SetParent(PortableExtensions.ITreeNode{T1},Boolean,Boolean)
<a name="1064094635" />

 Sets the parent of the tree node.

|Name|Type|Description|
|:---|:---|:----------|
| parent | PortableExtensions.ITreeNode{T1} |  The new parent. |
| attacheToNewParent | Boolean |  A value determining whether the node should add it self to the children of the new parent
                or not. |
| detachFromOldParent | Boolean |  A value indicating whether the node should detach itself from it's old parent or not. |


### System#Collections#IEnumerable#GetEnumerator()
<a name="1827552375" />

 Returns an enumerator that iterates through the collection.

 A [System.Collections.IEnumerator](System.Collections.IEnumerator) that can be used to iterate through the collection.

### ToString()
<a name="-1963266796" />

 Returns a string that represents the current object.

 A string that represents the current object.