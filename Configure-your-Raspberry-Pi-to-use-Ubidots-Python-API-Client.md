Sources: http://ubidots.com/docs/devices/raspberrypi.html

# Step 1 - Configure Raspberry Pi 2
1.Let’s make sure your device is up to date so that it has the latest python tools (be aware that this will take a while) Note: Please make sure raspberry pi eth0 IP address is not static in the process. My update was halt because of static IP address. It took me a while to figure out the problem.
```
sudo apt-get update
sudo apt-get upgrade
```
2.Download the pip installer and install Ubidots’ Python library
```
sudo apt-get install python-setuptools
sudo easy_install pip
sudo pip install ubidots
```
# Step 2 - Setup a test Variable in Ubidots
1.Create new ubidots account

2.As a logged in user navigate to the “Data” tab. Create a Data Source by clicking on the orange icon on the right. Then create a variable within that Data Source. Take note of the variable’s ID to which you want to send data. For this example we’ll use a variable with the ID: “7fj39fk3044045k89fbh34rsd9823jkfs8323”. Take note of your API key.

3.Create a variable by provide the name and unit. Take note of the id: "521d792df91b2816f35c8587"

# Step 3 - Send data to Ubidots
1.Create a new python file
```
sudo nano ubi-testTransmitt.py
```
2.Copy below source code
```
from ubidots import ApiClient
import random

#Create an "API" object
api = ApiClient("7fj39fk3044045k89fbh34rsd9823jkfs8323")

#Create a "Variable" object
test_variable = api.get_variable("521d792df91b2816f35c8587")

#Here is where you usually put the code to capture the data, either through your GPIO pins or as a calculation.We'll simply put a random value here:
test_value = random.randint(1,100)

#Write the value to your variable in Ubidots
test_variable.save_value({'value':test_value})
```
3.Run the program
```
sudo python ubi-testTransmitt.py
```
4.You should be able to view see the updated graph of sensors.
![](http://ubidots.com/docs/_images/raspi-post.png)
