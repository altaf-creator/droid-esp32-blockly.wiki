# Google's Blockly Overview
## Blocks Workspace
The workspace is the main and most important part of Blockly, and hence the R32‐D32 Blockly Code Editor. It contains the blocks for the user to write their program.

A more detailed explanation on how to create and modify blocks is explained [here]().

## Code Generation
Blockly uses the blocks the user placed in the workspace to dynamically generate a full code.

Each block represents a part of a complete code.

For this port of Blockly, the R32-D32 Droid Blockly Code Editor generates MicroPython code. Taken from the original website, MicroPython is is a lean and efficient implementation of the Python 3 programming language that includes a small subset of the Python standard library and is optimised to run on microcontrollers and in constrained environments.

A more detailed explanation on code generation works and how to expand it is explained here.

# Specialised Expaned Systems
## Flashing Generated Code to ESP32
## Miscellaneous Systems
* hardware constants
* example loading