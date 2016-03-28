# Welcome to the "ImFine" IoT project

# - - - Work in progress - - -

This wiki contains a description of my **"ImFine"** project, which I have submitted to the ["World’s Largest Arduino Maker Challenge"](https://www.hackster.io/challenges/arduino-microsoft-maker) competition run on the [Hackster.io](http://hackster.io) maker site.

The competition is sponsored by **Arduino**, **Microsoft**, **Adafruit**, **Atmel** and **Hackster.io**.

Thank you for setting up this competition.

A note to the reader about the current state of the project:
The project is not finished but has reached a level as a good stable platform to expand on.
The following lists the functionality currently in good shape.

1. The device can connect to WiFi and Azure IoTHub
2. The device sends and receives messages to Azure IoTHub and also deletes read messages from the IoTHub
3. The device use an interrupt service routine to detect button pressed from a digital IO pin
4. The device controls an LED and a piezo buzzer using digital IO pins
5. The device reads temperature and humidity from a DHT22 sensor and periodically sends data to the Azure IoTHub

***

## Overview
The **"I'm Fine"** project is about monitoring the well being of especially lonely elderly people, who may not have daily contact to the family or other people. In this project I have chosen to represent the typical user as **["Grandma"](https://github.com/peterfjorgensen/ImFine/wiki/1.-Problem-scenario)**.

This project provides a simple solution to help monitor people in a non intrusive way. By pressing a simple button a few times a day it can be signalled that **"I'm Fine"** and no help is needed. If the regular signalling stops, the system detects this and sends out email alerts to the family, who can then take proper response. This ensures that in case of a personal problem preventing the person from pressing the button, help can come in hours instead of days or maybe even longer...

Go to the [Problem scenario](https://github.com/peterfjorgensen/ImFine/wiki/1.-Problem-scenario) page to read a detailed description of the concept.

### System concept drawing
![](https://github.com/peterfjorgensen/ImFine/blob/master/Documentation/ImFine.png)

### Future options
The implementation on the **Arduino MKR1000** device side is intentionally kept simple, with very few features, but the system can easily be expanded with other types of sensors. Sensors like movement detection using a PIR sensor, a smoke detector to detect fire, a temperature sensor to detect abnormal temperatures in the house and so on. 

This project actually already implements a DHT22 sensor to measure temperature and humidity, mainly as a proof of concept and for testing the communication between the **MKR1000 device** and the **Microsoft Azure IoTHub** (data it is not monitored in the main application as of now).