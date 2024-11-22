## How it works
###### DISCLAIMER: I won't explain the process of building an arm.

1. Create three drawing layers: Upper_Arm-guide, Lower_Arm-guide and Hand-guide. Group them under arm_guides-G
2. On each layer, create an ellipses and place it to mark the corresponding joint position (e.g. Lower_Arm-guide's ellipses represents the elbow joint)
3. Draw the arm following the guides (useful tutorial by Fabio Gioffre: [Perfect Arm Joints in Harmony 22](https://www.youtube.com/watch?v=m_hs9519r2U)) and store each part on separate drawing layers: Upper_Arm, Lower_Arm and Hand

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
4. Rename sublayers accordingly to their parent drawing layer

## Code analysis
### makeList()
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

### getAllDescendants()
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


## Further improvements
Refinement to create a complete and usable arm module:
* A separate script to automatically create the arm guides
* UI to easily managing guide drawings and rig building separately
* Hide arm_guides-G group after building the rig
* Group Hand, Lower_Arm and Upper_Arm under the arm-G group
