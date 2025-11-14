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
After flashing the MicroPython firmware,
* micropython-hcsr04
* DCMotor

# Setting Up Blockly
An instance of this R32-D32 droid Blockly Code Editor instance thingy is already hosted in this repository's GitHub pages, [https://altaf-creator.github.io/droid-esp32-blockly/](https://altaf-creator.github.io/droid-esp32-blockly/).

However, if you prefer to host it yourself...

## Cloning
## HardwareConstants
## Running a Development Server
## Building Blockly for Production