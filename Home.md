# Architecture
The system is made of a base and as many sensors as the number of external gates, doors or windows. Each sensor communicates unidirectionally in transmission with the base using nrf24l01 modules.

![Antifurto](https://github.com/escaglia69/Antifurto/blob/master/images/Antifurto.jpg)

## The sensors
Each sensor takes care to:
* retrieve the open/closed state of a reed contact close to the window or door
* retrieve the open/closed state of a reed contact close to the external shutter, if present
* retrieve the internal temperature of the room. In case of more than a gate in a room, just a sensor retrieve the temperature

The fact that the sensor just transmit and never receives makes it possible to minimize its power consumption.
It works in deep sleep mode, consuming just a few micro amperes, and it wakes up only in 2 cases:
* regularly every 2 minutes circa driven by a timer
* if one of the two the reed contacts changes its state, using arduino pro mini two interrupt inputs

This low power consumption makes a rechargeable li-ion 3.7 V battery last for some months
## The base
The base takes care to:
* receive data sent by sensors
* show them as they arrive, or progressively pressing a push button, on a 16x2 LCD display, like this:

![Display](https://github.com/escaglia69/Antifurto/raw/master/images/20190428_115045.jpg) where:
  * Id: sensor number
  * Temp: temperature
  * In: internal door/window state (1 closed, 0 open)
  * Ex: external shutter state (1 closed, 0 open)
  * V: sensor battery voltage
* act as an alarm: it can be armed with a push button so that, when one of the sensors detects an open gate, it triggers two events: it activates a relay that close a circuit, typically connected to an acoustical alarm, and send a message to a mobile phone using the Blynk platform (https://blynk.io)
* host a simple http server accepting simple commands in input as the following:

`
arm
unarm
alarmreset
allIntEnabled
allIntDisabled
allExtEnabled
allExtDisabled
printEnabled
intEnable?id=
intDisable?id=
extEnable?id=
extDisable?id=
sync
reset
`

and showing all data received in json format like the following:

`
{"Sensor": [
	{"Id":"00", "Temp":"48.62", "Int door":"1", "Ext door":"0", "Battery V":"3.75", "Read time":"28/04/2019 10:21:17"},
	{"Id":"01", "Temp":"20.26", "Int door":"1", "Ext door":"0", "Battery V":"3.13", "Read time":"28/04/2019 10:21:36"},
	{"Id":"02", "Temp":"58.69", "Int door":"1", "Ext door":"0", "Battery V":"3.26", "Read time":"28/04/2019 10:21:44"},
	{"Id":"03", "Temp":"18.62", "Int door":"1", "Ext door":"0", "Battery V":"3.39", "Read time":"21/04/2019 05:11:14"},
	{"Id":"04", "Temp":"19.48", "Int door":"1", "Ext door":"0", "Battery V":"2.75", "Read time":"25/04/2019 17:17:09"},
	{"Id":"05", "Temp":"56.05", "Int door":"1", "Ext door":"0", "Battery V":"3.36", "Read time":"28/04/2019 10:20:55"},
	{"Id":"06", "Temp":"19.72", "Int door":"1", "Ext door":"0", "Battery V":"3.35", "Read time":"28/04/2019 10:19:54"},
	{"Id":"07", "Temp":"19.96", "Int door":"1", "Ext door":"0", "Battery V":"3.33", "Read time":"28/04/2019 10:21:29"},
	{"Id":"08", "Temp":"18.88", "Int door":"1", "Ext door":"0", "Battery V":"2.84", "Read time":"28/04/2019 10:21:42"},
	{"Id":"09", "Temp":"37.07", "Int door":"1", "Ext door":"0", "Battery V":"3.67", "Read time":"28/04/2019 10:20:20"},
	{"Id":"10", "Temp":"18.91", "Int door":"1", "Ext door":"0", "Battery V":"3.56", "Read time":"28/04/2019 10:21:40"},
	{"Id":"11", "Temp":"18.32", "Int door":"1", "Ext door":"1", "Battery V":"3.84", "Read time":"28/04/2019 10:20:09"},
	{"Id":"12", "Temp":"51.79", "Int door":"1", "Ext door":"0", "Battery V":"3.82", "Read time":"28/04/2019 10:21:20"},
	{"Id":"13", "Temp":"35.35", "Int door":"1", "Ext door":"0", "Battery V":"3.66", "Read time":"28/04/2019 10:20:47"}
],
"Temp N":" 0.00",
"Temp S":"15.90",
"Temp O":"15.70",
"Started at":"19/04/2019 15:43:25"
}
`
* host a rf 433 MHz transmitter interacting with the remote automation system for closing/opening shutters I installed at home
* interact with Blynk (https://blynk.io), a platform to easily expose all those function to a mobile app 

## Electronics
### Sensore
The sensore is made of a board designed with Fritzing [Sketch](https://github.com/escaglia69/Antifurto/raw/master/Fritzing/sensoreV1.0.fzz) on top of which are mounted:
* arduino pro mini 328 3.3V or 5V
* a nrf24l01+ module
* a temperature sensor (TMP36)
* 2 reed contacts connected to arduino interrupt pins (2,3)
* a battery holder for CR123A or a battery holder for 10440 (ministilo)

![Sensore](https://github.com/escaglia69/Antifurto/raw/master/images/20190428_113817.jpg)
### Base
The base is an Arduino shield, designed with Fritzing [Schetch](https://github.com/escaglia69/Antifurto/raw/master/Fritzing/base-BistratoV3.2.fzz), suitable for both Arduino and Arduino Mega boards. To have the full set of functions implemented it is mandatory to use a Arduino Mega board. It is also mandatory to have access to the internet, through ethernet shield or through wifi shield.
The two directories present here refer to following hardware:
1. basemega: Arduino Mega (or clone) + ethernet shield
2. basemegaesp: Arduino Mega (or clone) + wifi shield based on ESP8266 or alternatively allinone board like this: [Robotdyn Mega Wifi](https://robotdyn.com/mega-wifi-r3-atmega2560-esp8266-flash-32mb-usb-ttl-ch340g-micro-usb.html)
On the base are mounted the following components:
* a nrf24l01+ module with external antenna
* a 5V to 3.3V dc-dc converter to feed nrf24l01+ module
* a 5v driven relay connected to 2 terminals to connect an acoustical alarm or something else
* a RTC module DS1307
* a RF 433MHz superhetherodyne transmitter
* 2 push buttons (1 to display next sensor, 1 to arm and reset alarm)
* 2 leds (1 to signal armed state, 1 to signal alarmed state)
* 4 pins header for external i2c lcd 16x2 display

![Base](https://github.com/escaglia69/Antifurto/raw/master/images/base.jpeg)

## Blynk
Code contains sections to implement integration with Blynk platform, so that I can have, just on my mobile phone, an app interacting remotely with my system with display and virtual buttons doing the same things I can do phisycally on my device, plus more features like e.g. displaying graphically the history of temperatures in every room or closening/opening shutters.

![Blynk App](https://github.com/escaglia69/Antifurto/raw/master/images/Blynk.png)