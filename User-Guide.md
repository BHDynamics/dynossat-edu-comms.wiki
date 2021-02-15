Having already seen an overview of the device, this section aims to provide you with a more detailed guide of how to get started with DynOSSAT-EDU.

## Kit Contents

If you’ve purchased the full DynOSSAT-EDU kit, you will get the following:

* 120x80 mm Safety box with foam padding to carry the device
* 1 x On-Board Computer board
* 1 x Electric Power System board
* 1 x Communications board
* 1 x Adapter Breakout board
* 2 x 3V/120 mA solar cells
* 1 x 868/915 MHz monopole antenna

Since the device boards are standalone, we will also offer the possibility of getting only the pieces you want.

## The PQBH40 bus

Currently, the most commonly used PocketQube bus is the so-called PQ60 bus, introduced by the Libre Space Foundation. It’s kind of a de-facto standard, but a lot of PocketQubes are launched using their own, proprietary buses and connectors.

Since the 60-pin connector used in the PQ60 specification is a bit pricey and hard to use (it is rated to resist space conditions!), we decided to replace it with a lower cost and easier to find 2x20 1.27 mm pitch pin header, similar to the 2.54 mm pitch pin headers commonly used in the maker community, while respecting the PQ60 board form factor. We named the result **PQBH40**.

In order to support commonly used maker devices, we have designed a PQBH40 Adapter board that breaks out the bus to two 2x10 2.54 mm pin headers, fully compatible with standard Dupont cables.

Here is the PQBH40 pin definition:
<br>

![pqbh40-definition](https://i.postimg.cc/NGCHyVw0/OBC-Pinout.png)

**Please keep in mind that the PQBH40 specification refers to the On-Board Computer. For example, the BUS_SDO signal is the SDO line of the OBC.**

## On-Board Computer

This section is dedicated to the SatComms board, whose objective is to provide the device with radio communications (what kind of satellite would it be without them?)

The board carries two radio modules: a LoRA RFM95W (capable of working at 868/915 MHz), controlled by SPI, and a nRF52832 2.4 GHz module (SKB369).

The nRF52832 is, by itself, a powerful Cortex-M4 microcontroller with radio capabilities. It means it can take control of the satellite just as the OBC’s and EPS’ ATSAMD MCUs! It supports multiple 2.4 GHz radio protocols depending on the radio stack it is flashed with (called SoftDevice following Nordic’s nomenclature), the most common being Bluetooth 5.2 or ANT. Sadly, this SoC does not currently have mature enough CircuitPython support, so we are not currently officially supporting it. Since it’s a relatively “famous” chip in the maker community, maybe in the future we will reconsider it. We’ll make sure to keep you informed.

We’ve connected the nRF52 to both the PQBH40 bus and the RFM95W, so the board can work standalone. We’ve also put a 2.54mm pin header to break out some GPIOs, so you can play with it a bit more. Here is the pin connection table:

### Pin connection table

<table>
  <tr>
   <td><strong>Pin Number</strong>
   </td>
   <td><strong>Pin name</strong>
   </td>
   <td><strong>nRF52 Pin</strong>
   </td>
   <td><strong>Comments</strong>
   </td>
  </tr>
  <tr>
   <td><strong>Wire</strong>
   </td>
   <td><strong>PQBH40 I2C</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>10
   </td>
   <td>SDA
   </td>
   <td>P0.06
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>11
   </td>
   <td>SCL
   </td>
   <td>P0.03
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><strong>SPI</strong>
   </td>
   <td><strong>PQBH40 SPI<sup>(1)</sup></strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>12
   </td>
   <td>SDO/MOSI
   </td>
   <td>P0.18
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>13
   </td>
   <td>SDI/MISO
   </td>
   <td>P0.17
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>14
   </td>
   <td>SCK
   </td>
   <td>P0.19
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>15
   </td>
   <td>PQBH40_CS
   </td>
   <td>P0.16
   </td>
   <td>Connected to PQBH40 D5. Chip select for using the nRF as secondary SPI device.
   </td>
  </tr>
  <tr>
   <td>4
   </td>
   <td>LORA_CS/D4
   </td>
   <td>P0.25
   </td>
   <td>Connected to PQBH40 D8 and RFM95W CS. Used to control the RFM95W module.
   </td>
  </tr>
  <tr>
   <td><strong>Serial1</strong>
   </td>
   <td><strong>PQBH40 UART<sup>(2)</sup></strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>6
   </td>
   <td>Serial1.TX
   </td>
   <td>P0.08
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>7
   </td>
   <td>Serial1.RX
   </td>
   <td>P0.07
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td><strong>Serial</strong>
   </td>
   <td><strong>USB to UART<sup>(3)</sup></strong>
   </td>
   <td>
   </td>
   <td>Can’t be used simultaneously with PQBH40 UART.
   </td>
  </tr>
  <tr>
   <td>8
   </td>
   <td>Serial.TX
   </td>
   <td>P0.10
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>9
   </td>
   <td>Serial.RX
   </td>
   <td>P0.09
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>
   </td>
   <td><strong>Miscellaneous</strong>
   </td>
   <td>
   </td>
   <td>
   </td>
  </tr>
  <tr>
   <td>5
   </td>
   <td>RADIO24_IRQ/D5
   </td>
   <td>P0.02
   </td>
   <td>Connected to PQBH40 D9. It is intended to be used as a signal from the nRF52 to the OBC when RF packets are received.
   </td>
  </tr>
  <tr>
   <td>-
   </td>
   <td>LORA_IRQ
   </td>
   <td>DIO0/D7
   </td>
   <td>Connected to the PQBH40 D7. It is intended to be used as a signal from the RFM95W to the OBC when RF packets are received.
   </td>
  </tr>
  <tr>
   <td>-
   </td>
   <td>SWCLK
   </td>
   <td>SWCLK
   </td>
   <td>SWD clock for programming. Can not be used as GPIO
   </td>
  </tr>
  <tr>
   <td>-
   </td>
   <td>SWDIO
   </td>
   <td>SWDIO
   </td>
   <td>SWD data for programming. Can not be used as GPIO.
   </td>
  </tr>
  <tr>
   <td>0
   </td>
   <td>P0.26/D0
   </td>
   <td>P0.26
   </td>
   <td>Generic IO, present in the 2.54 mm header.
   </td>
  </tr>
  <tr>
   <td>1
   </td>
   <td>P0.27/D1
   </td>
   <td>P0.27
   </td>
   <td>Generic IO, present in the 2.54 mm header.
   </td>
  </tr>
  <tr>
   <td>2
   </td>
   <td>P0.28/D2/A0
   </td>
   <td>P0.28/AIN4
   </td>
   <td>Generic IO, present in the 2.54 mm header. Can be analog.
   </td>
  </tr>
  <tr>
   <td>3
   </td>
   <td>P0.29/D3/A1
   </td>
   <td>P0.29/AIN5
   </td>
   <td>Generic IO, present in the 2.54 mm header. Can be analog.
   </td>
  </tr>
</table>

<sup>(1):</sup> Since this board is intended to be used as SPI secondary device (formerly called “slave”), the naming of these pins are switched in relation to the OBC/PQBH40 bus names. This means the OBC’s/bus SDO line is connected to this board SDI, and the OBC’s/bus SDI is connected to this board SDO. The D5 pin is intended to be used as Chip Select.

<sup>(2):</sup> Since this board is intended to be used together with the OBC, that being the main device, the naming of these pins is switched in relation to the OBC/PQBH40 bus names. This means the OBC’s/bus TX is connected to this board’s RX, and the OBC’S/bus RX is connected to this board’s TX.

<sup>(3):</sup> Unlike the ATSAMD line the nRF52832 does not have native USB support, so we have placed a CH340E USB to UART bridge IC. This device is connected to P0.10 and P0.09 pins which are not connected in any way to the PQBH40 bus. It also has another limitation: this SoC has only one UART peripheral. That means you can’t use the USB to serial port and the other UART at the same time, but with a bit of smart programming you can multiplex between the two. You just need to deinit one UART before starting the other.

### Power

Since our main focus was to make the boards as versatile as possible, we wanted to make them fully standalone, meaning that you can use every board individually without needing the complete stack to work. Because of that, we designed the SatComms board so you can power it through USB, the EPS or directly from an external supply.

The satellite has two different voltage rails: 5V and 3.3V. The main voltage of the board is 3.3V since it’s the voltage the SoC and the LoRA module work at.

**Powering through USB**. Just plug an USB-C cable to the board. The 5V rail will be the VBUS USB voltage (typically between 5 - 5.25V), which will go through a 500 mA LDO to generate the 3.3V rail.

**Powering through the EPS**. If the EPS is plugged, powered on and with the SAT_PWR signal active, the SatComm’s 5V and 3.3V rails will be taken from the EPS. The SAT_PWR signal will turn off a P-Channel MOSFET to prevent the 3.3V rail voltage from colliding with the on-board 3.3V LDO output.

**External powering**. Just plug a 5V supply into any of the 5V pin of the PQBH40 header. Ih then will be the same as powering through USB. If you plug a 3.3V supply instead, you will not have the 5V rail available. We recommend that you also connect the SAT_PWR pin to VDD to prevent possible problems.

**Important note: if you intend to use the full DynOSSAT-EDU stack, make sure to power it through the EPS! The power stages on the other boards are not rated to power the entire stack.**

Finally, the reset button pulls the nRESET line of the nRF52832 and the LoRa module low, resetting them. This signal is also connected to the RESET pin of the PQBH40, so it will also reset other boards or components plugged to the bus. The exception being the EPS, since it has an independent reset line.

### Getting started with SatComms

If you just want to use the on-board ISM LoRA radio module, the usage can’t be more simple. Just plug the board to the OBC or any CircuitPython/Arduino compatible board, load a suitable RFM9X library (such as [AirSpayce's Radiohead library](https://www.airspayce.com/mikem/arduino/RadioHead/) if you’re using Arduino or Adafruit’s [Adafruit_CircuitPython_RFM9x](https://github.com/adafruit/Adafruit_CircuitPython_RFM9x) for CircuitPython) and you’re ready to go.

Let’s see an example using CircuitPython and DynOSSAT-EDU-OBC:

* Download the Adafruit’s CircuitPython Library Bundle corresponding to the CircuitPython version you are running. The OBC is shipped with 6.0.0, so use the 6.x version.
* Stack the SatComms and the OBC board using the PQBH40 bus.
* Plug the OBC with CircuitPython installed to your computer with an USB-C cable. The CIRCUITPY disk drive should appear. You don’t need to connect SatComm’s USB, it will take power from the OBC.

`https://github.com/adafruit/Adafruit_CircuitPython_Bundle/releases`

* Drop the adafruit_bus_device folder and the adafruit_rfm9x.mpy file to the CIRCUITPY/lib folder.
* Open the code.py file and paste some example code, for instance the [RFM9X Simpletest from Adafruit](https://github.com/adafruit/Adafruit_CircuitPython_RFM9x/blob/master/examples/rfm9x_simpletest.py):
* Change the CS pin to the one used in DynOSSAT-EDU, which is D8.
* Save and run!

**nRF52 Usage**

If you want to use the nRF52832, things are a bit more complicated since there is no bootloader nor CircuitPython present. **You’ll need a suitable programmer** to flash the boards, we recommend getting an official J-Link EDU Mini (licensed for maker/non-commercial use) for less than 20€, but you can use cheaper unofficial devices from chinese vendors, an nRF52-DK if you have one, or even a Black Magic Probe. Anything J-Link compatible is valid.

For development, we recommend doing it using the most powerful and professional way: Segger Embedded Studio and the native Nordic SDK, which is free to use for nRF52 owners (even for commercial use!). If you’re not feeling like learning a new low level SDK, we’ve adapted the Adafruit nRF52 core for use with the SatComms board!

**To begin programming, you need to download and install the official J-Link drivers from [Segger's webpage](https://www.google.com/url?q=https://www.segger.com/downloads/jlink/&sa=D&ust=1605197745564000&usg=AOvVaw2yniiM7evhBtwHuUKLC6yi). Scroll down to “J-Link Software and documentation pack”. They are needed for your programmer to work.**

For native Nordic SDK programming:

* Download the SDK from Nordic’s page. We recommend to use the latest version to enjoy the newest features and optimizations (at the time of this writing, the latest version is 17.0.2). Uncompress it to a folder of your liking.
* Download an officially supported IDE for this SDK. We recommend Segger Embedded Studio, which is truly powerful and free to use with Nordic’s chips.
* You can now open an example project and start working! Please refer to [Nordic's infocenter documentation](https://infocenter.nordicsemi.com/index.jsp) to learn more.

For use with Arduino:

1. If you have already configured your Arduino IDE to be able to work with DynOSSAT-EDU boards, you can skip this step. If not, please open File -> Preferences and put our JSON path into the “Additional Boards Manager URLs” box:

`https://bhdynamics.github.io/board_index/package_bhdynamics_index.json`

![arduino-prefs](https://i.postimg.cc/vZKzyB0G/arduino-prefs.png)

2. Go to Tools->Board->Boards Manager. Search for “dynossat” and you should see two packages, one for SAMD-based boards (OBC and EPS) and the other for nRF5 based boards (SatComms):

![dynossat-arduino-boards](https://i.postimg.cc/c4HwJWgC/dynossat-boards-arduino.png)

Install the nRF5 Boards package.

3. Connect the SatComms board to your J-Link programmer. Here we are using a J-Link Mini and an Adafruit SWD 2.54 mm adapter to break out the small 2x5 1.27mm SWD connector to a bigger JTAG 2x10 2.54mm one. Follow these connections:

<table>
  <tr>
   <td>
<strong>SatComms 1x09 header</strong>
   </td>
   <td><strong>J-Link</strong>
   </td>
  </tr>
  <tr>
   <td>VDD
   </td>
   <td>VREF/VTG (Target reference voltage)
   </td>
  </tr>
  <tr>
   <td>SWDIO
   </td>
   <td>SWDIO/TMS
   </td>
  </tr>
  <tr>
   <td>SWCLK
   </td>
   <td>SWCLK/TCK
   </td>
  </tr>
  <tr>
   <td>nRST
   </td>
   <td>nRESET
   </td>
  </tr>
  <tr>
   <td>GND
   </td>
   <td>GND
   </td>
  </tr>
</table>

![swd-comms](https://i.postimg.cc/D0219cFx/swd-comms.png)

4. Power the SatComms board. The simplest way is connecting the USB cable to your PC. A Virtual COM port should appear on your PC, it is the default UART (Arduino Serial).
5. Inside the Arduino IDE, make sure you have the right board selected. Then select the “J-Link nrfjprog” in the Programmer menu:

![programmer-arduinoide](https://i.postimg.cc/SQBnYrH3/programmer.png)

6. Click “Burn Bootloader”. This will erase the board and flash the so-called SoftDevice S132, that is, the internal, non-accessible firmware to make the 2.4 GHz radio to work, specifically using Bluetooth Low Energy. You just need to do this once.
Write your own sketch and upload it as you always did!

The Arduino Core for the SatComms board we provide is packaged with a [modification of Adafruit's Bluefruit library](https://github.com/BHDynamics/dynossat-bluefruit52), so you can freely use BLE capabilities.

