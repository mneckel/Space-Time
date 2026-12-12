# Display time from a GNSS System

RaspberryPi Pico Natural GPS clock on a 128x64 SH1106 OLED driven by a REYAX RYS352A GNSS module on UART0 (GP0/GP1), dynamically setting the time zone from GPS coordinates via tz_zones.py.

| RYS352A |  Pico 2 |
| -------- | -------------- |
| Gnd  |  pin 38 (GND) |
| TXD  |  pin 2 |
| RXD  |  pin 1 |
| VCC  |  Pin 36 (3v3) |
