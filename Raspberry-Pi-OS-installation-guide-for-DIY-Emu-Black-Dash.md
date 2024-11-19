**`All texts with grey background are commands to command line`**
## Hardware:
* Raspberry Pi 4 4Gb
* SanDisk Extreme Pro UHS-I U3 64GB microSD card OS install
## Download and install Raspberry Pi Imager
* Install Raspberry Pi OS Lite (64-bit). Bookworm version is installed in my case 
## After initial setup of the OS use command: `sudo raspi-config`
* From System Options enable autologin to console and Wlan, if Ethernet isn’t used
* From Interface Options enable SPI and i2c
* You can also enable SSH-connection, so you can copy paste to command line. [Here is a guide for SSH-connection](https://www.onlogic.com/eu/blog/how-to-ssh-into-raspberry-pi/) (mouse right click to paste to command line in Putty)
## Upgrade everything
`sudo apt update`

`sudo apt upgrade`
## Install needed packages for OpenGL support and Git
`sudo apt install libegl-dev git`
## Install needed Python packages
`sudo apt install python3-pygame python3-dev python3-pip`
## Clone Git repository
`git clone https://github.com/valtsu23/DIY-Emu-Black-Dash Dash`
## Virtual environment setup
`python3 -m venv py_venv`

Now we need to edit text file with Nano, so that our virtual environment sees system packges: 

`nano py_venv/pyvenv.cfg`

On second line there is a text ”include-system-site-packages = false”. Replace ”false” with ”true” ctrl + x and then y to save and exit. Activate virtual environment: 

`source py_venv/bin/activate`

## Install packages to virtual environment with pip
`pip install Adafruit-Blinka adafruit-circuitpython-neopixel`

`pip install spidev rpi-hardware-pwm python-can psutil`
## Edit system configuration parameters
`sudo nano /boot/firmware/config.txt`

If there line starts with # then the line is disabled, if there is no hashtag, then it’s enabled. Make sure there lines are enabled: 
* dtparam=i2c_arm=on
* dtparam=spi=on
* dtparam=vc4-kms-v3d

**Add these lines to end of the file to add hardware support for used devices**
1. dtoverlay=gpio-poweroff,active_low=1,inactive_delay_ms=0,gpiopin=22
2. dtoverlay=mcp2515-can1,oscillator=16000000,interrupt=25
3. dtoverlay=pwm
4. dtoverlay=goodix

**Describtions for above**
1. Power relay
2. Can Bus chip
3. Hardware pwm for screen backlight control
4. Display touchscreen support

**If you want you can speed up the boot by adding or modifying these lines**
* initial_turbo=20
* disable_splash=1
* dtoverlay=disable-wifi
* dtoverlay=disable-bt
* camera_auto_detect=0
* display_auto_detect=0
* auto_initramfs=0

## Edit dash.py file
`nano Dash/dash.py`

**Modify line 21 and add your user name**
## Enabling auto start of the dash.py program
`nano .bashrc`

**Add these lines to end of the text:**
* source py_venv/bin/activate
* sudo -E PATH=$PATH python3 Dash/dash.py
* deactivate
## If you are using DS3231 real time clock here is a setup guide
* I found one issue with the guide above, when installing software
* use this line instead: sudo apt-get install python3-smbus i2c-tools
## Some tips for faster boot time
**Disable services you don’t need**

`sudo systemctl disable NetworkManager-wait-online`

`sudo systemctl disable networking`

`sudo systemctl disable ModemManager`

`sudo systemctl disable raspi-config`

`sudo systemctl disable rpi-eeprom-update`

**Make the kernel output quiet**

`sudo nano /boot/firmware/cmdline.txt`
* add text quiet after ”fsck.repair=yes” (keep everything on the same line)

**Disable stuff from bootloader configuration**

`sudo -E rpi-eeprom-config --edit`

**Add lines:**
* NET_INSTALL_ENABLED=0
* NET_INSTALL_KEYBOARD_WAIT=0

## Overclock Raspberry pi 4 (this will void warranty)
`sudo nano /boot/firmware/config.txt`

**Disable line**
* arm_boost=1

**Add these lines**
* arm_freq=2100
* gpu_freq=750
* over_voltage=6

**Boot time to functional dash without overclocking was 20s. With overclocking 18s.**
## References
* https://learn.adafruit.com/python-virtual-environment-usage-on-raspberry-pi/overview
* https://github.com/raspberrypi/firmware/tree/master/boot/overlays
* https://himeshp.blogspot.com/2018/08/fast-boot-with-raspberry-pi.html