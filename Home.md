# Welcome to the "ImFine" IoT project

# - - - Work in progress - - -

This wiki contains a description of my **"ImFine"** project, which I have submitted to the ["World’s Largest Arduino Maker Challenge"](https://www.hackster.io/challenges/arduino-microsoft-maker) competition run on the [Hackster.io](http://hackster.io) maker site.

The competition is sponsored by **Arduino**, **Microsoft**, **Adafruit**, **Atmel** and **Hackster.io**.

Thank you for setting up this competition.

### A note to the reader about the current state of the project:
The project is not finished as I ran out of time doing the project before the competition deadline, but I have a really stable platform for an Arduino device to use the Azure IoTHub for transferring messages back and forth. 

Adding the missing application functionality on top of this platform is something I look forward to do.

Although the project is not finished, it has reached a level to be used as a good stable platform to expand on. What I have now can be reused in many different applications.

The following lists the functionality currently in good shape.

1. The device can connect to WiFi and Azure IoTHub. It uses SSL to connect to Azure IoTHub using Http REST Api and SAS tokens
2. The device sends and receives messages to Azure IoTHub and also deletes read messages from the IoTHub
3. The device use an interrupt service routine to detect button pressed from a digital IO pin
4. The device controls an LED and a piezo buzzer using digital IO pins. 
5. The buzzer is activated by commands received from the IoTHub.
6. The device reads temperature and humidity from a DHT22 sensor and periodically sends data to the Azure IoTHub
7. The IoTHub backend application is implemented as a C# console application and runs as a Azure WebJob in the cloud
8. The IoTHub backend application communicates with the service side of the IoTHub and receives feedback from the IoTHub on the success of sending data to the device
9. The backend application stores data in a Azure SQL server database. Currently all messages sent and received are stored in a single table in the database.
10. The backend application implements a datamodel on top of the SQL database, using Entity Framework 6. Currently the datamodel is very simple and only has one entity for messages
11. The backend implements an Email class to send emails using any email provider. I have set up a dedicated Google Gmail account and use this to send emails. For testing I can enable that an email is sent to a receiver when the IoTHub receives a message from a device.

***

## Project overview
The **"I'm Fine"** project is about monitoring the well being of especially lonely elderly people, who may not have daily contact to the family or other people. In this project I have chosen to represent the typical user as **["Grandma"](https://github.com/peterfjorgensen/ImFine/wiki/1.-Problem-scenario)**.

This project provides a simple solution to help monitor people in a non intrusive way. By pressing a simple button a few times a day it can be signalled that **"I'm Fine"** and no help is needed. If the regular signalling stops, the system detects this and sends out email alerts to the family, who can then take proper response. This ensures that in case of a personal problem preventing the person from pressing the button, help can come in hours instead of days or maybe even longer...

Go to the [Problem scenario](https://github.com/peterfjorgensen/ImFine/wiki/1.-Problem-scenario) page to read a detailed description of the concept.

### System concept drawing
![](https://github.com/peterfjorgensen/ImFine/blob/master/Documentation/ImFine.png)

### Future options
The implementation on the **Arduino MKR1000** device side is intentionally kept simple, with very few features, but the system can easily be expanded with other types of sensors. Sensors like movement detection using a PIR sensor, a smoke detector to detect fire, a temperature sensor to detect abnormal temperatures in the house and so on. 

This project actually already implements a DHT22 sensor to measure temperature and humidity, mainly as a proof of concept and for testing the communication between the **MKR1000 device** and the **Microsoft Azure IoTHub** (data it is not monitored in the main application as of now).