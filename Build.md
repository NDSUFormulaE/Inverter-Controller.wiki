# Building and Flashing using Arduino IDE `(simpler)`
If you installed the `TimeLib` library in the Arduino IDE you should be able to build the project without any issues.

Open the `InverterApp.ino` file in `Arduino IDE` and connect the Arduino board to your computer using the USB port.

- **This is the main Arduino project file (think main.c in c programs). It must have the same name as the containing folder**

Under `Tools` -> `Board` select the Arduino board to program (in our case `Arduino Mega or Mega 2560`).

Under `Tools` -> `Port` select the port for your Arduino.
  - This menu will show all available serial ports, select the one with the Arduino name next to the port name.

Click the arrow shaped `Upload` button which will `build` and `flash` your board.

## Monitoring Serial Output
Under `Tools`, select the `Serial Monitor` and change the baud rate in the lower right hand corner to `115200` to see any data being printed from the unit over the serial console.
 
# Building and Flashing using VSCode `(recommended)`
Open `vscode` and select `File` -> `Open Folder` to open the `Inverter-Controller` folder. 

Trust all files inside the folder.

Click the `Extensions` icon on the left sidebar (the bottom icon) and search `Arduino`. Install the Microsoft Arduino package which will allow you to build Arduino projects inside of `vscode`.

Hitting the `F1` key will open the `Command Palate` in `vscode`. All `Arduino` actions inside the command palate begin with `Arduino: `.
  - Ignore the `Arduino CLI: ` Actions

1. Run the `Arduino: Board Manager` Command and install the `Arduino AVR Boards` package

2. Run the `Arduino: Change Board Type` Command and select the board you are using, we will pick `Arduino Mega or Mega 2560`.

3. Run the `Arduino: Select Serial Port` Command and select the port of your connected arduino.

4. Run the `Arduino: Change Baud Rate` Command and set it to `115200`.

5. Run the `Arduino: Upload` Command and flash the arduino.

6. Run the `Arduino: Open Serial Monitor` Command to monitor the serial output.

Steps `1-4` are setup commands and should only need to be run once. Afterwords you can just upload and open the serial monitor.
  - **Note: depending on the serial devices connected you may have to change the serial port at a later date.**




