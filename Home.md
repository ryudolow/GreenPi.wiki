# Welcome to the GreenPi wiki!


# A) Setup Raspberry PI 2 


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
3. Ctrl-X, Return to save.
4. Make the script executable
```
sudo chmod 755 launcher.sh
```
5. Test the launch Script. The python script is supposed run.
```
sudo sh launcher.sh
```
6. Navigate back to your home directory:
```
cd
```
7. Add logs directory at home directory
```
mkdir logs
```
8. Add to your crontab
crontab is a background (daemon) process that lets you execute scripts at specific times. It's essential to Python and Raspberry Pi. The details are confusing, as is often the case with Linux. Once I got the hang of the format, I've found it to be incredibly easy to use.
```
sudo crontab -e
```

9. Now, enter the line:
```
@reboot sh /home/pi/bbt/launcher.sh >/home/pi/logs/cronlog 2>&1
```
10. Unplug the power or just type in:
```
sudo reboot
```
11. If it doesn't work, check out the log file:
```
cd logs
```
```
cat cronlog
```

# B) Setup Arduino Uno

 