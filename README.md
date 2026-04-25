# ESPHome for Mi Smart Plug

ESPHome configuration for the Mi Smart Plug Wi-Fi outlet (ZNCZ05CM).

> Board number: LSAS036C1-1
>
> Processor: ESP8266EX

## GPIO

| Hardware              | ESP8266 GPIO   |
|-----------------------|----------------|
| Relay                 | `GPIO5`        |
| Button                | `GPIO0`        |
| Status LED            | `GPIO4`        |
| Connection LED        | `GPIO4`        |
| UART TX               | `GPIO1`        |
| UART RX               | `GPIO3`        |

## Instructions

### Connection

Inside, the outlet consists of two boards:

1. The lower board with capacitors and the relay
2. The upper board with the microprocessor

The boards are connected to each other using 4 pins.

To access the TX and RX pins, rotate the upper board.
The 4 connecting pins are sturdy and flexible enough to survive this without breaking.

![Example of board rotation](./assets/back.jpg)

Solder TX, RX, and GND on the back side of the board:

![Pins on the back](./assets/pins-back.jpg)

Solder 3.3V to the VCC pin on the SPI Flash:

![Pin on the front](./assets/pin-front.jpg)

Once all pins are soldered, hold down the button on the board and connect the UART controller to the computer.
After connecting, the button can be released.

### Flashing

Run the command:

```sh
esphome run mi-smart-plug.yml
```

## License

MIT
