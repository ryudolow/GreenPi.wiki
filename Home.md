# Welcome to the GreenPi wiki!
In this project, me and my group mates has been tasked to create a solution for the Green Gardent Sprinkler System.

Below are all the required setup to make the system works.
##Components Needed
* Raspberry PI 2 ([Links](https://www.raspberrypi.org/products/raspberry-pi-2-model-b/))
* Arduino Uno R3 ([Links](https://www.arduino.cc/en/Main/ArduinoBoardUno))
* 8 Output Relay Board ([Links](http://sigma-shop.com/product/17/relay-unit-control-up-to-8-devices-using-your-pc-5v.html))
* Straight network cables
* Lots of interface cables
* Moisture Sensor ([Links](https://www.sparkfun.com/products/13322))

##Ubidots Backend Configuration 

* Ubidots Backend API and Variable Configuration ([Links](Ubidots-Backend-API-and-Variable-Configuration))
* Ubidots Event Trigger Setting([Links](Ubidots-Backend-Event-Trigger))
* Ubidots Graph Analysis ([Links](Ubidots-Graph-Analysis))

##Raspberry PI 2 and Arduino Connection
* Box Design for Project

1.Eight Output Relay Board Mounting
![](http://i1078.photobucket.com/albums/w492/Alex_Low_Wai_Yee/RelayampBuzzer_zpsxn12zgqh.png)

2.Raspberry PI 2 and Arduino Uno Mounting
![](http://i1078.photobucket.com/albums/w492/Alex_Low_Wai_Yee/Raspberry%20Pi%202%20and%20Arduino_zpsfiosmoi0.png)

* Raspberry PI 2 and Arduino Pins Layout ([Links](Raspberry-Pi-2-and-Arduino-Uno-Pins-Layout))

* Hardware Connection

![](http://i1078.photobucket.com/albums/w492/Alex_Low_Wai_Yee/Hardware%20Connection_zpsoqxbynlz.png)

##Raspberry PI 2 Configuration
* Configure Raspberry Pi 2 for Ubidots. ([Links](Configure-your-Raspberry-Pi-to-use-Ubidots-Python-API-Client))
* Configure Raspberry Pi 2 for I2C Communication. ([Links](Configure-Raspberry-Pi-2-for-i2c-master-communication))
* Run Ubidots GreenPi Client Program.([Links](Final-Raspberry-Pi-2-Python-Program))
* Working Raspberry Pi2 Project Serial Output ([Links](Sample-Raspberry-Pi-2-Output))
* Auto Startup Python Script. ([Links](Raspberry-Pi-Auto-Startup-Python-Script))

##Arduino Uno Configuration
* Configure i2C Communication and testing. ([Links](Configure-Arduino-i2c-Slave-Communication))
* Run i2C data acquisition and relay control program.([Links](Final-Arduino-Slave-Program))

##For i2c Communication Testing 
* Test Arduino i2c slave communication. ([Links](Configure-Arduino-i2c-Slave-Communication))
* Test Raspberry PI 2 i2c slave Communication. ([Links](Configure-Raspberry-Pi-2-for-i2c-master-communication))