# BT Full Duplex Communication Projects

A collection of minimal Arduino sketches showcasing Bluetooth serial communication patterns between two devices. Each example uses the built-in `SoftwareSerial` library to connect to an HC-05/HC-06 style Bluetooth module and focuses on a specific interaction pattern.

## Repository Structure

| Folder | Sketch | Description |
| --- | --- | --- |
| `Joystick_usage_sender/` | `Joystick_usage_sender.ino` | Demonstrates sending a single-character command when a hardware input (joystick button) is pressed. |
| `duplex_chat_room/` | `duplex_chat_room.ino` | Illustrates a simple bidirectional chat bridge between a computer serial monitor and a Bluetooth peer. |

## Hardware Requirements

- Arduino board (e.g., Uno, Nano)
- HC-05 / HC-06 Bluetooth module (or compatible)
- USB cable for programming and Serial Monitor access
- (For `Joystick_usage_sender`) Momentary push button or joystick module with button output
- Jumper wires for wiring connections

## Common Wiring

| Bluetooth Module | Arduino Pin |
| --- | --- |
| TXD | D10 (software RX) |
| RXD | D11 (software TX) |
| VCC | 5V |
| GND | GND |

> **Note:** If your Bluetooth module expects 3.3 V logic on RXD, add a voltage divider or logic-level shifter between Arduino D11 and the module.

## Sketch Details

### Joystick Button Command

- Uses pin **D9** as an `INPUT_PULLUP` button input and software serial on pins **D10/D11** to transmit.
- When the button is pressed, the sketch sends the character `'1'` over Bluetooth and prints a debug line to the hardware Serial Monitor @Joystick_usage_sender/Joystick_usage_sender.ino#4-24.
- Includes a short debounce delay and a one-second loop delay to keep transmissions manageable.

### Duplex Chat Room

- Initializes a Bluetooth serial link alongside the hardware serial port @duplex_chat_room/duplex_chat_room.ino#1-19.
- On startup, sends `"hello slave"` once, then mirrors any Serial Monitor input to the Bluetooth peer and echoes received Bluetooth messages back to the monitor.
- Useful as a baseline for full-duplex communication or debugging module connections.

## Getting Started

1. **Install Arduino IDE:** Ensure you have the latest Arduino IDE installed.
2. **Connect Hardware:** Wire the Arduino to the Bluetooth module following the table above. Attach the joystick/button if using the `Joystick_usage` example.
3. **Select Sketch:** Open the desired `.ino` file from this repository in the Arduino IDE.
4. **Configure Board & Port:** Choose your board type and COM port under `Tools`.
5. **Upload:** Press **Upload** to flash the sketch.
6. **Monitor:** Open the Serial Monitor at 9600 baud to observe debugging output or to participate in the chat example.

## Tips & Extensions

- Adjust `delay()` values for faster response if your application requires it.
- Replace the button logic with analog joystick readings to send richer control messages.
- Expand the chat sketch to parse structured commands or relay data to other peripherals.

## License

This repository is provided as-is for educational purposes. Adapt and extend freely for your projects.
