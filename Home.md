# Welcome to the GreenPi wiki!


# Setup Raspberry PI 2 


##Launch Python script on startup
source: http://www.instructables.com/id/Raspberry-Pi-Launch-Python-script-on-startup/

1. Create a script
``sudo nano launcher.sh
``
2. Enter the script in the program
#!/bin/sh
# launcher.sh
# navigate to home directory, then to this directory, then execute python script, then back home
```
cd /
cd home/pi/bbt
sudo python bbt.py
cd /
```

# Setup Arduino Uno

 