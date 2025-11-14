The set up for a full R32-D32 droid kit has 2 parts, the Blockly Code Editor and the actual hardware.

Here are some (hopefully) detailed explanations on how to set it up and some explanations on how things behind the scenes work.

# Setting Up the Hardware
## Parts of a full R32-D32 Droid Kit
* littleBits Star Wars Droid Kit shell.
* An ESP32 board, preferably the ESP-WROOM-32.
* A DHT11 Temperature & Humidity sensor.
* A light sensor (with a photoresistor connected to a controller that can do analog output).
* An ultrasonic sensor.
* 2 buttons.
* A 25-pcs WS2811 Light Strip.
* 2 180deg servos, one for its head and one for its front wheel.
* A DC motor driver + 1 littleBits droid DC motor.

## Wiring It Up

Blockly uses the ESP32 board’s GPIO pin numbers to control and read connected components. However, these mappings can be customized, which will be explained in [HardwareConstants under Setting Up Blockly](#HardwareConstants) later. If you prefer not to modify any Blockly configurations, the following shows the default wiring of the kit to the ESP32’s GPIO pins.

![pin layout](https://raw.githubusercontent.com/altaf-creator/droid-esp32-blockly/refs/heads/main/esp32%20droid%20pinout.png)

## Setting Up the ESP32 Board
### MicroPython Firmware
In order to make a droid kit compatible with this Blockly code editor, you will need ot flash the MicroPython firmware. The official documentation provides a very comprehensive instructions on how to do so.

[1. Getting started with MicroPython on the ESP32](https://docs.micropython.org/en/latest/esp32/tutorial/intro.html)
### Non-Built-in Libraries
After flashing the MicroPython firmware, you'll need to install some libraries required to drive some components of the kit.

This section will explain how to install the libraries using Thonny, an IDE that can easily let you connect to an ESP32 board and create a file in its filesystem.

1. [Download Thonny](https://thonny.org/)
2. Connect your ESP32 board to your computer. Make sure to use a USB cable that supports data transfer.
3. In the menu bar, open "Run", then select **"Configure interpreter..."**.
3. Select **"MicroPython (ESP32)"** for the section "Which kind of interpreter should Thonny use for running your code?"
4. Under "Details" > "Port or WebREPL", select the board tty, or just choose **"< Try to detect port automatically >"**
5. Press `RESET` on your board, and Thonny should be able to connect to the board via serial.
6. Press **New** on the toolbar to create a new file, or press `Ctrl-N` or `Cmd-N`.
7. Paste in the `micropython-hcsr04` library made by **rsc1975** to control the Ultrasonic sensor. The source code is stored in the root folder of this repository, or copy from the original source [here](https://github.com/rsc1975/micropython-hcsr04/blob/master/hcsr04.py).
8. Save the file by pressing the **Save** button on the toolbar, or by pressing `Ctrl-S` or `Cmd-S`.
10. You will be prompetd "Where to save to?". Select "MicroPython device".
11. In the root folder, save it as `micropython-hcsr04.py` (must be exact).
12. Press **New** on the toolbar to create a new file, or press `Ctrl-N` or `Cmd-N`.
7. Paste in the `DCMotor` library to control the DCMotor made by **Random Nerd Tutorials**. The source code is stored in the root folder of this repository, or copy from the original source [here](https://github.com/RuiSantosdotme/Random-Nerd-Tutorials/blob/master/Projects/ESP-MicroPython/dcmotor.py).
8. Save the file by pressing the **Save** button on the toolbar, or by pressing `Ctrl-S` or `Cmd-S`.
10. You will be prompetd "Where to save to?". Select "MicroPython device".
11. In the root folder, save it as `dcmotor.py` (must be exact).
12. All libraries are installed!

> [!NOTE]
> Try pressing `Ctrl-C` or `Cmd-C` if Thonny says the device is busy. This will end the current running program, and allows Thonny to interact with the REPL.

# Setting Up Blockly
An instance of this R32-D32 droid Blockly Code Editor instance thingy is already hosted in this repository's GitHub pages, [https://altaf-creator.github.io/droid-esp32-blockly/](https://altaf-creator.github.io/droid-esp32-blockly/).

However, if you prefer to host it yourself...

## Cloning
## HardwareConstants
## Running a Development Server
## Building Blockly for Production