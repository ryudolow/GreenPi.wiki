Sources: [http://ubidots.com/docs/devices/raspberrypi.html](http://ubidots.com/docs/devices/raspberrypi.html)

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
3.End