# Display time from a GNSS System

RaspberryPi Pico 2 natural GPS clock on a 128x64 SH1106 OLED driven by a REYAX RYS352A GNSS module on UART0 (GP0/GP1), dynamically setting the time zone from GPS coordinates via tz_zones.py. This script can only auto adjust for time zones in the CONUS, AK and HI.

| RYS352A | Pico 2 |
| -------- | -------------- |
| pin 2, Gnd  |  pin 38 (GND) |
| pin 3, TXD  |  pin 2 |
| pin 4, RXD  |  pin 1 |
| pin 5, VCC  |  Pin 36 (3v3) |
Pins 1 & 6 are not used.

| 1.3" OLED (and BME680) | Pico 2 |
| ------------ | ------------ |
| GND | pin 38 (GND)
| SDA |  pin 6 |
| SCL | pin 7 |
| VCC | pin 36 (3v3) |

## NOTES:
* Raspberry Pi Pico 2 https://www.raspberrypi.com/products/raspberry-pi-pico-2/ - https://www.raspberrypi.com/documentation/microcontrollers/pico-series.html#layouts
* RYS352A +3.3V GNSS antenna module.  https://reyax.com/product/GPS-GNSS/RYS352A
* Hosyond 1.3 Inch IIC I2C OLED Display Module 128x64 Pixel SH1106 Screen Module. https://www.amazon.com/dp/B0C3L7N917?th=1 - https://www.lcdwiki.com/1.3inch_IIC_OLED_Module_SKU:MC130GX
* The BME680 module is there because I intend to add barometric pressure auto-compensated to sea-level by the GNSS elevation. It will be on the same I2C bus as the OLED display.   https://www.amazon.com/hiBCTR-BME680-Environmental-Sensor-Module/dp/B0GXHGYRN2





