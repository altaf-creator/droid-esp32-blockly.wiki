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
| `categorystyle` | style of category. kind of like a class in css. check out the [official documentation on how to style a category](#). |
| `contents` | the contents of the category. usually includes block object literals or labels and buttons. |

### Inputs

## Buttons and Labels

# Block Definition
However, toolbox.js only defines where the blocks are located and how to organise them. Each blocks needs a more specific definition on its appearance and its function.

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