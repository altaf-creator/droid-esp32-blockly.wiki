# How to Use
Coding your R32-D32 Droid Kit is easy! Here's a detailed step-by-step instruction:
1. Connect the ESP32 board of the kit to your computer.
2. Open an instance of the R32-D32 Droid Blockly Code Editor such as [https://altaf-creator.github.io/droid-esp32-blockly](https://altaf-creator.github.io/droid-esp32-blockly). **This default instance should work with any droids.**
> [!WARNING]  
> The web browser you're using needs to support WebSerial (eg. Chromium-based browsers). Firefox, Safari, and others wouldn't work unfortunately. :(
3. Create some code with a Scratch-like interface.
4. Flash your code to your R32-D32 Droid Kit by pressing the big green flash button.
5. Choose the the USB serial port of the ESP32 board in the R32-D32 Droid Kit.
6. Your code is flashed!

# How it Works
TODO :) Look at [index.js and a Quick Overview of Blockly](https://github.com/altaf-creator/droid-esp32-blockly/wiki/index.js-and-a-Quick-Overview-of-Blockly)
* uses blockly to generate mpy code
* uses web serial to flash the code to main.py in the ESP32