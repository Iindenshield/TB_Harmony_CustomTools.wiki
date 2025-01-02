# Arm autorig for TB Harmony
###### link to original page: https://github.com/Iindenshield/TB_Harmony_CustomTools/wiki/armRig.js

## How it works
###### DISCLAIMER: I won't explain the process of building an arm.

1. Create three drawing layers: Upper_Arm-guide, Lower_Arm-guide and Hand-guide. Group them under arm_guides-G
2. On each layer, create an ellipses and place it to mark the corresponding joint position (e.g. Lower_Arm-guide's ellipses represents the elbow joint)
3. Draw the arm following the guides (useful tutorial by Fabio Gioffre: [Perfect Arm Joints in Harmony 22](https://www.youtube.com/watch?v=m_hs9519r2U)) and store each part on separate drawing layers: Upper_Arm, Lower_Arm and Hand

![guides](https://github.com/user-attachments/assets/0cf261b9-8ce7-4baa-9c04-602e00c6deb4)

> Expected arm's structure (Hand, Lower_Arm and Upper_Arm may have sublayers such as CUTTER, OVERLAY, etc...):
```
Top
├── arm_guides-G
│   ├── Hand-guide
│   ├── Lower_Arm-guide 
│   └── Upper_Arm-guide
├── Hand
├── Lower_Arm
└── Upper_Arm
```
4. Select Hand, Lower_Arm and Upper_Arm (order doesn't matter), then run the script

## Implementation
The algorithm is inspired by popular Autodesk Maya auto-rigging tools (e.g.: mGear, AdvancedSkeleton):
* **arm_guides-G**: a group where guides are stored. They will be used to correctly place Pegs
* **Hand, Lower_Arm and Upper_Arm drawing layers**: can be considered as the geometry

1. Get a list of selected nodes and a list of all nodes in the scene (except for arm guides)
2. Create extra pegs: arm master and lower arm + hand peg
3. Create a peg for each drawing layer then match its pivot to the corresponding guide's pivot
4. Rename sublayers accordingly to their parent drawing layer (batch renaming for consistency)

## Code Breakdown
### 1. makeList()
> **Parameters**  
> elements : set of elements  
> nElements : number of elements  
>  
> **Returns**  
> a JavaScript array

In TB Harmony, ``selection.selectedNodes()`` —and many other functions— does not return a regular JavaScript array. So, here is a custom function that returns an actual array. 

```javascript
function makeList(elements, nElements) {

	// creates a javascript Array
	var newList = [];
	for (var sl=0; sl < nElements; sl++) {
		newList.push(elements[sl]);
	}
	return newList;

}
```
Now, ```MessageLog.trace("Is newList an Array? " + Array.isArray(newList));``` will return ```true```.

### 2. getAllDescendants()
> **Parameters**  
> parentNodePath : the full path of a node   
>  
> **Returns**  
> an array containing all descendant nodes of the input node

In TB Harmony, ```node.subNodes(inputNode)``` only retrieves the direct child nodes of a given node. So, to get **all** descendant nodes this custom function can be used. Note that if ```inputNode === "Top"``` the output array will contain all nodes in the scene.

```javascript
function getAllDescendants(parentNodePath) {
	var listOfDescendants = [];
	var directChildren = node.subNodes(parentNodePath);

        // Loop through all direct children
	for (var c = 0; c < directChildren.length; c++) {
		var child = directChildren[c];
                // Add child to descendants list
		listOfDescendants.push(child);

		// Recursively find and add grandchildren and beyond
		var childDescendants = getAllDescendants(child);
		// concatenate the current direct child's descendants list with the parentNode's direct children list
                listOfDescendants = listOfDescendants.concat(childDescendants);
        }
	return listOfDescendants;
}
```

#### 2.1 Observations
Recursion ensures that not only the direct children but also grandchildren, great-grandchildren, etc., are collected. Moreover, it is particularly suited for tree-like structures. In the end, the function combines the current list of descendants —`listOfDescendants`— with the descendants returned by the recursive call for the current child.

```
Top
├── A
│   ├── A1
│   └── A2
│       └── A21
└── B
```

- If `getAllDescendants("Top")` is called:
  - `directChildren` of `Top`: `[A, B]`
  - `childDescendants` of `A`: `[A1, A2, A21]`
  - `childDescendants` of `A1`: `[]`
  - `childDescendants` of `A2`: `[]`
  - `childDescendants` of `A21`: `[]`
  - `childDescendants` of `B`: `[]`
  - Final result: `[A, A1, A2, A21, B]`

Notice that when getAllDescendants gets called on a leaf node (a node without children) —B, for example— doesn't go out of range. Indeed, the for loop condition —`c < directChildren.length`— naturally prevents the loop from executing if directChildren is empty, since 0 < 0 is false.
However, adding an explicit check for empty lists could make the function slightly more efficient and improve readability:

```javascript
if (directChildren.length === 0) {
                // Early exit if no children
		return listOfDescendants; 
	}
```

### 3. Anonymous Functions
> **Parameters**  
> item: a placeholder for the actual element we are calling the function over 

In JavaScript, functions that are defined without a name are known as a anonymous/callback functions —`function(item)`, for example. They are usually passed as arguments to other functions, which use their returned values to perform their tasks —`.filter(), for example`.

Notice that `function(parameters)` is the traditional function syntax in JS. However, it can be replaced with arrow functions `=>` when supported by the environment: `(parameter => operations)`.

### 4. renameSublayers(listOfAllNodes, listOfSelLayers)
> **Parameters**  
> listOfAllNodes: a list of nodes to rename
> listOfSelLayers: a list of selected nodes   

This function renames all sublayers of a given layer. Thanks to the recursive function `getParentLayer()`, it renames also non-direct children of a selected node, Cutter, for example:

```
Top
└── Hand
    └── Overlay-layer_1
        └── Cutter
```

```javascript
function renameSublayers(listOfAllNodes, listOfSelLayers) {
	var n_sn = listOfAllNodes.length;
	for (var s=0; s < n_sn; s++) {
		// get node's parent
		var currentNode = listOfAllNodes[s];
		var parentNodePath = getParentLayer(currentNode, selNodes);
		// in javascript "" = false
		if (parentNodePath) {
			parentNodeName = node.getName(parentNodePath)
			var currentNodeName = node.getName(currentNode);
			node.rename(currentNode, parentNodeName + "_" + currentNodeName);
			// update node's name in listOfAllNodes too (fixes cutter and hand_Line-Art)
			listOfAllNodes[s] = parentNodePath + "/" + parentNodeName + "_" + currentNodeName;
		}
	}
	return;
}
```

#### 4.1 getParentLayer(nodePath, listOfPossibleParents)
> **Parameters**  
> nodePath : the full path of a node   
> listOfPossibleParents: a list of possible parent nodes
>  
> **Returns**  
> parent node's path of the input node

This recursive function finds the parent of a given node.

```javascript
function getParentLayer(inputNode, listOfLayers) {
	// get parent
	var parentNodePath = node.srcNode(inputNode,0);
	// if parent is one of the selected layers, get name
	if (listOfLayers.indexOf(parentNodePath) !== -1) {
		return parentNodePath;
	} else if (parentNodePath) {
		return getParentLayer(parentNodePath, listOfLayers);
	} else {return "";}
}
```
#### 4.2 Observations
What if parent node is `Top`? 
```
Top
 └─ Hand
     └─ Overlay-layer_1
```
In this example, `Overlay-layer_1` is directly connected to `Hand` so, `node.srcNode("Top/Hand/Overlay-layer_1", 0)` will return `Top/Hand`. Since `Top/Hand` is in listOfPossibleParents, `if` condition is true and the function returns `Top/Hand`. Let's assume `Top/Hand` is not in listOfPossibleParents. 

- If `getParentLayer("Top/Hand/Overlay-layer_1")` is called:
  - `node.srcNode` of `Overlay-layer_1`: `getParentLayer(Top/Hand)`
  - `node.srcNode` of `Top/Hand`: `Top`
  - `getParentLayer` of `Top/Hand`: `getParentLayer(Top)`
  - `node.srcNode` of `Top`: `""`
  - `getParentLayer` of `Top`: `""`

In this scenario, `parentNodePath = Top/Hand` —it's not empty— so the `else if` condition is true and function makes a recursive call with `getParentLayer("Top/Hand")`. Now, `parentNodePathTop = Top`, so again, the `else if` condition is true. amd the function makes another recursive call with `getParentLayer("Top")`. This time `parentNodePath = ""` because `Top` is the scene's root and doesn't act as a regular node with a parent. Therefore, the function enters the `else` block and returns `""`. 
Now, let's unwind the recursion: `getParentLayer("Top")` returned value `""` is passed back to the previous recursive call, so `getParentLayer("Top/Hand")` also returns `""`. This value is passed back to the initial call, so `getParentLayer("Top/Hand/Overlay-layer_1")` also returns `""`. As expected, "Top/Hand/Overlay-layer_1" has no parent among the listOfPossibleParents.

### 5. matchPivotToDrawingCenter(drawingLayerPath, currentFrame)
> **Parameters**  
> drawingLayer : drawing layer's path  
> currentFrame : current frame number
>  
> **Returns**  
> a list of two elements: drawing layer's pivot X and drawing layer's pivot Y

This function is used to match guide's pivot to the center of its artwork, here it's an ellipse. By doing so, we can skip the step of copy-pastying special each ellipse-joint guide, scale it and place it in the middle of the guide (as shown in [Perfect Arm Joints in Harmony 22](https://youtu.be/m_hs9519r2U?si=PfBNlgNWlrvHBBC-&t=98)) as a reference for guide's peg pivot point.

```javascript
function matchPivotToDrawingCenter(drawingLayerPath, cframe) {
	// match guide's pivot to the center of drawing (ellipse)
	// initialize bounding box corners
	var corners = [{},{}];
	// set art layer to 2 = index of lineArt layer (L)
	var at = 2;
	var shapeInfo = {drawing: {node: drawingLayerPath, frame: cframe}, art: at};
	var box = Drawing.query.getBox(shapeInfo);
		
	// populate corners
	corners[0].x = box.x0 /1875;		
	corners[0].y = box.y0 /1875;		// corners[0] = { "x": xValue, "y": yValue }
	corners[1].x = box.x1 /1875;
	corners[1].y = box.y1 /1875;

	// get the geometric center of the bounding box
	var btmL_OGL = Point2d(corners[0].x, corners[0].y);	
	var topR_OGL = Point2d(corners[1].x, corners[1].y);		
	var center_OGL = midPointAt(btmL_OGL, topR_OGL, 0.5);
		
	// we need to inverse the drawing pivot position from the center point:
	// Setting layer pivot on the current drawing while it is on "Apply Embedded Pivot on Drawing Layer" mode.
	var embeddedPivotOption = node.getTextAttr(drawingLayerPath, cframe, "useDrawingPivot");
	if (embeddedPivotOption === "Apply Embedded Pivot on Drawing Layer")
	{
		node.setTextAttr(drawingLayerPath, "pivot.x", 1, 0);
		node.setTextAttr(drawingLayerPath, "pivot.y", 1, 0);	
	}

	// match guide's pivot to guidePath boundinxBox's center
	node.setTextAttr(drawingLayerPath, "pivot.x", cframe, scene.fromOGLX(center_OGL.x));
	node.setTextAttr(drawingLayerPath, "pivot.y", cframe, scene.fromOGLY(center_OGL.y));
	
	// get guide's pivot
	var drawingLayerPivotX = node.getPivot(drawingLayerPath, cframe, "X").x;	
 	var drawingLayerPivotY = node.getPivot(drawingLayerPath, cframe, "Y").y;

	return [drawingLayerPivotX, drawingLayerPivotY];
}
```
### 5.1 Get artwork's center
The `corners` array stores the extreme points of the bounding box of a drawing node's artwork a chosen art layer:
* corners[0] = bottom-left corner of the bounding box (x1, y1)
* corners[1] = top-right corner of the bounding box (x0, y0)
* corners[2] = additional information (e.g. storing the center coordinates)
Then, these corners will be used to determine the bounding box's center.

![center](https://github.com/user-attachments/assets/4afaa3d5-192c-41ff-a459-32f5552fef83)

Note: to print `corners` in a readable format —instead of `[object Object]`, use `JSON.stringify()`.

### 5.2 Art layers
In TB Harmony, there are four art layers (Underlay, Colour-Art, Line-Art, Overlay) and each of them is identified by their index:
| Index  | Art Layer |
| ------------- | ------------- |
| 0  | Underlay  |
| 1  | Colour-Art  |
| 2  | Line-Art  |
| 3  | Overlay  |

Here, guide's artwork is on the Line-Art layer only, therefore `var at = 2`.

### 5.3 Aknowledgement
Despite the simple algorithm, translating it into code has been an interesting challenge. Luckily, analyzing [Yu Ueda's Set Layer Pivot At The Center Of Drawing script](https://github.com/yueda1984/ANM_Set_Layer_Pivots_At_Center_Of_Drawings) has been of great help and reference.

## Results
Here's the final arm rig structure:

![ris](https://github.com/user-attachments/assets/e5af4159-4358-4903-b2b4-9554e1eb0ead)

![animRig-ezgif com-reverse](https://github.com/user-attachments/assets/86db48f2-f514-4d63-bde8-912f2f81113e)
###### This gif might not work as expected, read this project online --> https://github.com/Iindenshield/TB_Harmony_CustomTools/wiki/armRig.js

## Further improvements
Refinement to create a complete and usable arm module:
* A separate script to automatically create the arm guides
* UI to easily managing guide drawings and rig building separately
* Hide arm_guides-G group after building the rig
* Group Hand, Lower_Arm and Upper_Arm under the arm-G group
* Create an **actual** arm rig (IK, FK, ...:))

:arrow_right_hook: script file, [here](https://github.com/Iindenshield/TB_Harmony_CustomTools/blob/main/src/IF_ArmRig.js)
