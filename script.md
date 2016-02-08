# The install script

### Step 1: Get a barebones Raspbian on to the SD card.  

You can of course install another flavour of Linux on your Raspberry Pi if you prefer, but these instructions will assume Raspbian.
- Download the latest Raspbian release : [here](https://github.com/debian-pi/raspbian-ua-netinst/releases/latest)
- Unzip the downloaded file
- Insert and format your SD card as FAT32 (MS-DOS on Mac OS X) and extract the installer files in the root of the freshly formatted filesystem.
- Insert the SD card from your PC into your Raspberry Pi. You can just power on your Pi and cross your fingers.  The activity LED shoud start blinking
- Wait for about 15 minutes, while Raspbian downloads and installs itself
- Find out the IP address of your Raspberry Pi
- Login via SSH : `ssh -l root <raspberry ip address>`  and use the default password `raspbian`
- Set new root password: `passwd`
- Configure your default locale: `dpkg-reconfigure locales`
If you get these annoying `perl: warning: Setting locale failed` errors. Do `nano /etc/default/locale` and add `LANGUAGE=en_US:en` & `LC_ALL=en_US.UTF-8` lines to the file.  Or the locale of your chosing.
You  might need to reboot for these errors to stop appearing.
- Configure your timezone: `dpkg-reconfigure tzdata`
- Optional: `apt-get install raspi-copies-and-fills` for improved memory management performance.
- Optional : `apt-get install raspi-config && raspi-config` if you want to expand your filesystem to use the full capacity of the SD card and to overclock your Raspberry Pi.  You will be asked to reboot for the changes to take effect
- Recommened : install nano editor : `apt-get install nano` (or alternatively use editor or pico)
- Let's set a hostname : `nano /etc/hosts`  and change `127.0.1.1 pi` into `127.0.1.1 LittlePrinterPi` (or whatever you like).  And `nano /etc/hostname` to change `pi` to `LittlePrinterPi` , finally do `sh /etc/init.d/hostname.sh`
If you want to use a simple domain name like `litteprinterpi.local` do a `apt-get install avahi-daemon`  This way, we won't have to try to find out the Pi's new IP address when it changes.

### Step 2: Use the install script to get everything up and running:

Copy paste this and run it as root: 

```
wget https://github.com/beyondio/LittlePrinterPi/releases/download/v0.1-alpha.1/LittlePrinterPi.sh -N -P /tmp/ && source /tmp/LittlePrinterPi.sh && rm /tmp/LittlePrinterPi.sh
```

The script will install Sirius in `/opt/sirius` by default

This will take ... ages ... and will show lots of warnings, which we'll ignore for now.  
When the script is finished, it will ask to delete itself.

### Step 3: Starting Sirius

Contrary to the pre-made image, Sirius will not start on boot.
To get it up and running do:
```
cd $SIRIUS_PATH
```
```
workon lpenv
```
```
honcho start
```

What you should see:
```
web.1  | [2016-01-19 06:17:55 +0000] [42169] [INFO] Starting gunicorn 19.1.1
web.1  | [2016-01-19 06:17:55 +0000] [42169] [INFO] Listening at: http://0.0.0.0:5000 (42169)
web.1  | [2016-01-19 06:17:55 +0000] [42169] [INFO] Using worker: flask_sockets.worker
web.1  | [2016-01-19 06:17:55 +0000] [42172] [INFO] Booting worker with pid: 42172
web.1  | --------------------------------------------------------------------------------
web.1  | DEBUG in webapp [<path>]:
web.1  | Creating app.
web.1  | --------------------------------------------------------------------------------
web.1  | DEBUG:sirius.web.webapp:Creating app.
web.1  | DEBUG:geventwebsocket.handler:Initializing WebSocket
web.1  | DEBUG:geventwebsocket.handler:Validating WebSocket request
```

Now you can follow [hako's guide](https://gist.github.com/hako/f8944cfa7b8fb8115f6d#step-5) from Step 5 and onwards to connect your Little Printer to you LittePrinterPi and start printing.