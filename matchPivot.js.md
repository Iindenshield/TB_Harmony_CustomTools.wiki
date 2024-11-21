![IF_MatchPivot_example](https://github.com/user-attachments/assets/05790810-ec3a-4edf-8e39-619c23b20e8e)

## Implementation
The algorithm is simple:
1. Get target(s) and source layer from the list of selected layers using `selection.selectedNodes()`. Source layer will always be at the end of the list (`index = list_lenght-1`)
2. Loop over each target layer and match its pivot to the source pivot. Note: `currentTarget` contains the [layer's path](#node)

## Code analysis

### scene.beginUndoRedoAccum(), scene.endUndoRedoAccum()
These functions group multiple actions within a script into a single operation. Therefore, after running the script, the user can undo/redo the entire batch of changes with a single undo/redo command, rather than undoing/redoing each operation individually.

###### source: https://docs.toonboom.com/help/harmony-20/scripting/script/classscene.html#afe794b757a6d36416136083f483ec40a

### node
Nodes can have identical names, so, they're identified by their full path. The full path is `Top/FirstParentGroup/.../nParentGroup/NodeName` and it always starts with the root group name, **Top**.

###### source: https://docs.toonboom.com/help/harmony-20/scripting/script/classnode.html#details

#### node.type()
Returns the node type. Node types available in TB Harmony: `"READ", "DRAWING", "PEG", "CAMERA", "EFFECT", "COMPOSITE", "SOUND", "GROUP", "XSHEET", "MASTER CONTROLLER", "CUTTER", "TEXT", "PATH"`

###### source: https://docs.toonboom.com/help/harmony-20/scripting/script/classnode.html#ab998a4813d17ec712b20bd721afafa49

#### node.getPivot(), node.setTextAttr()
These functions get the source's pivot (`node.getPivot()`) and change the value of target(s)' pivot (`node.setTextAttr()`). You can manually get source's x and y pivot coords values from the Pivot tab of the source node's Layer Properties panel (**shift + E**) and copy them to the target(s) Pivot tab.

![image](https://github.com/user-attachments/assets/38049bfc-9b09-4c71-a023-371f6e78f529)

However, `node.getPivot()` returned values might not exactly match source's Pivot tab values due to differences in local and global space.

`Source pivot X coord: -15.72912890761056`

`Source pivot Y coord: 3.472213886889751`

Therefore, the new pivot's position will be the same but `node.getPivot()` returned values (`Point3d` object, which contains the `X`, `Y`, and `Z` coordinates) and Pivot tab's values will be different. 

###### source: https://docs.toonboom.com/help/harmony-20/scripting/script/classnode.html#aad2f580ae40fe9575f9872f680648e19, https://docs.toonboom.com/help/harmony-20/scripting/script/classnode.html#ad5c707905cb2f1ab1cc4344013f97189

### MessageLog.trace()
It prints the message to the Message Log window (**Windows > Message Log**).

###### source: https://docs.toonboom.com/help/harmony-20/scripting/script/classMessageLog.html

### && operator
Here (line 37), Logical AND is used to exclude specific types (not `PEG` **and** not `READ`) because it's false if not all conditions are true.

### ===, == operators
== compares the value of the variables `0 == false is true;  0 == null is false`

=== compares the type and value of the variables `0 === false is false;  0 === 0 is true`


## Further improvements
Harmony treats selections of different node types inconsistently. Therefore, it might reorder selected nodes based on type rather than respecting selection order. My goal is to find a workaround and being able to implement a `matchTransform` tool similar to Autodesk Maya's.

:arrow_right_hook: script file, [here](https://github.com/Iindenshield/TB_Harmony_CustomTools/blob/main/src/IF_MatchPivot.js)


```javascript
// By Iolanda Filipponi https://www.linkedin.com/in/iolandafilipponi/
// click target (s) first, source later

function matchPivot() {
	
	scene.beginUndoRedoAccum("matchPivot");

	var currentFrame = frame.current();
	
	// get the list of selected layers
	listOfSelectedLayers = selection.selectedNodes()
	// number of selected layers
	var n = listOfSelectedLayers.length;

	if (n < 2) {
		MessageLog.trace("Error: At least two selected elements expected. Select the target (s) first, then the source.");
		scene.endUndoRedoAccum();
		return;
	} 

	// get source
	var source = listOfSelectedLayers[n - 1];
	if(node.type(source) !== "PEG" && node.type(source) !== "READ") {
		MessageLog.trace("Error: Source layer's type must be drawing or peg.");
		scene.endUndoRedoAccum();
		return;
	}
	// get source's pivot coordinates
	var sourcePivotX = node.getPivot(source, currentFrame, "X").x;	
      	var sourcePivotY = node.getPivot(source, currentFrame, "Y").y;

	// list of targets
	var targets = listOfSelectedLayers.slice(0, n-1);
	
	for (i = 0; i < n-1; ++i) {
		var currentTarget = targets[i]
		if(node.type(currentTarget) !== "PEG" && node.type(currentTarget) !== "READ") {
			MessageLog.trace("Error: Target layer (s) type must be drawing or peg.");
			scene.endUndoRedoAccum();
			return;
		}
		node.setTextAttr(currentTarget, "PIVOT.X", currentFrame, sourcePivotX);
		node.setTextAttr(currentTarget, "PIVOT.Y", currentFrame, sourcePivotY);
	}

	MessageLog.trace("Message: MatchPivot script executed successfully! Source: " + source);

	scene.endUndoRedoAccum();
	
}
```