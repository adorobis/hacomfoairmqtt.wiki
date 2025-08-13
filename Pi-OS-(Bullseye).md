With very little knowledge in Linux or Python I needed quite some time to get this running, thanks a lot to adorobis, dapolux and many other contributors!

My setup is a dedicated Pi Zero W running Pi OS with a RS232 to USB adapter which is publishing the Comfoair MQTT data to the MQTT-broker.

I tried to follow [this beginner’s guide from Dapolux](https://community.home-assistant.io/t/zehnder-comfoair-ca350-integration-via-serial-connection-rs232-and-mqtt/173243/33?page=12) from 2021 and found out that some things must have changed in Pi OS or linux packages over the years, this is what worked for me.

So this is my August 2025 version of the Hacomfoairmqtt installation:

I started with a clean install of PI OS legacy (bullseye) 32 bit on my PI Zero W uisng Pi Imager. Might work with later versions as well, but I ran into some issues with python there. In Pi Imagers options, set Wifi and a user for ssl.

Then:

sudo apt-get update
sudo apt-get upgrade

sudo apt-get install python3-pip python3-yaml python3-serial

python3 -m pip install python-etcd
python3 -m pip install pyserial

(this is probably unnecessary as paho-mqtt is pulled from github in the next step:)

python3 -m pip install paho-mqtt==1.6.1

sudo apt install git

sudo git clone --depth 1 -b v1.6.1 [GitHub - eclipse-paho/paho.mqtt.python: paho.mqtt.python](https://github.com/eclipse/paho.mqtt.python)
cd paho.mqtt.python
sudo python3 setup.py install

(get hacomfoairmqttt files from GitHub, files ca350.py and config.ini are necessary in /usr/local/share/ca350/bin/config.ini):
sudo mkdir /usr/local/share/ca350
sudo git clone [GitHub - adorobis/hacomfoairmqtt: Home Assistant integration for ComfoAir 350 device via serial communication and MQTT](https://github.com/adorobis/hacomfoairmqtt/) /usr/local/share/ca350/bin/
sudo cp /usr/local/share/ca350/bin/src/ca350.py /usr/local/share/ca350/bin/
sudo cp /usr/local/share/ca350/bin/src/config.ini.dist /usr/local/share/ca350/bin/config.ini

(to look-up serialport device id:)
ls /dev/serial/by-id #to look-up Serialport device id

(in config.ini change SerialPort, MQTT-Server, user and Password for MQTT-Broker and save (Ctrl + O, Ctrl + X)
sudo nano /usr/local/share/ca350/bin/config.ini

(serialport with my RS 232 adapter:)
SerialPort=/dev/serial/by-id/usb-1a86_USB_Serial-if00-port0

'start the script and check:
sudo python3 /usr/local/share/ca350/bin/ca350.py

'break script with Ctrl + Z

'Last step on the raspberry, create a service to enable the automatic start at each boot.
'Create the file:
sudo nano /etc/systemd/system/comfoair2mqtt.service

'paste (slightly different from dapolux version)
[Unit]
Description=comfoair2mqtt
After=network.target

[Service]
ExecStart=sudo python3 /usr/local/share/ca350/bin/ca350.py
WorkingDirectory=/usr/local/share/ca350/bin/
StandardOutput=inherit
StandardError=inherit
Restart=always
RestartSec=5
User=root

[Install]
WantedBy=multi-user.target
'end of paste

sudo systemctl daemon-reload
sudo systemctl enable comfoair2mqtt.service
sudo systemctl start comfoair2mqtt.service

That did the trick for me.