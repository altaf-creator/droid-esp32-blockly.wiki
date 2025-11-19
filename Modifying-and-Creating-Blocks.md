All blocks in Blockly has three main parts: the toolbox categorisation, the block definition, and the code generation.

# Blocks Toolbox
All the blocks the user see in the workspace's toolbox are defined and configured in the file [`src/toolbox.js`](https://github.com/altaf-creator/droid-esp32-blockly/blob/main/src/toolbox.js). This file lists, defines, and arranges all the blocks, categories, labels, and buttons of the toolbox in the workspace. 

The file contains an exported JavaScript dictionary object constant called `toolbox` in a JSON-like syntax to represent those definitions. The blocks and categories would appear in the same order of the definition in the file.

For more detail, you should read the [official documentation](https://developers.google.com/blockly/guides/configure/web/toolboxes/toolbox). Here's a quick overview on how to edit this file to modify your own toolbox.

## Category Toolbox
This is the default mode of toolbox in this code editor, and is defined by assigning toolbox constant with an object literal with a `kind` property of `'categoryToolbox'`.

```js
export const toolbox = {
	kind: 'categoryToolbox',
	contents: [
		// categories here...
	]
}
```

You might also notice that there is the contents property. This property stores all of the categories in the toolbox.

## Contents/Categories
To define a category, create a new object literal with a kind of `'category'`.

```js
		{
			kind: 'category',
			name: 'Name of Category',
			categorystyle: 'name_of_category_style',
			contents: [
				// blocks here...
			],
		}
```

| property | explanation |
| --- | --- |
| `kind` | the kind of the object in the toolbox pane. should be `'category'` if you want to define a category. |
| `name` | name of category. |
| `categorystyle` | style of category. kind of like a class in css. check out the [official documentation on how to style a category](#). |
| `contents` | the contents of the category. usually includes block object literals or labels and buttons. |

## Contents/Blocks
### Defining a block
To define a block, create a new object literal under a category's contents property with a kind property of `'block'`.

```js
				{
					kind: 'block',
					type: 'block_identifier',
				},

```

| property | explanation |
| --- | --- |
| `kind` | the kind of object in the category. should be `'block'` since you want to define a block |
| `type` | the identifier of the block. must be unique. will be used in [Block Definition](#block-definition) |

### Inputs
> [!NOTE]
> This section only covers a portion of Blockly's capabilities related to preset blocks, focusing on the features that has been used thus far by this code editor. However, you can extend the R32-D32 Blockly Code Editor's functionality using other methods not explained here. For a more detailed explanation, refer to the [official documentation](https://developers.google.com/blockly/guides/configure/web/toolboxes/preset). They have a better explanation.

![block with input, a print block with the input of a string block](https://i.imgur.com/tj1CMfY.png)

A block might need an input such as a field or another block. To do so, add a new property in the block object literal, called `inputs`.

```js
				{
					kind: 'block',
					type: 'block_identifier',
					inputs: {
						INPUT_IDENTIFIER: {
							shadow: {
								type: 'block_identifier_2',
								fields: {
									INPUT_IDENTIFIER_OF_BLOCK_IDENTIFIER_2: 10,
								},
							},
						},
					},
				},
```

| property | explanation |
| --- | --- |
| `inputs` | a property that can store multiple properties containing object literals |

Each input in a block requires an identifier, and it is done so by naming the property to its identifier. A usual convention is to make it fully capital. In the example above, the block only has one input, with an identifier of `INPUT_IDENTIFIER`.

| property | explanation |
| --- | --- |
| `shadow` | an input can include shadow blocks, which basically are placeholder child blocks to be inputted to this block. |

The shadow block is a child of the defined block. It can be replaced by another block if placed by the user, but it's already functional. This shadow block contains an object literal, with the following properties:

| property | explanation |
| --- | --- |
| `type` | the block identifier of the shadow block. the block in this property should be a block that can output a value to be inputted to its parent block, the block you're defining |
| `fields` | usually, input blocks has fields that can be modified. Fields are different, but are similar to inputs, but it does not require a shadow block or any block. Do read the official documentation. |

It's better understood with an example. Here's an example. Do note that you still can't fully define a block just by defining it's toolbox configuration.

![block example](https://i.imgur.com/9cFui31.png)

```js
				{
					kind: 'block',
					type: 'movement_main_forward',
					inputs: {
						NUM: {
							shadow: {
								type: 'math_number',
								fields: {
									NUM: 10,
								},
							},
						},
						SPEED: {
							shadow: {
								type: 'math_range_100', // a custom block
								fields: {
									NUM: 50,
								},
							},
						},
					},
				},

```
> [!NOTE]
> Do read the [official documentation](https://developers.google.com/blockly/guides/configure/web/toolboxes/preset). They have a better explanation.

Alright. Next step, editing the actual [Block Definition](#block-definition).

## Buttons and Labels
Check out the [official documentation](https://developers.google.com/blockly/guides/configure/web/toolboxes/buttons).

# Block Definition
However, toolbox.js only defines where the blocks are located and how to organise them. Each blocks needs more specific instructions to define its appearance and its function.

The block definitions are usually located in different files categorised by its category. For example, blocks for controlling the R32-D32 Droid's lights are defined in `src/blocks/lights.js`.

To create a new block, you can create a new file to define them, preferably under the `src/blocks/` directory.

## Defining a New Block
There are some ways to do it via JavaScript, and this is how I do it in the R32-D32 Droid Blockly Code Editor.

For each block defined in the desired category in `src/toolbox.js`, create a new variable containing an object literal to define their properties. A basic block definition would be this:

```js
const customBlock = {
	type: 'block_identifier', // remember this?
	message0: 'do stuff',
	style: 'math_blocks',
	colour: 120,
}
```

| property | explanation |
| --- | --- |
| `type` | the identifier of the block. this will be used everywhere when referring to this specific block, hence it must be consistent and unique. |
| `messageX` | the text shown on the block. |
| `style` | the style of the block. again, like a class in css. do read the official documentation. |
| `colour` | the colour of the block. overrides `style` i think |

## Connections
A block needs to know on how should it connect to other blocks, and can be done so by adding either the `previousStatement` property, `nextStatement` property, or both with a value of `null`.

```js
const customBlock = {
	type: 'block_identifier', // remember this?
	message0: 'do stuff',
	style: 'math_blocks',
	colour: 120,
	previousStatement: null,
	nextStatement: null,
}
```

| property | explanation |
| --- | --- |
| `previousStatement` | adds a concave "notch" on top of the block, so that this block can be stacked vertically below another block. |
| `nextStatement` | adds a convex "tab" on the bottom of the block, so that other blocks can be stacked vertically below this block. |

If you don't want any one of the "notches", remove the property entirely. 

Usually, blocks representing method statements has both statements, indicating that this method can be stacked. For example:

```js
// src/blocks/motor.js

//...
const turnOffMotor = {
	type: 'movement_stop_move',
	message0: 'turn off motor',
	previousStatement: null,
	nextStatement: null,
	colour: 4,
	tooltip: '',
	helpUrl: '',
};
//...
```
will result in ...  
![turn off motor block](https://i.imgur.com/ZI0qsW6.png)

Another example would be a loop break. In most programming langauges, any statement written after a loop break would not be run. Hence, it's better not to have a `nextStatement` "tab" below the block.

```js
{
// ...
	previousStatement: null,
	// no nextStatement property here.
// ...
}
```

![break loop](https://i.imgur.com/3Ns5bGq.png)

### Outputs

Another type of blocks are blocks that can be inputted into another blocks. Let's call it output blocks. For example,  
![temperature output block](https://i.imgur.com/IDoikiS.png)

To create such blocks, add an `output` property with a value of a String containing it's data type name. A common output data type is `'Number'`.

```js
// src/blocks/sensors.js

// ...
const temp = {
	type: 'sensors_temperature',
	message0: 'read temperature in Celcius',
	colour: 190,
	tooltip: '',
	helpUrl: '',
	output: 'Number',
};
// ...
```

## Inputs
### Parameters

### Loop Blocks

## Exporting Blockly BlockDefinitions

Then, export a variable called `blocks` that contains Blockly's BlockDefinitions. A detailed instructions will be explained [here].

## Including in index.js

Then, include your file by editing `src/index.js`, and by doing the following:

At the start of the `src/index.js` file, add:
```js
import * as CustomBlocks from './blocks/custom'; // custom name and your file name (without the .js extension)
```
This line will include the exported variables from your newly written file.

Then, run this function from Blockly:
```js
Blockly.common.defineBlocks(CustomBlocks.blocks);
```
This function tells Blockly to define the blocks that you've defined in the exported blocks variable under CustomBlocks (hence, under `src/blocks/custom.js`).

You're done!

# Code Generation
The file located to generate MicroPython code is located at [`src/generators/micropython.js`]().

## Reserved Keywords

## Initialisation (Library Imports + Method Definitions)
<details>
<summary>Default libraries imported</summary>

Built-in MicroPython Libraries:
```
machine
time
esp32
network
dht
neopixel
```

Additional Libraries (not built-in):
```
dcmotor
hcsr04
```
</details>

## Blocks Code Generation Definition

---

# Existing Blocks
These are some documentation about each blocks, categorised by its block definiton file under `src/blocks/`

## python.js
### Default Blocks Extensions

### Debugging

### Time

## lights.js

## sensors.js

## motor.js