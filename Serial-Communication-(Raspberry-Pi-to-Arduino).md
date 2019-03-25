# Serial Communication

## Why Serial Communication

Since we were having trouble getting the I2C pins on the Raspberry Pi to work, we decided that we will communicate with the Arduino board to control the movement of the robot.

The Raspberry Pi is now in charge of the logic and vision of the robot.

## How does Serial Communication work?

![serial communication](https://cdn.sparkfun.com/assets/2/5/c/4/5/50e1ce8bce395fb62b000000.png)

TX means Transmitting Signal
RX means Receiving Signal

> Important: Notice how the the Transmitting signal is connected to the other devices Reviving signal. 

Since we only need to communicate one way, we actually only need one wire for the connection. The Raspberry Pi will have the wire connected to the transmitting pin (TX) and the Arduino will have the wire connected to the receiving end (RX).

This is different to how I2C works since I2C requires 2 pins for data transmitting. One cable is in charge of the clock speed (this tells the microcontroller the speed to read the bits in the cable.)

## Why does Serial not need a Clock wire?

Serial requires that you set up a clock speed in the program. In the Arduino the clock is started in the hardware when you run the following code

```
Serial.begin(9600);
```

Instead of a cable regulating the clock speed, its done from the hardware of the micro controller.

## Arduino (Receiver) 

When serial data is transmitted to the Arduino it gets stored in the Serial buffer. For example if I send the string "Hello" to the Arduino from the Raspberry Pi, it will store the bytes "Hello" into the buffer of the Arduino.

You can use the following code to check if the Serial buffer has bytes in it.

```
Serial.available() // Returns the number of bytes contained the buffer.
```

Then you can read the contents of the buffer with the following code:

```
Serial.readStringUntil(char)
```

This will read the string (return it) until a terminator is found. This is how we can send commands from the Raspberry Pi to the Arduino.

## Arduino Code Reference

https://www.arduino.cc/reference/en/language/functions/communication/serial/

## Commands

Here are the following commands that the Arduino can recieve. All commands must end with a ``;``. Then follow by the parameters with a ``;`` at the end.

| Command | Parameters | Examples
| ------ | ------ | --------|
| movehead; | head position | movehead; 50;
| movedistance | speed, direction (F/B), distance (feet) | movedistance; 50; F; 10;
| tightturn | degree | tightturn; 90; | 
