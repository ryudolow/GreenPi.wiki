Sources: 
* http://www.raspberrypi-spy.co.uk/2014/11/enabling-the-i2c-interface-on-the-raspberry-pi/
* http://www.imediabank.com/Docs-and-Samples/gpio-script/i2c

##STEP 1 - Enable i2C
1.Type below command to launch the raspi-config utility.
```
sudo raspi-config
```
![](http://www.raspberrypi-spy.co.uk/wp-content/uploads/2014/08/raspi_config_spi_05.png)
2.Now complete the following steps :
* Select “8 Advanced Options”
* Select “A7 I2C”
* Select “Yes”

3.The screen will ask if you want the interface to be enabled :
* Select “Yes”
* Select “Ok”

4.The screen will ask if you want the module to be loaded by default :
* Select “Yes”

5.The screen will state the module will be loaded by default :
* Select “Ok”
* Select “Finish” to return to the command line

6.When you next reboot the I2C module will be loaded.

##Step 2 - Manually Edit Module File
1.Next we need to edit the modules file using :
```
sudo nano /etc/modules
```
2.Add the following two lines :
```
i2c-bcm2708
i2c-dev
```
3.Use CTRL-X, then Y, then RETURN to save the file and exit.

##Step 3 – Install Utilities
1.To help debugging and allow the i2c interface to be used within Python we can install “python-smbus” and “i2c-tools” :
```
sudo apt-get update
sudo apt-get install -y python-smbus i2c-tools
```
2.Restart Raspberry Pi 2
```
sudo reboot
```
3.Once the reboot has finished you need to make the ports active by running this command:
```
sudo modprobe i2c-dev
```
4.Now you should be able to see the i2c ports listed in your /dev/ directory
```
ls /dev/i2c*
```
5.Give yourself permission to access i2c modules
```
sudo chmod o+rw /dev/i2c*
```
NOTE: You will have to run the modprobe and chmod commands every time you login to activate the ports and apply the permissions. If you wish to automate this process so the commands are run every time you log in then you can edit /etc/rc.local and add the commands in. 

##Step 4 – Testing Hardware 
1. Run below program to test the i2c
```
sudo i2cdetect -y 1
```
2. Sample display output
```
pi@raspberrypi ~ $ sudo i2cdetect -y 1
     0  1  2  3  4  5  6  7  8  9  a  b  c  d  e  f
00:          -- -- -- -- -- -- -- -- -- -- -- -- --
10: -- -- -- -- -- -- -- -- 18 -- -- -- -- -- -- --
20: 00 -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
30: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
40: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
50: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
60: -- -- -- -- -- -- -- -- -- -- -- -- -- -- -- --
70: -- -- -- -- -- -- -- --
```
3.This shows that I’ve got one device connected and its address is 0x18 hexadecimal.

##Step 4 – First Raspberry Pi i2c Master Python Program
1. Create a new file at raspberry home directory
```
sudo nano testi2C.py
```
2. Copy and paste below codes
```
import smbus
import time
# for RPI version 1, use “bus = smbus.SMBus(0)”
bus = smbus.SMBus(1)

# This is the address we setup in the Arduino Program
address = 0x18

def writeNumber(value):
	bus.write_byte(address, value)
	# bus.write_byte_data(address, 0, value)
	return -1

def readNumber():
	number = bus.read_byte(address)
	# number = bus.read_byte_data(address, 1)
	return number

while True:
	var = input(“Enter 1 – 9: “)
	if not var:
		continue

	writeNumber(var)
	print “RPI: Hi Arduino, I sent you “, var
	# sleep one second
	time.sleep(1)

	number = readNumber()
	print “Arduino: Hey RPI, I received a digit “, number

```

3.Run the code
```
sudo python testi2C.py
```
