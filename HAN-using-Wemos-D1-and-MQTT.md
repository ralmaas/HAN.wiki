# Introduction
From start of 2019 all households in Norway have got new smart meters for reporting the power consumption via wireless to the provider.

They have also provided us makers and IoT-people with a little "gem"; the HAN interface

This is provided via a RJ-45 connector where data is provided on a Meter-Bus - pin 1 and 2 used.

The bus is at a nominal voltage of 22 Volt with data being sent as pulses pulling the bus low (to around 15 Volt).

The Smart Meter allow custom equipment to draw a small amount of power (700mW) from the port in order to drive customer circuits.
The baudrate is 2.400.

Note: The port will shut down for a short periode (1 minute ?) if too much power is drawn.

# Hardware
I am using a small board from AliExpress, based on the _TI TSS721A_-chip.

![AliExpress](https://github.com/ralmaas/HAN/blob/master/pictures/tss721a.png)

The data received is then forwarded to a Wemos D1 Mini (ESP8266) for decoding.

Note: The Wemos board have 470R resistor's between the USB tranceiver and the Rx/Tx-pins of the ESP8266 chip.

This was a too "tough" load for the AliExpress-board to drive the ESP8266 receiver, hence a small buffer introduced using a couple of 2N2222 transisotors as shown in the schematics.

In the first release I used the 3.3V from the Wemos-board to supply the AliExpress board. This turned out to be a too heavy load on the small 3.3Volt regulator and in the next release I used an external 3.3V regulator fed from the 5V USB.

NOTE: Seems Banggood is no longer providing the board used.
But here is a link to AliExpress:
[Link to AliExpress](https://www.aliexpress.com/item/32853934408.html)



