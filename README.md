# Weird-HA

## Installing HomeAssistant
Taken from [this](home-assistant-china.github.io/docs/installation/raspberry-pi) site, I wanted to install Home Assistant on a raspberry pi I had running on my pegboard without needing to reinstall the os.

Assuming you have an os installed you need python, it's virtual environment and packagemanager installed:
```
$ sudo apt install python3 python3-venv python3-pip
```

Then add a user called 'homeassistant' and make him some folders:
```
$ sudo useradd -rm homeassistant
$ cd /srv
$ sudo mkdir homeassistant
$ sudo chown homeassistant:homeassistant homeassistant
```
Then we start acting as this user:
```
$ sudo su -s /bin/bash homeassistant
$ cd /srv/homeassistant
$ python3 -m venv .
$ source bin/activate
```
We then install and run HomeAssistant:
```
$ pip3 install homeassistant
$ hass
```
Then open a browser to '[your pi ipaddress]:8123', and hopefully you will have HomeAssistant running.
If it complains about "josepy" then run([source](github.com/home-assistant/core/issues/139260)):
```
$ pip install josepy==1.15.0
```
Now lets make it a service that runs at startup ([source](community.home-assistant.io/t/autostart-using-systemd/199497)), create the file '/etc/systemd/system/home-assistant@homeassistant.service' with the following content:
```
[Unit]
Description=Home Assistant
After=network-online.target

[Service]
Type=simple
User=%i
WorkingDirectory=/home/%i/.homeassistant
ExecStart=/srv/homeassistant/bin/hass -c "/home/%i/.homeassistant"
RestartForceExitStatus=100

[Install]
WantedBy=multi-user.target
```
Then we reload systemd, add the service to start at boot time and then start it:
```
$ sudo systemctl --system daemon-reload
$ sudo systemctl enable home-assistant@homeassistant
$ sudo systemctl start home-assistant@homeassistant
```

## Using Sonoff Zigbee 3.0 USB Dongle (Plus)
The 'homeassistant' user might have to be in the dialout group for this to work
```
sudo adduser homeassistant dialot
```
(then restart the pi)

The integration should be visible as a integration in "http://[your pi ipaddress]:8123/config/integrations/dasboard", if not press add integration in the lower right corner and search for zigbee then it might show up. If you are trying to find the device in linux, it does show up as "Silicon Labs CP210x UART Bridge" and should be reachable through /dev/ttyUSB[serial port number].

