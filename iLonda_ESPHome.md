# iLonda ESP Home Integration CB3S Chip

So with a few weeks of tinkering, I finally figured out how to make this work and connect up to ESPHome!

## Tools required
- UART Adapter - I used [this one](https://www.amazon.com/dp/B00LODGRV8?ref=ppx_yo2ov_dt_b_fed_asin_title&th=1)
- If you have a 3d printer, [this](https://www.printables.com/model/1028292-cb3sbracket/comments) saved me an immense amount of time and headache.
  - [These pins](https://www.amazon.com/dp/B007Q8JILQ?ref=ppx_yo2ov_dt_b_fed_asin_title) work with this print

## Required Software

ltchiptool: https://docs.libretiny.eu/docs/flashing/tools/ltchiptool/
ESPHome, I used ESPHome Builder.

## Required Files

- [Bin to flash bootloader](https://github.com/openshwprojects/OpenBK7231T_App/releases/download/1.17.654/OpenBK7231N_QIO_1.17.654.bin)

- ESPHome File (instructions below)

### How to create the ESPHome File
docs: https://esphome.io/

In ESPHome Builder:
1. Click *New Device*
2. Choose *New Device Setup*
3. Give it a name
4. On the **Installation** Screen, click *Skip this step*
5. On **Device Type** choose *BK72xx > CB3S Wi-Fi Module*
6. Once the configuration is complete, click *edit* on your new device
7. Click *install > manual download*
   **Note**: This will take a bit to create the file
8. Choose the *UF2 package* option once the compiling is complete, and save the file.


## Pin Layout

![CB3S Board](image.png)

## How to flash the board

### Testing before flashing

1. Connect your UART ports to the following:
    - UART adapter TXD -> module RX1 (Physical Pin 15 / P10)
    - UART adapter RXD -> module TX1 (Physical Pin 16 / P11)
    - UART adapter GND -> module GND (Physical Pin 9)
2. Have a jumper cable ready to connect the GND to one of the CEN PINs, (Physical PIN 3)
3. Plug the device in with the included power supply
  **note**: this is important because the power needs to be consistent, I ran into multiple issues trying to use my UART as the power source.
4. Open the ltchiptool software
5. Under the **Flashing** tab, choose the following, then click start.
  - Device Port - Should be the COM associated with the UART
  - Baud rate - *Auto*
  - Radio Button - *Get chip info*
  **note**: you may have connect the CEN to a ground to enter boot mode.
This will display the information on the board and confirm that everything is plugged in and ready to flash.  

### Flashing the board

First, we will flash the bootloader:
1. Under the **Flashing** tab, choose the following, then click start.
  - Device port - The COM associated with the UART
  - Baud rate - *Auto*
  - Radio Button - *Write flash / identify file*
  - Input file - The file that was downloaded earlier called `OpenBK7231N_QIO_1.17.654.bin`
  - **Uncheck** the *Auto-detect advanced parameters*
  - Start address - `0x0`
  - Skip offset (input file) - `0x0`
  - Writing length - `0x11000`
2. Once this is complete change the following and run the flash again:
  - Input File - The ESPHome UF2 file that was previously selected
  - Keep the parameters that are listed and click start

### Ports on the board

| Physical Pin | GPIO | Function |
| -- | -- | -- |
| 4 | P14 | LED |
| 13 | P8 | Button |
| 5 | P26 | Motor |

## My ESPHome YAML to run it

```yaml
esphome:
  name: fish-feeder
  friendly_name: Fish Feeder

bk72xx:
  board: cb3s

logger:

api:

ota:
  - platform: esphome

wifi:
  ssid: "YOUR_WIFI"
  password: "YOUR_PASSWORD"

captive_portal:

status_led:
  pin:
    number: P14
    inverted: true

switch:
  - platform: gpio
    pin: P26
    id: feeder_motor
    internal: true
    restore_mode: ALWAYS_OFF

script:
  - id: single_feed
    then:
      - logger.log: "HA Feeding"
      - switch.turn_on: feeder_motor
      - delay: 500ms
      - switch.turn_off: feeder_motor

binary_sensor:
  - platform: gpio
    pin:
      number: P8
      mode: INPUT_PULLUP
      inverted: true
    name: "Feeder Button"
    on_press:
      - logger.log: "Manual Feeding"
      - script.execute: single_feed

button:
  - platform: template
    name: "Feed Fish"
    icon: "mdi:fish"
    on_press:
      - script.execute: single_feed
```