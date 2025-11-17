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

All the imported libraries used and hence required by this code editor is listed [here](https://github.com/altaf-creator/droid-esp32-blockly/wiki/Modifying-and-Creating-Blocks#code-generation:~:text=Built,hcsr04).

The non-built-in libraries required are:
* [`dcMotor.py` by **Random Nerd Tutorials**](https://github.com/RuiSantosdotme/Random-Nerd-Tutorials/blob/master/Projects/ESP-MicroPython/dcmotor.py)
* [`micropython-hcsr04` by **rsc1975**](https://github.com/rsc1975/micropython-hcsr04/blob/master/hcsr04.py)

This section will explain how to install those libraries using Thonny, an IDE that can easily let you connect to an ESP32 board and create a file in its filesystem.

#### Installing and Initialising Thonny
1. [Download Thonny](https://thonny.org/)
2. Connect your ESP32 board to your computer. Make sure to use a USB cable that supports data transfer.
3. In the menu bar, open "Run", then select **"Configure interpreter..."**.
3. Select **"MicroPython (ESP32)"** for the section "Which kind of interpreter should Thonny use for running your code?"
4. Under "Details" > "Port or WebREPL", select the board tty, or just choose **"< Try to detect port automatically >"**
5. Press `RESET` on your board, and Thonny should be able to connect to the board via serial.

#### Installing [`micropython-hcsr04` by **rsc1975**](https://github.com/rsc1975/micropython-hcsr04/blob/master/hcsr04.py)
6. Press **New** on the toolbar to create a new file, or press `Ctrl-N` or `Cmd-N`.
7. Paste in the `micropython-hcsr04` library made by **rsc1975** to control the Ultrasonic sensor. The source code is stored in the root folder of this repository, or copy from the original source [here](https://github.com/rsc1975/micropython-hcsr04/blob/master/hcsr04.py).
8. Save the file by pressing the **Save** button on the toolbar, or by pressing `Ctrl-S` or `Cmd-S`.
10. You will be prompetd "Where to save to?". Select "MicroPython device".
11. In the root folder, save it as `micropython-hcsr04.py` (must be exact).

#### Installing [`dcMotor.py` by **Random Nerd Tutorials**](https://github.com/RuiSantosdotme/Random-Nerd-Tutorials/blob/master/Projects/ESP-MicroPython/dcmotor.py)
12. Press **New** on the toolbar to create a new file, or press `Ctrl-N` or `Cmd-N`.
7. Paste in the `DCMotor` library to control the DCMotor made by **Random Nerd Tutorials**. The source code is stored in the root folder of this repository, or copy from the original source [here](https://github.com/RuiSantosdotme/Random-Nerd-Tutorials/blob/master/Projects/ESP-MicroPython/dcmotor.py).
8. Save the file by pressing the **Save** button on the toolbar, or by pressing `Ctrl-S` or `Cmd-S`.
10. You will be prompetd "Where to save to?". Select "MicroPython device".
11. In the root folder, save it as `dcmotor.py` (must be exact).
12. All libraries are installed!

> [!NOTE]
> Try pressing `Ctrl-C` or `Cmd-C` if Thonny says the device is busy. This will end the current running program, and allows Thonny to interact with the REPL.

# Setting Up Blockly
You should be able to control any R32-D32 droid using the default instance hosted on this repo's GitHub Pages, [https://altaf-creator.github.io/droid-esp32-blockly/](https://altaf-creator.github.io/droid-esp32-blockly/).

However, if you prefer to host it yourself or to customise it...

## Cloning
Make sure you have `npm` and `git` installed.

```
git clone https://github.com/altaf-creator/droid-esp32-blockly.git
cd droid-esp32-blockly.git
```

You've got the project! Pretty simple.

## HardwareConstants

The R32-D32 Droid Blockly Code Editor (more specifically, its MicroPython code generator) relies on Pin numbers to control and read its components. This means that the R32-D32 Droid Blockly Code Editor by default might not work if the droid ESP32 is wired differently. You are able to change the pin configuration of the components by editing **HardwareConstants**.

HardwareConstants is stored under `src/hardwareConstants.js`. There should be ample explanation about each constants.

<details>
<summary>The default configuration of `src/hardwareConstants.js` is the following:</summary>

```js
//// --- outputs --- ////
// The GPIO pin (output) for the WS2811 light strip. 
export const PINOUT_LIGHTS = 16
// The built-in on-board LED on ESP WROOM 32.
export const PINOUT_ON_BOARD_LED = 2
// The GPIO pin (output, PWM) for the head servo.
export const PINOUT_HEAD_SERVO = 0
// The GPIO pin (output, PWM) for the front wheel servo.
export const PINOUT_FRONT_SERVO = 4
// The GPIO pin (output) for the motor driver's Input pin 1
// that controls the direction of the wheel. Backwards if HIGH.
export const PINOUT_DCMOTOR_PIN1 = 17
// The GPIO pin (output) for the motor driver's Input pin 2
// that controls the direction of the wheel. Forwards if HIGH.
export const PINOUT_DCMOTOR_PIN2 = 18
// The GPIO pin (output, PWM) for the DC motor driver enabler.
// This pin is for speed control, and enabling or 
// disabling of the motor itself.
export const PINOUT_DCMOTOR_ENABLE = 19
// The GPIO pin (input, ANALOG) for the TRIGGER PIN of the ultrasonic sensor.
export const PINOUT_ULTRASONIC_TRIG = 25

//// --- inputs --- ////
// The GPIO pin (input) for the temperature and humidity sensor.
export const PININ_DHT = 35
// The GPIO pin (input, ANALOG) for the photoresistive light sensor.
export const PININ_PHOTORESISTOR = 34
// The GPIO pin (input, ANALOG) for the ECHO PIN of the ultrasonic sensor.
export const PININ_ULTRASONIC_ECHO = 26
// The GPIO pin (input) for the A Button.
export const PININ_BTN_A = 32
// The GPIO pin (input) for the B Button.
export const PININ_BTN_B = 33

//// --- hardware constants --- ////
// The 0deg PWM duty cycle for the servo. Might differ per servo.
export const HARDWARE_SERVO_MINDUTY = 34
// The 180deg PWM duty cycle for the servo. Might differ per servo.
export const HARDWARE_SERVO_MAXDUTY = 136
// By default, Pin.duty does not block. Hence, the 
// project adds a time.sleep after Pin.duty to have 
// some blocking to ensure the servo turns fully. 
// This line defines how long the blocking time is.
export const HARDWARE_SERVO_BLOCKING_TIME = .5
```
<details>

## Running a Development Server
If you want to test out the R32-D32 Droid Blockly Code Editor instance locally, you can run `npm run start` to run the development server. (copied from Google/RaspberryPiFoundation's default sample README.md) This mode generates source maps and ingests the source maps created by Blockly, so that you can debug using unminified code.

## Building Blockly for Production
(also copied from Google/RaspberryPiFoundation's default sample README.md)
To deploy your app so that others can use it, run npm run build to run a production build. This will bundle your code and minify it to reduce its size. You can then host the contents of the dist directory on a web server of your choosing.

(no longer copied)

Running this instance on GitHub pages is pretty simple, and it is what this default instance is using.