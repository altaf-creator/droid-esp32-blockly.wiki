All blocks in Blockly has three main parts: the toolbox categorisation, the block definition, and the code generation.

# Blocks Toolbox
All the blocks the user see in the workspace's toolbox are defined and configured in the file [`src/toolbox.js`](https://github.com/altaf-creator/droid-esp32-blockly/blob/main/src/toolbox.js). This file lists, defines, and arranges all the blocks, categories, labels, and buttons of the toolbox in the workspace. 

The file contains a JavaScript dictionary object in a JSON-like syntax to represent those definitions. The blocks and categories would appear in the same order of the definition in the file.

For more detail, you should read the [official documentation](https://developers.google.com/blockly/guides/configure/web/toolboxes/toolbox). Here's a quick overview on how to edit this file to modify your own toolbox.

# Block Definiton


# Code Generation
<details>
<summary>Libraries imported</summary>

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