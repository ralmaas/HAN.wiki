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

## Hardware pictures
![Boards](https://github.com/ralmaas/HAN/blob/master/pictures/hardwareA.png)

![Boards](https://github.com/ralmaas/HAN/blob/master/pictures/hardwareB.png)

## Schematics
A little note on the implementation: I planned to use OTA, but in the meantime I have added a small switch (as can be seen on the second picture) in order to disconnect the AliExpress-board (and the two-transistor buffer) from the ESP8266 Rx-input when reprogramming the board via USB.

A small schematics of the AliExpress board:
![Circuit 1](https://github.com/ralmaas/HAN/blob/master/pictures/schematics_A.png)

and the Wemos D1 Mini circuit with indicators, switch and buffer:
![Circuit B](https://github.com/ralmaas/HAN/blob/master/pictures/schematics_B.png)
# Software
The software solution is based on stuff I have found on the big WEB....

Primarily via steinjo and roarf. More information can be found as comments in the source code.

I have adapted the decoding of HAN-data to the protocol/structure used by my local provider, Hafslund.

The data from the Smart Meter is delivered in three different blocks:
* Every 2.5 second one variable is delivered: actpwr14
* Every 10 seconds more detailed data is delivered and finally
* every hour the accumulated figures are delivered

The data in the hourly report is equivalent with the figures displayed on the front of the Smart Meter

I have chosen to deliver a subset of the received data using MQTT (serial number of the Smart Meter etc is not interesting from a statistical standpoint).
Here is a tabular view of the decoded data:

## Data every 3 seconds
<table>
<tr>
<th>MQTT<th>1<th>2<th>3<th>4<th>5<th>Text<th>Unit<th>Format
<tr><td>actpwr14<td>1<td>0<td>1	<td>7<td>0<td>Active power+ (Q1+Q4)<td>kW<td>double-long-unsigned
</tr></table>

## Data every 10 seconds
<table>
<th>MQTT<th>1<th>2<th>3<th>4<th>5<th>Text<th>Unit<th>Format
<tr><td>no MQTT<td>1<td>1<td>00<td>2<td>81<td>OBIS List version identifier<td><td>visible-string
<tr><td>no MQTT<td>0<td>0<td>60<td>1<td>0<td>Meter -ID (GIAI GS1 -16 digit)<td><td>visible-string
<tr><td>no MQTT<td>0<td>0<td>60<td>1<td>7<td>Meter type<td><td>visible-string
<tr><td>actpwr14<td>1<td>0<td>01<td>7<td>0<td>Active power+ (Q1+Q4)<td>kW<td>double-long-unsigned
<tr><td>actpwr23<td>1<td>0<td>02<td>7<td>0<td>Active power - (Q2+Q3)<td>kW<td>double-long-unsigned
<tr><td>reactpwr12<td>1<td>0<td>03<td>7<td>0<td>Reactive power + (Q1+Q2)<td>kVAr<td>double-long-unsigned
<tr><td>reactpwr34<td>1<td>0<td>04<td>7<td>0<td>Reactive power - (Q3+Q4)<td>kVAr<td>double-long-unsigned
<tr><td>il1_1<td>1<td>0<td>1F<td>7<td>0<td>IL1 Current phase L1<td>A<td>long-signed
<tr><td>no MQTT<td>1<td>0<td>33<td>7<td>0<td>IL2 Current phase L2<td>A<td>long-signed
<tr><td>il3_3<td>1<td>0<td>47<td>7<td>0<td>IL3 Current phase L3<td>A<td>long-signed
<tr><td>ul1<td>1<td>0<td>20<td>7<td>0<td>UL1 Phase voltage 4W meter , Line voltage 3W meter<td>V<td>long-unsigned
<tr><td>ul2<td>1<td>0<td>34<td>7<td>0<td>UL2 Phase voltage 4W meter , Line voltage 3W meter<td>V<td>long-unsigned
<tr><td>ul3<td>1<td>0<td>48<td>7<td>0<td>UL3 Phase voltage 4W meter , Line voltage 3W meter<td>V<td>long-unsigned
</tr></table>

## Hourly data
<table>
<th>MQTT<th>1<th>2<th>3<th>4<th>5<th>Text<th>Unit<th>Format
<tr><td>no MQTT<td>0<td>0<td>01<td>0<td>0<td>Clock and date in meter<td><td>octet-string
<tr><td>cu_act_14<td>1<td>0<td>01<td>8<td>0<td>Cumulative hourly active import energy (A+) (Q1+Q4)<td>kWh<td>double-long-unsigned
<tr><td>cu_act_23<td>1<td>0<td>02<td>8<td>0<td>Cumulative hourly active export energy (A-) (Q2+Q3)<td>kWh<td>double-long-unsigned
<tr><td>cu_react_12<td>1<td>0<td>03<td>8<td>0<td>Cumulative hourly reactive import energy (R+) (Q1+Q2)<td>kVArh<td>double-long-unsigned
<tr><td>cu_react_24<td>1<td>0<td>04<td>8<td>0<td>Cumulative hourly reactive export energy (R-) (Q3+Q4)<td>kVArh<td>double-long-unsigned
</table>

# Next step
Currently I have one Raspberry set up subscribing to the data and storing it to a MySQL database.

This is used for a graph in Grafana:

![Graph](https://github.com/ralmaas/HAN/blob/master/pictures/kWh_24.png)

I also have a MQTT-sensor defined in Home Assistant for receiving the hourly, accumulated power consumption.
This data is used to draw some small graphs of the power consumption showing the kWh usage and my cost to Hafslund compared to the price fetched from Nordpool (I fetch next days hourly kWh-prices at midnight.

And finally I have a small Wemos D1 Mini with an OLED display in the kitchen displaying the power consumption based on the 2.5 second update (combined with a small timer used when boiling eggs....)