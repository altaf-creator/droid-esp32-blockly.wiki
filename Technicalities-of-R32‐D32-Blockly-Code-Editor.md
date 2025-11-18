![blockly_to_esp32_diagram](https://raw.githubusercontent.com/altaf-creator/droid-esp32-blockly/refs/heads/main/blockly_to_esp32.svg)

# Google's Blockly Overview
This project is based on [Google's, now RaspberryPiFoundation's Blockly project](https://github.com/RaspberryPiFoundation/blockly). Therefore, it's quite important for me to explain briefly how Blockly works by default and here.

## Blocks Workspace
The workspace is the main and most important part of Blockly, and hence the R32‐D32 Blockly Code Editor. It contains the blocks for the user to write their program.

A more detailed explanation on how to create and modify blocks is explained [here](https://github.com/altaf-creator/droid-esp32-blockly/wiki/Modifying-and-Creating-Blocks).

## Code Generation
From the [the official docs](https://developers.google.com/blockly/guides/create-custom-blocks/code-generation/overview),
> Code generation is the process of turning the blocks on a workspace into a string of code that can be executed.  
>
> Code generation is extremely important, because it is what allows your blocks to actually do things, [...]
>
> You can't "run" blocks directly. Instead you generate code strings, and then execute those.


Hence, each block represents a part of a code or a code string, and all blocks will result in a complete program.

For this port of Blockly, the R32-D32 Blockly Code Editor generates MicroPython code. Taken from the original website, MicroPython is is a lean and efficient implementation of the Python 3 programming language that includes a small subset of the Python standard library and is optimised to run on microcontrollers and in constrained environments.

This generated code is what will be sent to the ESP32 in the R32-D32 Droid Kit, and again, what will be executed by the ESP32.

A more detailed explanation on code generation works and how to expand it is explained [here](https://github.com/altaf-creator/droid-esp32-blockly/wiki/Modifying-and-Creating-Blocks#code-generation).

# Custom Systems
These are some additional system that I added on top of Blockly to make it work with the R32-D32 Droid Kit.

## Flashing Generated Code to ESP32
The R32‐D32 Blockly Code Editor uses USB Serial to write it's code to the kit by using the WebSerial API. The code editor connects to the ESP32's MicroPython REPL, aborts the current running program by sending `Ctrl-C` twice, then writes the [generated code](#code-generation) by executing MicroPython's built-in `os.write()` method to the `main.py` file that will be automatically run on boot. Finally, the ESP32 will be rebooted to run the `main.py` file by running yet another MicroPython's built-in `machine.reset()` method.

## Miscellaneous Systems
* hardware constants
* example loading