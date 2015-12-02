# Welcome to the GreenPi wiki!


# Setup Raspberry PI 2 


##Launch Python script on startup
source: http://www.instructables.com/id/Raspberry-Pi-Launch-Python-script-on-startup/

1. At the home directory, create a shell script
```
sudo nano launcher.sh
```
2. Enter the script in the program
```
#!/bin/sh
# launcher.sh
# navigate to home directory, then to this directory, then execute python script, then back home
cd /
cd home/pi
sudo python ubidotsClient.py
cd /
```
3. Cntl-X, Return to save.
4. Make the script executable
```
sudo chmod 755 launcher.sh
```
5. Test the launch Script. The python script is supposed run.
```
sudo sh launcher.sh
```

# Setup Arduino Uno

 