## Installation instructions for FreeBSD (e.g. TrueNAS) deployment:

File locations when installed on FreeNAS jail:

Python script: 
`/usr/local/share/ca350/bin`
Daemon config file: 
`/usr/local/etc/rc.d/ca350`

1. The following packages are needed:
`sudo pkg install python3-pip python3-yaml`
2. Create directory for the application `/usr/local/share/ca350/bin/` and copy `src/ca350.py` script to it
3. Copy the src/config.ini.dist to /usr/local/share/ca350/bin/config.ini and update as required (serial port and MQTT server mainly)
4. Create virtual environment: 
`python3 -m venv /usr/local/share/ca350/`
5. install packages in the venv:
```
source /usr/local/share/ca350/bin/activate.csh
sudo pip3 install paho-mqtt==1.6.1 pyserial
deactivate
```
6. Copy rc.d/ca350 script to the directory:
`/usr/local/etc/rc.d/`
7. Enable the service:
`service ca350 enable`
8. Start the service
`service ca350 start`