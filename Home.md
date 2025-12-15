
This WiKi is long and detailed, for a shorter / simpler version you can read the document pages of the main page [here](https://aqualinkd.github.io/docs/)

# AqualinkD WiKi


* [Hardware - Computer](#computer)
* [Hardware - Connecting RS485 to control panel](#RS485)
* [Hardware - AqualinkD HAT](#Aqualinkd-HAT)
* [Simple Install AqualinkD](#SimpleInstall)
* [Installing AqualinkD](#Install)
* [Make AqualinkD](#Make)
* [Upgrading AqualinkD to latest release](#Upgrade)
* [AqualinkD Docker container](#Docker)
* [Notes on Aqualink PDA only (non RS panels)](#PDA)
* [Supported protocols (before you configure)](#Aqualink-Protocols)
* [AqualinkD service configuration](#Configuration)
* [AqualinkD serial logging](#Serial-Logger)
* [AqualinkD WEB UI configuration](#Web-Config)
* [AqualinkD Scheduler](#Scheduler)
* [AqualinkD Manager](#AQManager)
* [AqualinkD Log](#Log)
* [Common Problems](#Common-Problems)
* [Notes on Panel versions & protocols](#Panel-Version-and-Protocols)
* [RS485 protocol, wiring & adapters](#RS485-adapters)
## Optional automation hub integration
* [Apple HomeKit configuration](#HomeKit)
* [Domoticz configuration](#Domoticz)
* [HASSIO configuration](#HASSIO)
* [Meteohub configuration](#Meteohub)
* [Generic configuration (Alexa, Google, Smartthings etc)](#Generic)
* [API configuration](#API)
* [MQTT configuration](#MQTT)
## Debug & Supporting optional equipment
* [AqualinkD debugging & logging](#AqualinkD-debugging)
* [How to log RS485 information for supporting optional equipment](#RS485-Logging)


# Computer
## Hardware - Computer<a name="computer"></a>

### TL;DR
* Recommended computer / SBC 
  * Radxa Zero 3W (with eMMC), Base model with 8gb eMMC / 1gb mem is more than enough
     - or 
  * Raspberry Pi Zero (with RO root file system)
* Recommended RS485 Interface & Power. 
  * [AqualinkD-Hat](https://github.com/chrisdaun/pi-zero-serial-hat)
    - or
  * [FTDI USB-RS485-WE-1800-BT](https://www.amazon.com/gp/product/B01HI9CMT2/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B01HI9CMT2&linkCode=as2&tag=aqualinkd-20&linkId=3df06631e1294f62257208f912951b1d)  

#### Details
Raspberry Pi Zero is the perfect device for this software but any Linux device with a USB connection will also work.  AqualinkD comes pre-compiled for Raspberry PI, but all the source is available and designed to be compiled on any Linux based OS with no external dependencies, making it very simple for compiled for any Linux device. Even if you have never compiled anything before. It's been tested on a myriad of different devices, so if your preference is something other than a Raspberry Pi Zero you will be fine as long as it can run Linux.

All Raspberry PI's are inherently unstable devices to be running 24/7/365 in default Linux configurations. This is due to the way the hardware address the CF card, a power outage will generally cause CF card corruption. Pi 4 have addressed the hardware limitation, more recent version of RaspberryOS have overcome this for all Pi version. But CF card corruption can always cause issues

To make this extremely stable installation, recommendation is to use what is called a "read only root" installation of Linux. Converting Raspbian to this is quite simple but will require some Linux knowledge. There are two methods; one uses overlayfs and if you are not knowledgeable in Linux this is the easiest option. There are a some downsides to this method on a PI, so my preferred method is to simply use tmpfs on it's own without overlayfs on top, this is easier to setup initially, but will probably require a few custom things to get right as some services will fail. Once you are up and running you should research this topic. My Pi Zero running AqualinkD has been running like this 24/7/365 for over 8 years without one failure or CF corruption. There are plenty of resources and even some scripts that will do everything for you.  Below are two links that explain the process. 

[Good overlayfs tutorial on PI Forums](https://www.raspberrypi.org/forums/viewtopic.php?t=161416)
[My preferred way to impliment](https://hallard.me/raspberry-pi-read-only/)

If your hardware supports booting of anything other than a CF card (like the Pi 3), I strongly suggest you use that options with some form of SSD as it's a lot easier then RO Root described above.

Outside of Raspberry SBC's, their are many manufactures who have incorporated eMMC (like SSD chip) into their SBC's, these overcome all the issues listed above and are far more stable, but usually don't come with such a mature OS like Raspbery.
Radxa Zero3 is one such device, it combines Raspberry Zero device footprint with eMMC.

#
# RS485
## Hardware - Connecting RS485 to control panel<a name="RS485"></a>

You will need a RS485 interface. 
* [AqualinkD Serial Hat](https://github.com/chrisdaun/pi-zero-serial-hat) is open source hardware designed specifically for this purpose. It will power the SBC and provide RS485 connection all from the Jandy RS485 wiring.
* For off the shelf hardware, you can use USB2RS485 adapter [This one is highly recommended](https://www.amazon.com/gp/product/B01HI9CMT2/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B01HI9CMT2&linkCode=as2&tag=aqualinkd-20&linkId=3df06631e1294f62257208f912951b1d). 
* For more information on adapters and RS485 wiring [click here for RS485 overview and adapters](#RS485-adapters).  

The adapter connects the computer running AqualinkD to the RS485 interface used by your pool equipment. There for a wired connection between the adapter and control panel (or power center) is needed. The best place to tap into these RS485 wires is
1) If you have an inside controller / keypad mounted on your wall this is usually the best place, 
2) if not, the outside control panel is the next best place).

<!--
The simplest configuration is to connect the data + and data - from the USB2RS485 adapter to the data + and data - lines of the RS485 interface of any piece of pool equipment.  Some USB adapters will have 3,4 or 6 connections, the 3rd is for ground, This can be important or problematic depending on your specific install, and the 4th power should generally not be used a USB2serial adapter. Standard RS485 pool equipment cable is 4 wires, (Data + & - and Power + & Ground -).
The wire colors will depend on your installation, and label colors have changed over the years so it is hard to tell you exactly what colors to connect to.  You should get your pool equipment manual and check but below is the most common information.
The control panel will have a 4 post connector at the top right, (some will have 2). This is the RS485 interface.  
-->
The wire colors will be labeled.  This is usually (Green, Yellow, Black, Red).

![](https://raw.githubusercontent.com/wiki/sfeakes/AqualinkD/panel-jandy.png)


If your particular installation follows the jandy wiring colors, you want the Yellow & Black wires, (Pin 2 & Pin 3), connect these to your RS4852USB adapter data pins.  You can always pick these wires up from any wired control panel inside your house.
Pins are usually as follows

| RS Panel | Description | USB Adapter | RS485 Hat
| --- | --- | --- | ---
| Pin #1 Red | Power + | Do not connect | Pin #1 (+)|
| Pin #2 Black | Data + | A | Pin #3 (A)
| Pin #3 Yellow | Data - | B | Pin #4 (B)
| Pin #4 Green | Ground | Do not connect | Pin #2 (-) |

### Note on wire.
The wire and connections are very critical to getting a clean signal, if you get a lot of "checksum errors" in the logs this is usually due to wiring problems.
<!--
Recommended wire is 24AWG twisted pair. Complete info is in below paragraph taken from [RS Cable Selection](http://www.bb-elec.com/Learning-Center/All-White-Papers/Serial/Cable-Selection-for-RS422-and-RS485-Systems/Cable-Selection-for-RS-422-and-RS-485-Systems.PDF)
-->
Recommended wire is 24AWG twisted pair. Complete info is in below paragraph taken from [RS Cable Selection](https://www.advantech.com/en/resources/white-papers/2fa5d163-b82f-4f3d-b19a-4cd8dac0b9b0)
* Amazon has appropriate cable in correct color [here](https://www.amazon.com/4-Conductor-Wire-Insulation-NAC-Cables/dp/B013QW5EA4/)
* Amazon incorrect color but better price [here](https://www.amazon.com/Conductor-Electrical-Stranded-Extension-Automotive/dp/B0CFJXMDT3/?th=1) 
* Homedepot has security cable of same spec, but is not the correct color [here](https://www.homedepot.com/p/Southwire-By-the-Foot-22-4-Gray-Stranded-CU-CL3R-Shielded-Security-Cable-57572499/204725191)

Specifications.<br>
The RS-422 specification recommends 24AWG twisted pair cable with a shunt capacitance of 16 pF per foot and 100 ohm characteristic impedance. While the RS-485 specification does not specify cabling, these recommendations should be used for RS-485 systems as well.

#
## AqualinkD HAT<a name="Aqualinkd-HAT"></a>

$\textcolor{red}{\textsf{WARNING  Never plug the HAT into the RS485 connector while also powering the SBC through another source (like USB power).}}$
<br> 
Like any device, trying to power it from two separate sources will end up in something bad happening. If you want to power the SBC via USB while also connected to the RS485 bus, simply remove the 2 power wires (+ & -) from the RS485 terminal block.

If you are using the AqualinkD hat, this uses GPIO pins 8 and 10 for the serial connection. On a Raspberry Pi this is simple to setup, but can get complicated on other OS's and Boards.

Raspberry Pi is special in that it uses it's own bootloader and is very sophisticated / specific to the Pi. 

On Raspberry Pi (auto).
* Run `sudo raspi-config`
  * Navigate to `Interface Options`, Select `Serial Port`
    * Disable login shell over serial
    * Enable Serial hardware

On Raspberry Pi (manual).
* Edit `/boot/config.txt`
  * add line `enable_uart=1`
* Edit `/boot/cmdline.txt`
  * Remove the part of the bootup line that has `console=serial0,115200`, this can be replaced with `console=tty1` or equiv.

Reboot and you will end up with a device `/dev/ttyS0` that you can use as your serial port `serial_port=/dev/ttyS0` in `aqualinkd.conf`

Note Some Raspberry Pi boards (Like CM4 / Pi4) seem to have some bluetooth issues interfering with serial port, if you get any issues please try the below.<br>

Add `dtoverlay=disable-bt` to `/boot/config.txt`<br>
`sudo systemctl stop ModemManager`<br>
`sudo systemctl disable ModemManager`

<br><br>

On any other SBC / OS (That I know of) you will need to do multiple things. 
* Disable U_BOOT waiting for input.
  * All use `U_BOOT` or something similar as a generic bootloader. By default this will print out boot options in a serial terminal `ie Select 1 to boot Linux, 2 to boot Linux in X mode`, and will pause for X seconds waiting for user input, if no input is detected, it will continue with normal boot. (BTW, This is usually why other SBC's take longer to boot than a Pi). Since your serial is connected to the RS485 cables of the Jandy Control panel, it will detect input (while garbage) and just sit their indefinably. So first thing to do is look at how to turn off this on your specific SBC / OS.
* Kernel Debug / Console
  * Most OS's will also use this TTY serial after the bootloader for debug or other system messages. Again you need to turn this off for your selected OS.  This will confuse both Jandy and AqualinkD.  Hint if it kind-a looks like it's working but you get a ton of bad packet messages, this is probably the cause.
* Enable UART overlay
  * You will need to enable the specific UART for the GPIO chip your board has.  Again, this is specific to OS / SBC. Usually their is a config tool to do this. Basically all that tool does is edit the appropriate boot file and add a line like `fdtoverlays  /boot/dtbo/rk3568-uart2-m0.dtbo`

* How to do all of the above, will depend on SBC and OS, you should search those forums as it's a normal thing to do. 


The aqualinkd-radxa repo has a script to do this for you on the Radxa OS.<br>
Once you have done the steps above you should end up with a device /dev/ttyS? (? = 0, 1, 2 or 3), depending on the GPIO setup of your board.
* Raspberry Pi is ttyS0
* Radxa is ttyS2
* Banana Pi Zero is ttyS3

Other service that might interfere with the HAT are.
* agetty

Below commands will turn that off (Change ttyS0 to what's appropriate for your system)
```
systemctl status serial-getty@ttyS0.service
systemctl stop serial-getty@ttyS0.service
systemctl disable serial-getty@ttyS0.service
systemctl mask serial-getty@ttyS0.service
```

To see / check what process are using the serial port you can use the below command. If anything other that AqualinkD is listed, turn it off.
```
sudo lsof /dev/ttyS0
``` 

#
## USB Device on RaspberryPi / Linux computer

Connect the USB2RS485 adapter to your RaspberryPI and find out the USB port. 
Run the below command to make sure the Linux kernel recognizes the adapter.
```
dmesg | grep usb

This should output something similar to below
...
[    1.643842] usb 1-1: Product: FT232R USB UART
[    1.646974] usb 1-1: Manufacturer: FTDI
[    1.649988] usb 1-1: SerialNumber: A50285BI
.....
[   11.227839] usb 1-1: Detected FT232RL
[   11.414036] usb 1-1: FTDI USB Serial Device converter now attached to ttyUSB0
```
Notice the last line, that is your device, add `/dev/` to it for complete path `/dev/ttyUSB0` 

Check and make sure you are getting something from the USB device.
```
sudo -s eval 'stty raw -echo < /dev/ttyUSB0; cat -vte /dev/ttyUSB0'
```
That should give you lots of junk and a few words like below:
```
^C^@JANDY AquaLinkRSp^P^C^@^P^B^@^A^@^@^S^P^C^@^P^B*^@<^P^C^P^B^H^B^@^@^@^@^@^\^P^C^@^P^B^@^A^@^@^S^P^C^P^B$
^B^@^@^@^@^@^^^P^C^@^P^B^@^A^@^@^S^P^C^@^P^B`^@r^P^C^P^B^H^B^@^@^@^@^@^\^P^C^@^P^B^@^A^@^@^S^P^C^P^B$
^B^@^@^@^@^@^^^P^C^@^P^B^@^A^@^@^S^P^C^@^P^B+^@=^P^C^P^B^H^B^@^@^@^@^@^\^P^C^@^P^B^@^A^@^@^S^P^C^P^B$
^B^@^@^@^@^@^^^P^C^@^P^B^@^A^@^@^S^P^C^@^P^B`^@r^P^C^P^B^H^B^@^@^@^@^@^\^P^C^@^P^B^@^A^@^@^S^P^C^P^B^H^C^@ AIR TEMP 87M-_F  c^P^C^@^P^B^@^A^@^@^S^P^C^P^B$
^B^@^@^@^@^@^^^P^C^@^P^B^@^A^@^@^S^P^C^@^P^B8^@J^P^C^P^B^H^B^@^@^@^@^@^\^P^C^@^P^B^@^A^@^@^S^P^C^P^B$
```

If you get this far, things are looking good.  Go to installing AqualinkD.

#
# Simple Install<a name="SimpleInstall"></a>
## Simple install; trust everything
<!--
If you are using a raspberry PI with Raspbain you can simply use the below to install. 
Install first time. (This installs a script to your machine, and executes it)
```
cd ~
curl -s https://raw.githubusercontent.com/sfeakes/AqualinkD/master/extras/aqua.sh -o aqua.sh && chmod 755 aqua.sh && ./aqua.sh release
```

Once you have run the above there will be a script in your home directory `aqua.sh` this is what you run from now on to perform upgrades.

```
~/aqua.sh release      <- Download & install latest AqualinkD stable release.
~/aqua.sh latest       <- Download & install latest AqualinkD version. (development release)
~/aqua.sh force_latest <- Force latest option (don't run any version checks)
~/aqua.sh install      <- Install to local filesystem, (config files will no be overwritten)
~/aqua.sh clean        <- Remove everything, including configuration files

```
-->
If you are using a raspberry PI with Raspbain (or equivelent) you can simply use the below to install. 
Install first time, or to upgrade existing AqualinkD installation. 

```
curl -fsSL https://install.aqualinkd.com | sudo bash -s -- latest

  -or- 

curl -fsSL https://raw.githubusercontent.com/aqualinkd/AqualinkD/master/release/remote_install.sh | sudo bash -s -- latest
```

The script downloads the latest version from github AND installs to your filesystem, sets AqualinkD as a daemon to stat at runtime.<br>
MAKE SURE TO CONFIGURE AQUALINKD PROPERLY.

There are plenty of other options you can pass the install script to install latest development release or a specific version, use the below to list them
```
curl -fsSL https://install.aqualinkd.com | sudo bash -s -- help
```

#
# Install
## Installing AqualinkD<a name="Install"></a>

* Get a copy of the repo using git.<br>
```
sudo apt-get install git
cd ~
mkdir software
cd software
git clone https://github.com/sfeakes/AqualinkD.git
```

* There is a chance the pre-compiled binary will run. 
* try to run it with :-
    * `sudo ~/software/AqualinkD/release/aqualinkd -d -c ~/software/AqualinkD/release/aqualinkd.conf`
* If it runs but gives you errors, this is good! you can simply install and configure. 
    * `sudo ~/software/AqualinkD/release/install.sh`
    * Go to configure section [AqualinkD service configuration](#AqualinkD)

* If it faild to run with some form of error on the binary file you'll need to build a new one. If you do not have a build environment, please see [Make section](#make) before running the below

```
cd ~/software/AqualinkD
make clean
make
sudo make install
```
* Go to configure section [AqualinkD service configuration](#AqualinkD)

* edit `/etc/aqualinkd.conf` to your setup
* Test everything works :-
    * `sudo aqualinkd -d -c /etc/aqualinkd.conf`
    * point a web browser to the IP of the box running aqualinkd
* If all is good enable as service
    * sudo `systemctl start aqualinkd`

#
# Make
## Make AqualinkD<a name="make"></a>

Makefile should be self explanatory.

You need to install linux dev tools
`sudo apt install build-essential` before running make.

As of V2.3.3 AqualinkD uses systemd journal for logging, so to build with everything enabled you need to install libsystemd, the following will install that for you. (This is only needed to build, not run)
`sudo apt-get install libsystemd-dev`. Alternatively you can disable aqmanager and AqualinkD will use syslog for logging. To do this edit the Makefile and set AQMANAGER to false (from true). Around line 16 `AQ_MANAGER = false`



#
# Upgrade
## Upgrading AqualinkD<a name="Upgrade"></a>

Version 2.6.2 or AqualinkD introduced self-upgrade process, simply to to aqmanager and hit the update button.
If you installed AqualinkD using the automated process, simply run that again. [Simple Install AqualinkD](#SimpleInstall)

If you installed AqualinkD using the above manual process you can upgrade AqualinkD to the latest version with these commands.

```
cd ~/software/AqualinkD
git pull
sudo ./release/install.sh
```

#
# Docker
## AqualinkD Docker container <a name="Docker"></a>

First. A container is NOT the prefered way to install AqualinkD, their are none on the usual advantages that a container can provide that relate to AqualinkD, with one exception :- You don't want to run AqualinkD on a device like a Pi.<br>
So if your setup means you can run your RS485 cables to a machine / server, or you want to use a wifi RS485 adapter then this is a good option.

Since AqualinkD needs to be compiled for the target machine architecture and I am not a fan of using emulation inside or for a Docker (Discussion for a different place), if one of the official containers does not suit you target machine architecture, it's recommended you build one. This however does not mean that install is any different from a usual docker deployment, just the fist time the container is run, it will take a little longer as it will be built on and for your host machine.

AqualinkD prebuilt containers [`here`](https://hub.docker.com/r/sfeakes/aqualinkd/tags) are for the following
* ARM64 Any Raspberry Pi running a 64bit OS, Apple M1/2, many other ARM devices. (all will be 64 bit OS)
* AMD64 Any PC running a 64 bit Linux OS.
* Anything else, please build yourself, with tools supplied it's no harder (or even different) than using an pre-build image.

AqualinkD also uses a multistage build progress, using one container to compile/build AqualinkD and a separate container to deploy AqualinkD. This is because to run AqualinkD you don't need much, but to build it you need a number of tools. So once build you should / can prune your images & volumes to save disk space.

To Deploy the container.

Simply take the docker-compose.yml from the release directory [`docker-compose.yml`](https://github.com/sfeakes/AqualinkD/blob/master/docker/docker-compose.yml) and use in the normal way for your specific setup.
Please make sure to read the details of the file below, and modify to your setup accordingly.

If using the command line:- Create a directory where you want your container to be run from, place the `docker-compose.yml` into that directory, create a sub-directory called `config`, then run `docker compose up` (or) `docker-compose up .` depending on the version of docker you have installed.  This will download all necessary images, build AqualinkD in a build container, then deploy AqualinkD into a different container, then finally run aqualinkd.  Any subsequent times you run `docker compose up .` it will simply run the AqualinkD container.
```
mkdir ~/aqualinkd
cd ~/aqualinkd
wget https://raw.githubusercontent.com/sfeakes/AqualinkD/master/docker/docker-compose.yml
mkdir config
sudo docker compose up
```
Once built and you have run it, you can clean up any of the junk used to build the image with `docker image prune`


Their are some things to note in the configuration.  
Example docker-compose.yml
```
services:
  aqualinkd:
    image: sfeakes/aqualinkd:latest                                          # <- Comment out if building
    #build:                                                                  # <- Uncomment if building                       
    #  context: https://github.com/sfeakes/AqualinkD.git#master:docker       # <- Uncomment if building 
    #  args:                                                                 # <- Uncomment if building 
    #    AQUALINKD_VERSION: v2.3.6 # Make sure to change to correct version  # <- Uncomment if building 
    #  tags:                                                                 # <- Uncomment if building
    #    - aqualinkd:v2.3.6                                                  # <- Uncomment if building
    ports:
      - "6171:80"
    volumes:
      - type: bind       # AqualinkD config directory
        source: ./config
        target: /aquadconf
        read_only: false
      - type: bind       # systemd logging
        source: /var/run/systemd/journal/socket
        target: /var/run/systemd/journal/socket
        read_only: false
      - type: bind       # systemd logging
        source: /var/log/journal
        target: /var/log/journal
        read_only: true
      - type: bind       # time
        source: /etc/localtime
        target: /etc/localtime
        read_only: true
      - type: bind       # timezone
        source: /etc/timezone
        target: /etc/timezone
        read_only: true
    devices:             # Map USB
      - "/dev/ttyUSB0:/dev/ttyUSB0"
    logging:
      driver: journald
```


#### USB device
* You need to pass the USB2RS485 device from your host to the container `/dev/ttyUSB0:/dev/ttyUSB0`, so modify that as needed. The format is `<source>:<target>`, so leave the `<target>` as /dev/ttyUSB0, that way you don't need to modify `aqualinkd.conf`, and change `<source>` to appropriate USB port on your host machine.
#### Port
* Since you have this on a server, I'll assume port 80 is used, so we are mapping port 6171 on the server to 80 on the container.  This means that to get to aqualinkd use `http://<host-ip-address>:6171` in a web browser to get to aqualinkd's web ui.  Change this to whatever you prefer.
#### Config directory
* AqualinkD needs an area for config files, that's' `./config` as per above example, but can be any directory you want, this NEEDS to be mapped to `/aquaconf` inside the container.  You don't need to worry about populating any files in this directory, AqualinkD will do this for you the first time it starts.
  * `aqualinkd.conf` This is the main configuration and will need to be edited for your specific panel.
  * `aqualinkd.schedule` This is AqualinkD scheduler, do not modify this file.
  * `config.js` (optional) if you want to customize the webui, copy this file from AqualinkD repo, place it here and modify as needed.
* Note, this is the only directory / file(s) you need to worry about when changing container versions and such, everything else is throwaway. (Unless you want to backup your container) 
#### Logging
* AqualinkD uses systemd journal for logging. Since you shouldn't really put systemd inside a container (at present, I expect this to change in the future). AqualinkD overcomes this by adding a lightweight journal to the container that really only acts as a passthrough to the hosts systemd. The volume mapping lines that contain systemd and journal do just that. These chould not need to be modified.
  * /var/run/systemd/journal/socket - is so AqualinkD can write to host journal.
  * /var/log/journal - is so AqualinkD can read the journal logs.
  * If your system does not use systemd, then you can remove these lines, but AaqualinkD management console (aqmanager) will not have any logging information.
* The `logging: driver: journald` is not for aqualinkD, it's for the container. Since we have journal, let's use it for the docker, that way your logs don't go into oblivion like many docker installs.  Simply delete if you don;t want this.
#### Keeping time
* AqualinkD needs to know the time and time zone you are in, rather than deploying all this inside the container we take it from the host machine, that's what the `localtime` and `timezone` entries are for. Again these should not need to be modified, unless your host stores this someplace else.

#### Running extra commands
* If you need to run a command inside the container before aqualinkd starts, create a file called `aqexec-pre.sh` and place it in the `/aquaconf` directory described above. An example of this would be to use SOCAT to bind a port to a device for the EW-11 WIFI module.  Example of this is here [`aqexec-pre.sh`](https://github.com/sfeakes/AqualinkD/blob/master/docker/aqexec-pre.sh)

#
# PDA
## Notes on Aqualink PDA only (non RS panels)<a name="PDA"></a>

PDA only panels are supported in AqualinkD but there are limitations :-
* Can switch devices on/off.
* Can set and read heater setpoints.
* Can set and read SWG information. 
* Freeze protect setpoints will depend on your panel version.
* Color Lights / Programming light for different modes is NOT supported; only on/off will work.
* VSP Changing RPM is not supported.
* Virtual Button / One Touch Buttons are not supported.
* It is very important to label the devices accurately in the AqualinkD configuration as to how they are actually displayed on the Real PDA.  This is the only way AqualinkD can do device mapping.
* It will be slow to turn a device on or off (~5 seconds) since the panel has to be put in programming mode.
* While the Jandy control panel can support up to 4 PDA's; it can only support one being awake at any given time. For this reason AqualinkD will go into sleep mode ASAP to let other PDA's work. It will wake every 30 seconds to poll for any device changes, and will wake at any MQTT / WebAPI request, it will action that request and go to sleep again, for these reasons AqualinkD can seem slow to update status. There is a configuration option to turn this sleep mode "off" but it will render a real Jandy PDA inoperable. Leaving the AqualinkD web page open in any browser will stop AqualinkD going to sleep (this is by design).
* Known issues
    * If you stop and restart AqualinkD too quickly, there is an issue with initializing and you may lose devices like Heater setpoints. (Just make sure to stop, wait a few seconds before restarting)
    * Putting the control panel into Service mode seems to kill AqualinkD when in PDA mode.

#
# Aqualink Protocols
##  Quick understanding of Jandy Protocols<a name="qualink-Protocols"></a>

Depending on the version, Jandy control panels can accept input commands on 5 known protocols, these are names after the device they support. AllButton, OneTouch, AqualinkTouch, PDA & RS SerialAdapter. Ignoring PDA (explained below) Each one of these protocols has it's good and bad points, only AqualinkTouch support the full range of panel features but it's also the newest and their for only supported on the fewest(or latest) amount of panels. The one protocol that every panel supports is AllButton, it's also the second fastest protocol (unless you need to program something). So the main AqualinkD code is around this protocol so we can support the widest range of panels. But since the AllButton protocol can be slow in some instances, and it doesn't support Variable Speed Pumps or ChemLink, AqualinkD will make use of other protocols (if you enable and configure them correctly). Hence AqualinkD can also use the other 3 protocols at the same time as using AllButton. The fastest and best protocol by a long way is RS SerialAdapter but this also supports the fewest features. So it's always good to enable `rssa_device_id` in the configuration to make use of this. Setting & Retreiving Pool/Spa Heater setpoints, retrieving status information on RS12/16 panels will now be instant. Enabling OneTouch or AqualinkTouch is necessary for VSP or Chemlink support, AqualinkTouch can very sightly speed up setting SWG, time & Color Light modes but unless you have a specific need (ie VSP / Chemlink) they don't give you much. (But this may change in the future). AqualinkTouch is much preferred over OneTouch.

PDA Only panels.
At some point, Jandy decided to sell a stripped-down panel (functionality-wise) with a PDA looking device to control it. These panels will ONLY support the PDA protocol, where as RS panels will support all protocols. But this protocol is a real headache and very slow. Strangely enough the OneTouch protocol is clearly the next iteration of the PDA protocol, and far more stable. AqualinkD can be set in PDA only mode, and it will do most things, but it is very slow and error prone compared to the other protocols, and very difficult to fully test in any of the hardware I have available. So this is also not the focus protocol of AqualinkD
#
# Configuration
## AqualinkD service configuration<a name="AqualinkD"></a>

If you have more than one wired keypad or PDA only, then go to the [Serial Logging](#Serial-Logger) section below to find a good device ID.

First stop the service if it's running.
```
sudo systemctl stop aqualinkd
```

Edit the configuration file `/etc/aqualinkd.conf` so it is appropriate for your setup.

#### Web Directory
The directory where the web files are stored.
You can leave this alone on a default installation.
```
web_directory=/var/www/aqualinkd/
```


As of Version 2.3.3 AqualinkD has moved to journal logging and AQManager. Please see [AqualinkD Log](#Log) & [AqualinkD Manager](#AQManager)

~~Log to file and/or syslog, comment out if you do not want to log to separate file.
This is usually only used when debugging a problem.~~
```
#log_file=/var/log/aqualinkd.log
```

#### Log Level
Log level. [DEBUG_SERIAL, DEBUG, INFO, NOTICE, WARNING, ERROR]  
Pick the highest level, and all levels below will be sent to syslog and/or log_file. Your syslog settings may be set to only display messages above a certain level in which case make sure you use the log_file settings to capture everything
```
log_level=NOTICE
```

#### display warnings in web
Display any ERROR or Warning messages in web interface.
```
display_warnings_in_web=false
```

#### socket port
The socket port that the web daemon listens to  
If you change this from 80, remember to update aqualink.service.avahi
```
socket_port=80
```

#### serial port
The serial port the daemon access to read the Aqualink RS8.
```
serial_port=/dev/ttyUSB0
```

#### panel type
Your RS panel size. ie 4, 6, 8, 12 or 16 relates to RS4, RS6, RS8, RS12 or RS16.
VERY important that you select 12 or 16, if you have either of those size panels.
Also don't think setting a 12 when you have a 8 will give you 4 more accessories to control, it won't the
panel information is needed as different panels use different bits within the RS protocol for status and key presses. 
serial_logger will get the panel type string if you don't know it, below are examples.
Must be in format `XX-N ????`  (XX=RS or PD, N=Circuits, ????=Combo or Only or Dual)
```
panel_type = RS-8 Combo
#panel_type = PD-8 Combo
#panel_type = RS-16 Combo
#panel_type = RS-2/14 Dual
#panel_type = RS-4 Combo
#panel_type = RS-8 Only
```
#
If serial_logger doesn't give you a type string in the format above, you can use the next options to set the specifics.
(Number of supported accessories / buttons)
```
panel_type_size = (6, 8, 10, 12, 14 or 16)
panel_type_combo = (yes or no) (combo panels support BOTH pool & spa)
panel_type_dual = (yes or no) (dual circuit panel)
panel_type_pda = (yes or no)  (PDA panel. only set this if you have to. Panel ONLY supports the PDA protocol)
panel_type_rs = (yes or no)   (RS panel. Panel Supports all protocols)
```

#### device id
The id of the Aqualink terminal device.
Working RS ID's are 0x0a 0x0b 0x09 0x08    <- 0x08 is usually taken
If your panel is a PDA only model, then PDA device ID is 0x60. Other panels support up to 4 PDA's on ID's 0x61, 0x62, 0x63. But you should never need to use those ID's as PDA mode is NOT recommended to use unless you absolutely have no other option.
As of Version 2.6.0 you can set `device_id` to `0xFF` and aqualinkd will try to autoconfigure the following for you `device_id` `rssa_device_id` `extended_device_id` & `enable_iaqualink`. If you use this options EVERY time aqualinkd starts it will go into auto configuration mode (making startup slow). Once you have started in this mode once, head over to aqmanager and save the config once AqualinkD has found and set the ID.
```
device_id=0x0a
```

#### rssa device id
The ID for rssa_device_id settings, This is for V2.2.1 and above ONLY. If you do NOT have the Jandy RS serial adapter connected to the RS485 bus then this should be used for quicker heater setpoint changes and/or RS16 panels. There is only one known ID at present.
```
rssa_device_id=0x48
```

#### extended device id
The ID for extended settings, This is for V2.x and above ONLY.  
These are to enable Variable Speed Pump information, Chemlink, (one touch macros) & Extended Programming.  
Do not enable this if you don't need it, you'll just waste memory and cpu cycles.  
Valid ID's are 0x40, 0x41, 0x42 & 0x43. for OneTouch.   
Valid ID's are 0x30, 0x31, 0x32 & 0x33. for Aqualink Touch.  
[Serial Logging](#Serial-Logger) will tell you ID's that are free. Aqualink Touch is preferred over OneTouch if your panel supports both.
```
extended_device_id=0x41
```

#### enable iaqualink
If using 0x30 to 0x33 for `extended_device_id` AND you do not have a Jandy iAqualink 2.0/3.0 device attached then enable the below. It will make virtual / one-touch buttons a lot faster.
```
enable_iaqualink=yes
```

#### keep panel time synced
Keep the panel time synced with systemtime.  Make sure to set systemtime / NTP correctly. 
```
keep_paneltime_synced = yes
```

#### enable scheduler
Enable AqualinkD scheduler.
A version of cron that supports cron.d must be installed for the scheduler to work.
If you used the install script and didn't receive any cron warnings, you should be good to go.
```
enable_scheduler = yes
```

#### pump events
If you are going to use AqualinkD or your home automation hub for your pool equipment schedules, then this section is relent 
Check if button_01 (usually Pump) is scheduled to run after an event that may have turned it off, and set it to run.
Only for RS panels, Will not work for PDA panels.
Example below is if pump is turned off due to power reset, freezeprotect kicking in or swg boots is turned off between 6am and 11pm then turn the pump on.
You can leave `event_check_pumpon_hour` & `event_check_pumpoff_hour` commented out and AqualinkD will try to find the hours from the actual aqualinkd schedule. If you are using your home automation hub for the schedule, then these MUST be set
```
event_check_use_scheduler_times = yes
event_poweron_check_pump = yes
event_freezeprotectoff_check_pump = yes
event_boostoff_check_pump = yes
event_check_pumpon_hour = 6
event_check_pumpoff_hour = 23
```

#### pda sleep mode
Putting AqualinkD to sleep when in PDA mode after inactivity:
If you have a Jandy PDA then this MUST be set to "yes" as the controller can only support one PDA at any given time. If you don't have a Jandy PDA leave this at "no" and AqualinkD will be a lot quicker.
AqualinkD will sleep as it has nothing to do and will wake every 30 seconds to update status. Having Web UI open will force AqualinkD not to sleep. 
```
pda_sleep_mode = yes
```

#### debug RSprotocol
Leave this at "No" or commented out. Please see forum for more information, only set to yes when logging information to support new devices. Information will be written to /tmp/RS485.log
```
debug_RSProtocol_packets = no
```

#### re485 frame delay
Number of milliseconds between sending a reply to control panel.  
* Since PDA panels are slower than RS panels it is advised to set this to 4 for PDA panels.
* If you have a Pentair VSP, it's also advisable to set this to 4. Since the Pentair VSP uses a different protocol to Jandy, this will allow time for the VSP to send it's alive command.  
```
rs485_frame_delay = 4
```

#### read RS485 devices directly
Read status information directly from devices on the RS485 bus. AqualinkD will pick up all information from the control panel, but in many cases there is more information available that's not displayed. Use this to enable picking up information from the device directly.  
Also note that the panel actively hides information from you. During time when the panel is changing VSP RPM (or the panel looses connection with the pump, which does happen a lot), the panel will actually tell the SWG to go to 0% but will still display a valid % on the jandy keypad.  So if you notice this it is perfectly normal and NOT a bug. If you don't like seeing the exact details of the device then don't uncomment the lines below.  
swg = Salt Water Generator  
ePump = Jandy ePump or ePump AC  
vsfPump = Pentair VS,VF,VSF pump
JXi = Jandy JXi heaters
LX = Jandy LX heaters
```
read_RS485_swg = yes
read_RS485_ePump = yes 
read_RS485_vsfPump = yes
read_RS485_JXi = yes
read_RS485_LX = yes
```

#### force devices
* Note the below options starting with `force_` will help aqualinkd-homebridge users. If you have / use these devices (SWG, Heater,Freeze protect, Chemical feeder) and are using homekit it's worth turning them on. These specific devices can take some time for AqualinkD to find, and since aqualinkd-homebridge will dynamically configure new (and delete old) devices, if aqualinkd-homebridge starts at the same time as AqualinkD, and AqualinkD has not found all the devices, it can create a problem where devices are deleted then re-added. 

If you have a SWG, set this to "yes". AqualinkD can only detect a SWG if it's actually generating due to the way the protocol works, so after a restart you will not be able to see/access a SWG until the the next time the pump cycles.  This will force AqualinkD to setup a SWG on startup.
```
force_SWG = yes
```

AqualinkD can take sime time to find heater setpoints (if they exist), This will force the pool & spa heaters to be listed as thermostats vs switches on startup.
```
force_PS_setpoints = yes
```

Same as PS_setpoints but for freeze protect
```
force_frzprotect_setpoints = yes
```

AqualinkD can take sime time to find chemical feeder (if panel supports it), This will force the chemical feeder to be listed on startup.
```
force_chem_feeder = yes
```

AqualinkD can take time to find a heatpump/chiller. This will force AqualinkD to configure one.
```
force_chiller = yes
```

#### override freeze protect
If equipment is in freeze protect mode some commands like pump_off/spa_on are ignored.  You can force these to work by setting the below.
```
override_freeze_protect = no
```

#### convert deg C to F
Convert Deg F to Deg C when posting to Domoticz or MQTT. Most automation hobs will only accept temperatures in Deg C, and most Jandy control panels are set for Deg F.  So setting these will convert the temperatures for you.  Web interface and Web API's will not do any conversion.
```
convert_mqtt_temp_to_c = yes
convert_dz_temp_to_c = yes
```

#### report zero temps
Default is to not report changes to pool temp when the filter pump is off or in spa mode. Enable below to report 0 as the pool temp when the filter pump is off or when in spa mode.
This is for MQTT connections only, WEB socket and WEB API always report TEMP_UNKNOWN (-999) allowing the consumer to decide how to report.
```
report_zero_pool_temp = yes
report_zero_spa_temp = yes
```

#### MQTT
MQTT Server connection information
If you are connecting to home automation hub through MQTT (and not web API) then below are needed. (obviously you need to have MQTT already running on your network)
```
mqtt_address = localhost:1883
mqtt_user = someusername    
mqtt_passwd = somepassword
mqtt_aq_topic = aqualinkd
```

If you use Domoticz for your automation hub then below are needed
```
mqtt_dz_pub_topic = domoticz/in
mqtt_dz_sub_topic = domoticz/out
```

If you use Home Assistant and want AqualinkD to create the devices for you, you can use the below.
```
mqtt_discover_topic = homeassistant
```

#### Color Lights (AqualinkD controlled)
If you have colored lights, then can be programmed by control panel or AqualinkD (if control panel version doesn't support specific light or light mode you want then use AqualinkD to program it, if it does then use the control panel).
AqualinkD will be able to set the light mode/color in either configuration

IF YOU WANT AQUALINKD TO PROGRAM THE LIGHT MODES, THEN IT MUST NOT BE CONFIGURED AS A LIGHT/SWITCH IN THE JANDY CONTROL PANEL, IT MUST NOT BE CONFIGURED AS A COLOR LIGHT IN THE JANDY CONTROL PANEL.

All lights work with an on/off pulse to set the mode and advance to the next mode, but the timings of these pulses are different between manufactures.  Below are the settings AqualinkD can control, please read your light manufacturer manual and enter the appropriate values.
Note, The light color names / shows are configured in the web interface. Default location is `/var/www/aqualinkd/config.js`

If you want AqualinkD to control your color light, then the below are important. If you want the control panel to control the light then these can be ignored. 
Light programming mode. 0=safe mode. Any number greater than 0 is the seconds to wait between button presses.
0.4 seems to be the minimum, (worked for light modes below 10 presses).
0.6 seems to work about 95% of the time, but modes above 20 presses can be hit or miss.
0 will simply wait for the controller to send the response back before sending the next request. This is equivalent to about 1.2 seconds.
```
light_programming_mode=0
```

Light programming assumes that the light needs to be on before sending the first off/on pulse (above setting).
If the light is off when a request is made to change "light show", then the below value is used to turn it on for x seconds before it starts programming.
```
light_programming_initial_on=15
```

Turn the light off for the below time before start programming pulses.
```
light_programming_initial_off=12
```

Configure the light programs you light supports. (again only needed if you want AqualinkD to program the light, and not the control panel)
```
light_program_01 = Voodoo Lounge - Show
light_program_02 = Blue Sea
light_program_03 = Royal Blue
light_program_04 = Afternoon Skies
light_program_05 = Aqua Green
light_program_06 = Emerald
light_program_07 = Cloud White
light_program_08 = Warm Red
light_program_09 = Flamingo
light_program_10 = Vivid Violet
light_program_11 = Sangria
light_program_12 = Twilight - Show
light_program_13 = Tranquility - Show
light_program_14 = Gemstone - Show
light_program_15 = USA - Show
light_program_16 = Mardi Gras - Show
light_program_17 = Cool Cabaret - Show
```


#### Domoticz IDs
Everything in this section is for Domoticz ID's. So if it ends with dzidx and you don't use Domoticz, then simply comment it out and move on.
Domoticz ID's for sensors, get the ID from your Domoticz Virtual Sensor (described in Domoticz section), and place it here.
```
air_temp_dzidx=13
pool_water_temp_dzidx=14
spa_water_temp_dzidx=15
SWG_percent_dzidx=151
SWG_PPM_dzidx=153
```

Try to read labels from Control Panel. (not supported in PDA mode).
```
use_panel_aux_labels=no
```


#### Circuits
or
#### Button configuration
These are all the button labels / options / pump and light configurations you want to use.  
Simply change these to your setup, 
None of these are mandatory unless you have PDA or RS16 panel, then _label is mandatory
* RS16 note The RS protocol doesn't support a binary button state for buttons 14 to 17 (AuxB5 to AuxB8), so the only way AqualinkD can get the state is to read text on the labels, so `Button_14_label, Button_15_label, Button_16_label & Button_17_label` MUST be set and to the identical value the control panel has those labels.
```
button_??_label=Filter Pump    <Label you want to see>  
button_??_dzidx=37             <Domoticz IDX>  
button_??_pumpID=0x60          <RS485 ID of VSP>  
button_??_pumpIndex=1          <Pump index Jandy panel is configured to use>
Button_??_pumpName=My Pump     <RS Panel Rev Yq supports custom names for pumps, this MUST be set here>
button_??_pumpType=Pentair VF  <Pump Type, one of the following :- JANDY ePUMP, Pentair VF, Pentair VS>  
button_??_lightMode=4          <Color light mode>  
```
If using PDA mode, The Labels below are of the utmost importance, the labels MUST match the labels in the "EQUIPMENT ON/OFF" menu of the PDA device.    
RS 16 Panels have no protocol bit representation for AUXB5 to AUXB8, only text, so as with PDA Those labels MUST match the control panel.  

Below is an example of how different Panels map into the buttons.
```
#
#             |  RS-4 Combo  |  RS-6 Combo  |  RS-6 Only   | RS-8 Combo   | RS-2/6 Dual  | RS-2/10 Dual |  RS-16 Combo |
#             ----------------------------------------------------------------------------------------------------------
# Button_01   | Filter Pump  | Filter Pump  | Filter Pump  | Filter Pump  | Filter Pump  | Filter Pump  | Filter Pump  |
# Button_02   | Spa          | Spa          | Aux_1        | Spa          | Spa          | Spa          | Spa          |
# Button_03   | Aux 1        | Aux 1        | Aux 2        | Aux 1        | Aux 1        | Aux 1        | Aux 1        |
# Button_04   | Aux 2        | Aux 2        | Aux 3        | Aux 2        | Aux 2        | Aux 2        | Aux 2        |
# Button_05   | Aux 3        | Aux 3        | Aux 4        | Aux 3        | Aux 3        | Aux 3        | Aux 3        |
# Button_06   | Pool Heater  | Aux 4        | Aux 5        | Aux 4        | Aux 4        | Aux 4        | Aux 4        |
# Button_07   | Spa Heater   | Aux 5        | Temp 1       | Aux 5        | Aux 5        | Aux 5        | Aux 5        |
# Button_08   | Solar Heater | Pool Heater  | Temp 2       | Aux 6        | Aux 6        | Aux 6        | Aux 6        |
# Button_09   |              | Spa Heater   | Solar Heater | Aux 7        | Pool Heater  | Aux B1       | Aux 7        |
# Button_10   |              | Solar Heater |              | Pool Heater  | Spa Heater   | Aux B2       | Aux B1       |
# Button_11   |              |              |              | Spa Heater   | Solar Heater | Aux B3       | Aux B2       |
# Button_12   |              |              |              | Solar Heater |              | Aux B4       | Aux B3       |
# Button_13   |              |              |              |              |              | Pool Heater  | Aux B4       |
# Button_14   |              |              |              |              |              | Spa Heater   | Aux B5       |
# Button_15   |              |              |              |              |              | Solar Heater | Aux B6       |
# Button_16   |              |              |              |              |              |              | Aux B7       |
# Button_17   |              |              |              |              |              |              | Aux B8       |
# Button_18   |              |              |              |              |              |              | Pool Heater  |
# Button_19   |              |              |              |              |              |              | Spa Heater   |
# Button_20   |              |              |              |              |              |              | Solar Heater |
```

Optional, ( `button_01_pumpID` & `button_01_pumpIndex` ).  
If you have a Variable Speed Pump, then assign the RS485 ID to the button below so RPM/GPH/WATTS are displayed.  
Format is `button_01_pumpID=0x60`
  * Pentair pump ID's
    * 0x60 to 0x6F (0x60, 0x61 0x62, 0x64, 0x65, 0x66, 0x67, 0x68, 0x69, 0x6A, 0x6B, 0x6C, 0x6D, 0x6E, 0x6F)
  * Jandy pump ID's
    * 0x78, 0x79, 0x7A, 0x7B

 `button_01_pumpIndex=1`
 If you have assigned this pump an index number in your Aqualink control panel, (Between 1 & 4), put it here or VSP, RPM, Primp information to be captured.

Set Colored Lights.  All colored light modes are set by cycling or pulsing on/off commands to the light. Jandy control panel can do this for most lights depending on version, or you can get AqualinkD do it in cases your panel doesn't support your specific light or a specific mode you may want. In both cases AqualinkD can set the specific light mode, but you must configure if AqualinkD pulses the on/off or if AqualinkD tells the Control Panel to pulse the on/off. You do this by setting a light mode to a specific button. Light mode 0 is AqualinkD programs the color, anything else is let the control panel set the color.
  * You can not mix n match, if your control panel is configured for a color light on a button then you MUST let AqualinkD know that by setting a light mode other than 0, and aqualinkd will not program the light color.
  * `button_xx_lightMode=` (0=Aqualink program, 1=Jandy Color, 2=Jandy LED, 3=SAm/SAL, 4=Color Logic, 5=Intellibrite, 6=Haywood Universal Color, 10=Dimmer, 11=Dimmer2)
  * Dimmer and Dommer2 are the same light, dut Dimmer will use the panel options 25%,50%,75%,100%, Dimmer2 will use full range of 0 to 100% (Note Dimmer2 requires `rssa_device_id=0x48` to be set, and for the Panel to support that)
  * If you use mode 0 please make sure to check/set these value (same as V1.x), details are configuration.
  * If you use mode 1-6 your control panel HAS to be configured for that same light type (below)

Below is the table of lights & modes that Jandy control panel can configure.
```
------------------------------------------------------------------------------------------------------------------------------------------
   | 1=Jandy Color  | 2=Jandy LED    | 3=SAm/SAL      | 4=Color Logic  | 5=Intellibrite | 6=Hawy Uni Colr| 10=Dimmer     | 11=Dimmer2    |
------------------------------------------------------------------------------------------------------------------------------------------
 1 | Alpine White   | Alpine White   | White          | Voodoo Lounge  | SAm            | Voodoo Lounge  | 25%           | Full range
 2 | Sky Blue       | Sky Blue       | Light Green    | Blue Sea       | Party          | Deep Blue Sea  | 50%           |
 3 | Cobalt Blue    | Cobalt Blue    | Green          | Royal Blue     | Romance        | Royal Blue     | 75%           |
 4 | Caribbean Blue | Caribbean Blue | Cyan           | Afternoon Skies| Caribbean      | Afternoon Skies| 100%          |
 5 | Spring Green   | Spring Green   | Blue           | Emerald        | American       | Aqua Green     |               |
 6 | Emerald Green  | Emerald Green  | Lavender       | Sangria        | Cal Sunset     | Emerald        |               |
 7 | Emerald Rose   | Emerald Rose   | Magenta        | Cloud White    | Royal          | Cloud White    |               |
 8 | Magenta        | Magenta        |                | Twilight       | Blue           | Warm Red       |               |
 9 | Garnet Red     | Violet         |                | Tranquility    | Green          | Flamingo       |               |
10 | Violet         | Slow Splash    |                | Gemstone       | Red            | Vivid Violet   |               |
11 | Color Splash   | Fast Splash    |                | USA            | White          | Sangria        |               |
12 |                | USA - Show     |                | Mardi Gras     | Magenta        | Twilight       |               |
13 |                | Fat Tuesday    |                | Cool Cabaret   |                | Tranquility    |               |
14 |                | Disco Tech     |                |                |                | Gemstone       |               | 
15 |                |                |                |                |                | USA            |               |
16 |                |                |                |                |                | Mardi Gras     |               |
17 |                |                |                |                |                | Cool Cabaret   |               | 
                      
```

Labels for standard butons RS-8 Combo panel used as example.
```
button_01_label=Filter Pump
button_01_pumpID=0x78
button_01_pumpIndex=1

button_02_label=Spa Mode

button_03_label=Cleaner

button_04_label=Waterfall

button_05_label=Spa Blower

button_06_label=Pool Light
#button_05_lightMode=0

button_07_label=Spa Light
#button_05_lightMode=0

button_08_label=NONE

button_09_label=NONE

button_10_label=Pool Heater

button_11_label=Spa Heater

button_12_label=Solar Heater
```

These are all the button labels you want to use for the web interface and Domoticz virtual sensors. If you have an RS8 Allbutton keypan, most of this is a direct representation of the buttons on that keypad.  

Simply change these to your setup, comment out ones that end in _dzidx if you don't use Domoticz.  
If using PDA mode, PDA Labels below are of the utmost importance, the PDA labels MUST match the labels in the "EQUIPMENT ON/OFF" menu of the PDA device.  

* `button_??_label`     is Mandatory in all configurations  
* `button_??_PDA_label` is Mandatory for PDA only, ignore otherwise.  
* `button_??_pumpID`    is Optional, only for VSP information (details below)
* `button_??_pumpIndex` is Optional, only for VSP, MUST be the pump number Jandy control panel has it assigned to (1 to 4)
* `button_??_pumpType`  is Optional  only for VSP, Pump Type, one of the following :- `JANDY ePUMP`, `Pentair VF`, `Pentair VS`
* `button_??_lightMode` is Optional, only for colored lights (details below)  
* `button_??_dzidx`     is Optional,  the domoticz virtual device ID.  

`button_xx_pumpID`, If you have a Variable Speed Pump, then assign the RS485 ID to the button below so RPM/GPH/WATTS are displayed.  
Format is button_01_pumpID=0x60.   Leave blank/comment out if you don't have a VSP.  
If you don't know your VSP ID, you can use [Serial Logging](#Serial-Logger) to find it.  
* Pentair pump ID's are 0x60 to 0x6F so (0x60, 0x61 0x61, 0x62, 0x64, 0x65, 0x66, 0x67, 0x68, 0x69, 0x6A, 0x6B, 0x6C, 0x6D, 0x6E, 0x6F)  
* Jandy pump ID's are 0x78, 0x79, 0x7A, 0x7B  

`button_xx_lightMode`, Set the colored light type. If you use 0 (AqualinkD to program) then the control panel MUST be configured for basic light, otherwise if you have colored light, set the type here.
* 0=Aqualink program, 1=Jandy Color, 2=Jandy LED, 3=SAm/SAL, 4=Color Logic, 5=Intellibrite, 6=Jandy Dimmer 

Example:-
```
button_01_label=Filter Pump
#button_01_dzidx=37
button_01_PDA_label=FILTER PUMP
button_01_pumpID=0x60
button_01_pumpIndex=1

button_02_label=Spa Mode
#button_02_dzidx=38
button_02_PDA_label=SPA

button_03_label=Cleaner
#button_03_dzidx=39
button_03_PDA_label=CLEANER

button_04_label=Waterfall
#button_04_dzidx=40 
#button_04_PDA_label=AUX2
button_04_pumpID=0x61
button_04_pumpIndex=2

button_05_label=Spa Blower
#button_05_dzidx=41 
#button_05_PDA_label=AUX3

button_06_label=Pool Lights
button_06_lightMode=0
#button_06_dzidx=42 
#button_06_PDA_label=AUX4

button_07_label=NONE
#button_07_dzidx=43 
#button_07_PDA_label=AUX5

button_08_label=NONE
#button_08_dzidx=NONE 
#button_08_PDA_label=AUX6

button_09_label=NONE
#button_09_dzidx=NONE 
#button_09_PDA_label=AUX7

button_10_label=Pool Heater
#button_10_dzidx=44
button_10_PDA_label=POOL HEAT

button_11_label=Spa Heater
#button_11_dzidx=56
button_11_PDA_label=SPA HEAT

button_12_label=Solar Heater
#button_12_dzidx=NONE 
button_12_PDA_label=EXTRA AUX

# There are plenty more buttons to configure on RS12 & RS16 panels.
```

#### virtual buttons
Virtual Buttons. most panels support a limited number of virtual buttons. Default ones are `All Off`, `Spa Mode`, `Clean Mode` and `One Touch ?`.  You can add these to AqualinkD by using the virtual_button config options. These are only supported if you are using `extended_device_id of (0x30,0x31,0x32,0x33)`, and have `enable_iaqualink=yes` set.

`virtual_button_??_label` is mandatory (`??` is a number of your choosing).<br>
`virtual_button_??_altLabel = ` If the button has labels that can change (eg Heat Pump / Chiller) use this option.
`virtual_button_??_onetouchID = #` If you are using the OneTouch buttons 1 to 6, you should use the id here, `#` is the onetouch number (1 to 6). These buttons have a specific ID in the jandy protocol, so by setting this it will make it a lot faster.   
With Panel Rev Yg added multiple custom virtual buttons with more configuration options, if you are using one of these then only use the `virtual_button_??_label=` 

Other options, say for instance you have a VSP that's NOT wired to a Jandy Circuit, you can assign the RPM/GPM/Watts information to a virtual button.<br>

Some common examples are below.
Note each button must have a number assigned, and they need to increment from 1
```
virtual_button_01_label = Clean Mode
virtual_button_01_onetouchID = 3

virtual_button_02_label = Spa Mode
virtual_button_02_onetouchID = 2

virtual_button_03_label = All OFF
virtual_button_03_onetouchID = 1

virtual_button_04_label = Heat Pump
virtual_button_04_altlabel = Chiller

virtual_button_05_label = Virtual Pump
virtual_button_05_pumpIndex=1
virtual_button_05_pumpType=Pentair VF
virtual_button_05_pumpID=0x99
```

#### external censors
You can also read system sensors and that information<br>
`sensor_poll_time = ` How often to poll the sensors in seconds<br>
`sensor_??_path =` That path to the system file/sensor to read<br>
`sensor_??_label =` The Label you want to use for this sensor<br>
`sensor_??_factor =` Any multiplication you want to use on the sensor value.  ie system temperatures are usually in millidegrees Celsius so you need to divide by 1000 to get DegC. (or divide by 0.001)<br>
`sensor_??_uom =` The Unit Of Measure<br>
`sensor_??_regexp =` ADVANCED Regular expression for sensors with multiple data points.<br>

First example is CPU temperature on must SBC's, second is GPU temperature on Radxa Zero 3.  You can also use this to read GPIO's, This mean you will need to export the GPIO to the file system (depending on OS you are using) 
```
sensor_01_path=/sys/class/thermal/thermal_zone0/temp
sensor_01_label=CPU
sensor_01_factor=0.001000
sensor_01_uom=°C

sensor_02_path=/sys/class/thermal/thermal_zone1/temp
sensor_02_label=GPU
sensor_02_factor=0.001000
sensor_02_uom=°C
```
Advanced examples (1-wire sensor & CPU load)
```
sensor_03_label=CPU Load
sensor_03_path=/proc/loadavg
sensor_03_factor=100
sensor_03_uom=%
sensor_03_regexp=([0-9|\.]*)\s

sensor_04_label=Panel Temp
sensor_04_path=/sys/bus/w1/devices/28-011564c516ff/w1_slave
sensor_04_factor=0.001
sensor_04_uom=°C
sensor_04_regexp=.*t=([0-9|\.]*)
```

Once configured, start AqualinkD
```
sudo systemctl start AqualinkD
```

#
# Serial Logger
## AqualinkD serial logging configuration<a name="serial_log"></a>

The default Device ID of `0x0a` will usually be fine for most setups as it's the second all button keypad address, but if you have 2 all button keypads, or something else using this address, you'll need to fine a better address. If two devices share the same address on the RS485 buss, you will have a lot of issues.

Included is a serial loging tool that can let you know all information on the RS485 buss, you can also use this to find a good address.

If you had to make AqualinkD then you will also have to make the serial logging tool.
```
cd ~/software/AqualinkD
make slog
```

If you didn't have to make AqualinkD or have already made serial logger, then simply make sure AqualinkD is not running and run the serial logging tool.<br>
<span style="color:red">Make sure all devices are on before running serial_loger</span><br>
Some RS485 devices sleep (like PDA & iAqualink), and others don't respond unless they are on and actively doing something (Like SWG & VSP). So make sure all Pumps are on, and all keypads are awake before running serial_logger, that way you'll get an accurate display of what's on the RS485 bus. 
```
sudo systemctl stop AqualinkD
cd ~/software/AqualinkD
sudo ./release/serial_logger /dev/ttyUSB0
```

```
--- example output ---
Notice:  RS Serial: Jandy Control Panel Model   : RS-8 Combo
Notice:  RS Serial: Jandy Control Panel Version : REV T.0.1
Notice: Jandy ID's found
Notice: ID 0x50 is in use  <-- Salt Water Generator (Aquarite mode)
Notice: ID 0x08 is in use  <-- RS Keypad
Notice: ID 0x31 is in use  <-- Aqualink (iAqualink / Touch)
Notice: ID 0x09 is not used  <-- can use for Aqualinkd
Notice: ID 0x0a is not used  <-- can use for Aqualinkd
Notice: ID 0x0b is not used  <-- can use for Aqualinkd
Notice: ID 0x60 is not used  <-- can use for Aqualinkd (PDA mode only)
Notice: ID 0x40 is not used  <-- can use for Aqualinkd (Extended Device ID)
Notice: ID 0x41 is not used  <-- can use for Aqualinkd (Extended Device ID)
Notice: ID 0x42 is not used  <-- can use for Aqualinkd (Extended Device ID)
Notice: ID 0x43 is not used  <-- can use for Aqualinkd (Extended Device ID)
Notice: ID 0x32 is not used  <-- can use for Aqualinkd (Prefered Extended Device ID)
Notice: ID 0x33 is not used  <-- can use for Aqualinkd (Prefered Extended Device ID)

Notice: Pentair ID's found
Notice: ID 0x10 is in use  <-- Pentair Master (Probably Jandy RS Control Panel)
Notice: ID 0x60 is in use  <-- Pentair VSP
Notice: ID 0x20 is in use  <-- Remote wired controller
Notice: 
```
Any address listed with Aqualinkd can be used.  This is the `device_id` address in the config file.  
Any address listed with Extended Device ID can be used.  This is the `extended_device_id` address in the config file.  
Make note of the Jandy Control Panel Model, you will need that for aqualinkd configuration.

Note, if you have a lot of devices on your RS485 buss then you will need to increase the number of packets to log to find a good ID.  `-p 2000` is usually enough for busy RS485 buss's.

Command line options for serial_ligger are :-
```
-d        (print out every packet)
-p 1000   (log 1000 packets, default is 200, 0 will run indefinitely until you press CRTL-C)
-i 0x08   (just log information to and from 0x08, you can pass multiple -i XxXX to log multiple ID's)
```

#
# Web Config<a name="AqualinkDweb"></a>
## AqualinkD WEB UI configuration

AqualinkD web config has significantly changed in V3.0.0, please see next section if you have old version.

In aqmanager, expand the Config section and select web config.  This will bring up the web config in a JSON format. You can also edit this file directly if you like, `/var/www/aqualinkd/config.json`

![](https://raw.githubusercontent.com/wiki/sfeakes/AqualinkD/webconfig.png)

#### Background.
```
"background_image": {
    "url": "hk/background.jpg",
    "url_reload": 0
}
```
* `url` can be blank for no image, a local or remote url.
* `url_reload` if greater than 0, will reload the image every X seconds. This is desirable if you are using an image URL directly from a camera.  ie Ubiquity camera would be http://<ip.of.camera>/snap.jpeg
#### Colors.
```
"colors": {
    "body_background": "#EBEBEB",
    "body_text": "#000000",
    "options_pane_background": "#F5F5F5",
    ........
}
```
These are all the different colors that can be set, you can use HTML# codes or RGB values.  Below is a complete set for a DARK Theme.
```
"colors": {
    "body_background": "#121212",
    "body_text": "#FFFFFF",
    "options_pane_background": "#1E1E1E",
    "options_pane_bordercolor": "#555555",
    "options_slider_highlight": "#64B5F6",
    "options_slider_lowlight": "#555555",
    "options_button_background": "rgb(140, 140, 140)",
    "head_background": "#004d7a",
    "head_text": "#FFFFFF",
    "error_background": "#b00020",
    "tile_background": "#333333",
    "tile_text": "#AAAAAA",
    "tile_status_text": "#676565",
    "tile_on_background": "#BBBBBB",
    "tile_on_text": "#000000",
    "value_tile_normal_color": "#004d7a",
    "value_tile_attention_color": "#FFB74D",
    "value_tile_outofrange_color": "#FF8A65",
    "options_radio_highlight": "#64B5F6",
    "options_radio_lowlight": "#555555",
    "tile_icon_background_color_heat": "#b30000",
    "tile_icon_background_color_cool": "#004d7a",
    "tile_icon_background_color_enabled": "#009933",
    "tile_icon_background_color_disabled": "rgb(110, 110, 110)",
    "csinputcell_background": "rgb(72, 72, 72)",
    "cronhelp_background": "rgb(140, 140, 140)" 
}
```
![](https://raw.githubusercontent.com/wiki/sfeakes/AqualinkD/dark_theme.png)

#### Devices
```
"devices": {
    "Filter_Pump": {
      "display": "true",
      "on_icon": "pump-on.png",
      "off_icon": "pump-off.png"
    },
    "Spa": {
      "display": "true"
    },
    "Aux_1": {
      "display": "true"
    },
    ........
}
```
The display array is how you want to display the device tiles. 
* Each device ID is the first element in the list, ie `Filter_Pump`, the display order is ordered to this list, so in the above example `Filter Pump` would display top left, followed by `Spa` then `Aux_1`. Rearrange the list as you see fit.
* To not display a tile in the UI, use `"display": "false"`
* You can use custom icons with `on_icon` `off_icon`

#### Other options,
* Slider 
There are plenty of other things you can change in the UI by modifying this file:-
* Slider ranges and steps
* Max / Min temperature values
* Sensor Tile threshholds with custom colors and messages ie "SWG Salt too log" and change icon to red.

Please remember is HAS to be a valid JSON file, and any errors AqualinkD will use it's default settings.


## AqualinkD WebUI Plugig (Showing information from other hubs, like homeassistant)<a name="WebUIplugin"></a>

The file `/var/ww/aqualinkd/HA_tilePlugin.js` is an example of how to get information from HomeAssistant displayed in AqualinkD's web UI.  This can also be done for many other home automation hubs.  This is mainly for developers, but you can use this example for HomeAssistant.<br>
<br>
By adding the following in aqualinkd's web config, it will activate the plugin<br>
`HA_entity_ids`  --> Array of the ID's from HA you want to show. 
```
{

......normal config options.....

"external_script": "/HA_tilePlugin.js",
"HA_tilePlugin": {
    "HA_server": "http://192.168.144.205:8123",  <-- IP of your homeassistant.
    "HA_token": "---YOUR LONG HA TOKEN---",
    "HA_entity_ids": [
      "cover.garaged_garage_golfcart_door",
      "cover.garaged_garage_double_door",
      "light.back_floodlights",
      "light.patiolights_patio_lights",
      "light.patiomusic",
      "switch.garagesign"
    ]
  }

.... add the icon information to the devices stanza using the HA id's....
  
  "devices": {
    
    ... regular aqualinkd devices .....

    "cover.garaged_garage_golfcart_door": {
      "display": "true",
      "on_icon": "extra/garage-open.png",
      "off_icon": "extra/garage-closed-grey.png"
    },
    "cover.garaged_garage_double_door": {
      "display": "true",
      "on_icon": "extra/garage-open.png",
      "off_icon": "extra/garage-closed-grey.png"
    },
    "light.patiolights_patio_lights": {
      "display": "true",
      "on_icon": "extra/string-light-on.svg",
      "off_icon": "extra/string-light-off.svg"
    },
    "light.patiomusic": {
      "display": "true",
      "on_icon": "extra/speaker-on.png",
      "off_icon": "extra/speaker-off.png"
    },
    "light.back_floodlights": {
      "display": "true",
      "on_icon": "extra/flood-light-on.svg",
      "off_icon": "extra/flood-light-off.svg"
    },
    "switch.garagesign": {
      "display": "true"
    }

}
```
You should get something like the below.
![](https://raw.githubusercontent.com/wiki/sfeakes/AqualinkD/webui-plugin.png)


## AqualinkD WEB UI configuration BEFORE V3.0.0

* use http://aqualink.ip.address/ to access web UI

* Note, aqualinkd uses very heavy browser cache so any changes to config.js will require you to clear the browser cache.  THE most common problem when people modify the config is not clearing browser cache.


* Both interfaces, edit `<install_dir>/config.js` there are two arrays that can be modified
    * `devices` List any device you want to see in there (comment out the ones you don't), the order of that list will be the display order of devices.
        * Note :- By default Solar_Heater and SWG/Percent and are disabeled. 
    * `light_program`  If you have a programmable light (and it's configured in `aqualinkd.conf` as a light for AqualinkD to program and not the control panel), then list the light modes here.

* Default interface (not simple.html) has more configuration options  
    * In `<install_dir>/config.js` 
        * `var background_url='hk/background.jpg';` Change that any valid picture or URL. ie `http://192.168.1.224/snap.jpeg` for a camera.
        * `var background_reload = 10;` Change to reload the image ever x seconds, use 0 for static image.
        * `turn_on_sensortiles=true` Tiles that have no state like "Temperature" are shown as off, this wil show them as on.
        * `show_vsp_gpm=false` Variable Speed Pumps will display the "settable" value, ie RPM or GPM depending on model, you can force all to show RPM with this option.
        * `var link_spa_and_spa_heater = true` This will turn on/off the Spa Heater as you turn on/off Spa Mode
        * There are plenty of colors to change if you like.
        * look in `<install_dir>/hk` hopefully customizing icon are self explanatory.
        * icons should be around 50x50 pixles and in PNG format.

* Note default `<install_dir>` is `/var/www/aqualinkd`

#
# Scheduler
## AqualinkD schedules (from version 2.3.0)<a name="Scheduler"></a>

* This does not overide, modify or change any schedules you have programed at the Jandy panel, so it's best to clear all panel schedules.
* To enable AqualnkD scheduler, make sure `enable_scheduler = yes` is in `aqualinkd.conf`
* The Scheduler is shown by selecting the time in the top left of the WebUI.
* AqualinkD scheduler depends on cron.d, so a version of cron that supports cron.d must be installed AND enabeled. Look in file `/etc/defaults/cron` for a line like below
```
# Extra options for cron, see cron(8)
#
# For example, to enable LSB name support in /etc/cron.d/, use
EXTRA_OPTS='-l'  
```

Aqualinkd will write the schedule to `/etc/cron.d/aqualinkd`
* If you are using read only root file system it will issue a command similar to `mount / -o remount,rw` before writing and `mount / -o remount,ro` after writing. 
* If you are using read only root with something like overlayfs, then AqualinkD will just save the file and expect overloayfs to do the appropiate update to the root filesystem. 

cron is an extremely powerful scheduler, that supports a full calendar year and there for you can schedule pool equiptment for seasons. But as such can be a little difficult to understand at first, AqualinkD does provide some help on the options available for each entry in the WebUI and will also show a human readable version or each schedule by clicking on any of the entry cells. Below is an example
![](https://raw.githubusercontent.com/wiki/sfeakes/AqualinkD/scheduler.png)

Their are also plenty of resources online that explain cron scheduling.


#
# AqualinkD Manager
## AqualinkD Manager (from version 2.3.3)<a name="AQManager"></a>

Access AqualinkD Manager using aqmanager.html (example URL below)
http://aqualink.ip.address/aqmanager.html


It's purpose is to control and configure AqualinkD without the need of manually editing the configuration files.
At present you can re-start aqualinkd, change logging parameters, down load logs, run serial logger.
Below is an example.
![](https://raw.githubusercontent.com/wiki/sfeakes/AqualinkD/aqmanager.png)

Logging options
* Log Level -> This changes the entire AqualinkD logging to the selected level
* Debug Mask -> This will set a specific subsystem of AqualinkD into debug logging.  ie `RS Serial` will just put the RS485 serial comunication into debugging mode.

As of version 2.6.0 you can now edit AqualinkD's configuration through aqmanager. *(This is expermental)*
* Please note you *MUST* restart aqualinkd for many settings to take effect once you have saved them.
* Don't forget the advanced button to show more config options.
![](https://raw.githubusercontent.com/wiki/sfeakes/AqualinkD/aqmanager-config.png)
#
# AqualinkD Log
## AqualinkD Log (from version 2.3.3)<a name="log"></a>

AqualinkD uses systemd journal for logging (unless compiled without it), to read logs you can use [AqualinkD Manager](#AQManager) or linux journalcrl

Few examples
* List all aqualinkd messages
```sudo journalctl -t aqualinkd```
* Tail the log ```sudo journalctl -t aqualinkd -f```
* Detail of eash log message ```sudo journalctl -f -o json-pretty```

Change the level of logging can be done temporarly with [AqualinkD Manager](#AQManager) or permanently by editing aqualinkd configuration file.   

#
## Apple HomeKit<a name="HomeKit"></a>

There are several ways to achieve Apple Homekit ingetration, each have their pros and cons.
Both depend on` HAP-NodeJS` as the base.

* `Homebridge` extends HAP-NodeJS to a generic plugin environment, then there is a AqualinkD plugin for this environment.
* `Homebridge UI` extends Homebridge with a UI, and automates the install of AqualinkD plugin
* `Homekit2MQTT` extends HAP-NodeJS to a MQTT only environment, then you simply configure all the devices you want to the AqualinkD MQTT topics.

Homebridge UI seems to have become the defacto standard to use. This describes that install, for any of the other installs please see the Homebridge section of the [Legacy wiki](https://github.com/sfeakes/AqualinkD/wiki/Legacy)

All integrations also depend on a MQTT broker being available.

#
### HomeBridge-AqualinkD with Homebridge UI<a name="HomeBridge-AqualinkD"></a>


Head over to [Homebridge io](https://homebridge.io) and install Homebridge with Homebridge UI following their instructions.

Install a MQTT broker before HomeBridge-AqualinkD, if you already have a MQTT broker, skip the appropiate sections.
* [Install MQTT (mosquitto)](#installMQTT)
* [Install AqualinkD-Homebridge](#installAqualinkD-Homebridge)

#
### Installing AqualinkD-Homebridge <a name="installAqualinkD-Homebridge"></a>

Simple go to your local Homebridge UI, Select the Plugins menu (top), Search for `AqualinkD`, and hit the install button.
Once Installed, hit the configure option and setup the following.  Below is an example, simply change to your install.

* `Name` keep this as AqualinkD.
* `server` The machine name or IP of where AqualinkD is rinning
* `port` The port AqualinkD is running on (default `80` unless you changed that in aqualinkd.conf)
* `MQTT Server` The machine name or IP of where your MQTT broker is runing
* `MQTT Port` The port MQTT is configured for (`1883` by default)
* `MQTT Topic` The topic for AqualinkD messages (default `aqualinkd` unless you changed that in aqualinkd.conf)
* `MQTT User` Leave blank for none
* `MQTT Password` Leave blank for none

You can expand the `Exclude Devices` and add items to exclude (example Solar Heater)

Once done, save and restart Homebridge, and all your divices will appear in your Apple Home

<!--![](AqualinkD-Homebridge.png)-->
<img src="./AqualinkD-Homebridge.png" alt="" width="600"/>

#
### Install MQTT (mosquitto)<a name="installMQTT"></a>
If you don't already have an MQTT broker Installed, install one. Mosquitto is recomended, this can usually be installed with apt-get
```
sudo apt-get install mosquitto
```
Make sure to configure and make sure it starts on boot. 


#
## Domoticz<a name="Domoticz"></a>

With MQTT
* Enable MQTT in Domoticz, and install a MQTT broker. 
* Enable Domoticz auto discovery and configure the discovery topic.
* Configure AqualinkD's following options to match Domoticz
```
mqtt_address =  example mqtt://192.168.1.250:1883
mqtt_user =
mqtt_passwd =
mqtt_discovery_topic =
```

#
## HASSIO<a name="HASSIO"></a>
### For custom integration
You can start by using this template.  Copy
[`HASSIO Implimentation.txt`](https://github.com/sfeakes/AqualinkD/blob/master/extras/HASSIO.Implementation.txt)
 into your config.yaml and modify as needed.

### For default integration
 As of AqualinkD 2.3.5 you can use MQTT discovery within Home Assistant / HASSIO.
 Simply set the configuration options below in `aqualinkd.cfg`

 By default Home Assistant discovery topic is `homeassistant` if you have not changed that, just uncomment / edit the below value.
 ```
 mqtt_discovery_topic = homeassistant
 ```
 Other configuration options that are highly desired are below.  
 ```
 convert_mqtt_temp_to_c = no
 mqtt_timed_update = yes

 force_PS_setpoints = yes
 force_Frzprotect_setpoints = yes
 force_SWG = yes
 force_chem_feeder = yes
 ```
 If you have VSP then these become important (see [AqualinkD service configuration](#Configuration) for details)
 ```
button_??_pumpIndex = ?
button_??_pumpType = ?
 ```
* `convert_mqtt_temp_to_c` Most automation hubs expect temperature in DegC and will then convert to DegF depending on your viewing preferance, Home Assistant is not one of them. Version 2.3.7 of AqualinkD will nor convert this for you, so you can use both HomeAssistant integrations and Homebridge-AqualinkD <br>
* `mqtt_timed_update` By default AqualinkD will only post to MQTT when a device has changed, if HomeAssistant doesn't receive a message within a certian time frame, it marks the entity unavailable, this forces AqualinkD to post updates even if a device hasn't changed.<br>

AqualinkD will take some time to discover certian devices on startup, since it posts to the HomeAssistant discover topic at startup these devices may not be available, So you should force these devices to be available at startup. If you do not have a SWG or Chemical Feeder, then set those to no.<br>
* `force_PS_setpoints` is for Heaters (Pool & Spa).<br>
* `force_Frzprotect_setpoints` is if you have freeze protect enabled.<br>
* `force_SWG` is for Salt Water Enerator.<br>
* `force_chem_feeder` is for Chemical Feeder.<br>


Once you have set all these accuratly, and start AqualinkD you should see all the devices being populated in Home Assistant.  Each time AqualinkD starts, it will post an update, so if you to miss something, somple restart AqualinkD.  

AqualinkD will create a Device in Home Assistant, called AqualinkD and assign an area called `Pool` to this Device, it also ties all Entities (Sensors/Switches/Climate) to this Device.  If AqualinkD goes off-line, all these Entities will be 'unavailable', until AqualinkD is back up and running.

#### Delete a discovered device
If you need to Delete an entity/device, you simply need to delete that MQTT message for that device, their is a great post about that on the Home Assistant forumm. [`Deleting Auto discovered entity`](https://community.home-assistant.io/t/deleting-auto-discovered-sensor-entity/397301)

These messages will be under the topic `homeassistant/<type>/aqualinkd/aqualinkd_<unique id>/config`

#### Naming
HomeAssistant will automatically add the device name to the entity name (very anoying), this is a design feature. So you will see `AqualinkD Filter Pump` rather than `Filter Pump`, I can not change this behaviour from AqualinkD. But there does seem to be a post on how to rename in bulk on their form [`MQTT Discovery add device name to entity`](https://community.home-assistant.io/t/why-does-mqtt-discovery-add-device-name-to-entity-name/637396/2)
#
## MeteoHub<a name="Meteohub"></a>
If you want to log/track air & water temps within MeteoHub, simple configure it to poll the below URL and water & air tempratures will be sent in a format native to MeteoHub. 
```
http://aqualinkd.ip.address:port?command=mhstatus
```
t0 will be air temp and t1 water temp.

To use.  copy the [meteohub-aq-plugin.sh script](https://github.com/sfeakes/aqualinkd/blob/master/extras/meteohub-aq-plugin.sh) from the extras directory to your meteohub box, edit the script and use your IP address in the line that makes the URL call, below.
```
wget -O /dev/stdout 'http://your.ip.address.here/?command=mhstatus' 2>/dev/null
```

In meteohub create a new weatherstation plug-in, plug-in path is the path to the above sctipt, and his save.  2 new sensors should now show up as thermo in the sensor page.

#
## Generic<a name="Generic"></a>

AqualinkD offers 3 ways to connect to it from other devices MQTT, Web API's & Web Sockets.
* MQTT is a realtime pub/sub style event system and will require you to install a MQTT server, like Mosquitto
* WEB API's simple poll based way to get information and request something to be done
* WEB Sockets is realtime and realy only applicable for the WEB UI's included. it's not documented. If someone wants to use this, let me know and I can document it. (or look at the index.html and it should be easy to work out)

All Hubs will use either MQTT or WEB API to counicate with AqualinkD. MQTT is prefered, but it will depend on your setup and how you want to achieve the integration.  The MQTT and WEB API defails are detailed in below sections.<br>
All Hubs you will Create a device for each piece of pool equiptment you have, eg Filter Pump, Spa Mode, Pool Light, Cleaner, Water Temperature etc t,brhen configure that device to use either the MQTT or API endpoints listed below to both get the status and set the status for that device.<br>
How you do this will obviously depend on your hub. If your install is not listed in one of the specific sections, once you have configured it, PLEASE post the info in issues section of this site, and I will add it to this page to help others.

#
### Note on 1/2 cloud based Hubs like SmartThings.
You only need to do the configuration in the cloud, since the Smartthings hub itself (Box that you have on your lan) can talk directly to AqualinkD.<br>
Two links that may help<br>
https://docs.smartthings.com/en/latest/cloud-and-lan-connected-device-types-developers-guide/building-lan-connected-device-types/building-the-device-type.html#rest-requests<br>
https://community.smartthings.com/t/generic-camera-device-using-local-connection-new-version-now-available/3269/57

#
### Amazon Alexa notes
Alexa is a cloud only hub, (please read section below for limitations)<br>

There is a homebridge2alexa project that looks like the best bet (although not tested).
So, read the below link, if it's something you want to try, follow the install instructions for Homebridge-AqualinkD above, once running, install this plugin in the same homebridge enfironment.
https://github.com/NorthernMan54/homebridge-alexa#readme

#
Other Alexa options.
Alexa does support direct connection (ie not going through the internet) for the Philips Hue devices. There are lots of projects that simulate Hue devices and allow you to comunicate to your own API's. I have not tried any of them, but the one listed below look like it would be the simpliest to configure (but comes at a cost, see last comment in this section).<br>
https://github.com/armzilla/amazon-echo-ha-bridge

You should simply be able to put the AqualinkD API endpoints in the ha-bridge configutation, like this
```
{
    "name": "pool pump",
    "deviceType": "switch",
    "offUrl": "http://aqualinkd.ip.address:port?command=Filter_Pump&value=off",
    "onUrl": "http://aqualinkd.ip.address:port?command=Filter_Pump&value=on"
}
```
Hue devices are limited to on / off and set a %, that should be all that's need for AqualinkD.

The above is java based and depends on some very heavy resources like ElasticSearch, it doesn't seem like the best option for a SBC deployment like a RaspberyPI. The below project has the same functionality and it a lot lighter weight, but looks harder to configure.<br>
https://github.com/bwssytems/ha-bridge


There are also lots of Node Red projects that will do this as well, if you like tinkering that may be a good option as well. Below is an example.<br>
https://flows.nodered.org/node/node-red-contrib-alexa-local

Another interesting option for Alexa is below, it's designed to link Alexa to Homebridge, since AqualinkD can use Homebridge for it's Apple integration, this may be worth investigating further.
https://github.com/NorthernMan54/homebridge-alexa
If there is any interest I could develop a HomeBridge plugin rather than using HomeKit2MQTT that would connect all this together. Please post in the issues if this is desired.


#
### Note on cloud only based hubs like Alexa, Google.
You will need to way for the cloud server to comunicate directly with AqualinkD, Hubs like Alexa have no real way to comunicate directly to your a device on your LAN other than through the cloud. There are lots of ways to do that, all with their own pro's and cons. 
* Google MQTT proxy alexa for a lot of examples.
* Or use a proxy like http://docs.bespoken.tools/en/latest/commands/proxy/



#
# API
## API v2.0<a name="API"></a>
The API has changed segnificantly in V2, V1 is still supported for the moment, but will be removed in the future so plase upgrade to V2.  
The V2 API is designed to be identical to the MQTT topics, so if some option you may want is missing from this documentation, please check the MQTT documentation.  
### Retreiving status.
Getting status for AqualinkD can be done with either of the following http GET methods.
```
http://aqualinkd.ip:port/api/devices     <- Detailed information of each device
http://aqualinkd.ip:port/api/status      <- Overview of status of each device.
http://pool.feakes.lan/api/schedules     <- List of schedules
```
Both return JSON, the both return the overall status of aqualinkd, but /devices will return a lot more information specific to each device. Example command.
```
curl http://localhost/api/devices
```
### Changing status.
To set a device, you call the device URI with the value you want to change, in either form-post or json format.
```
Example PUT to turn on the filter pump.
curl -X PUT -d value=1  "localhost/api/Filter_Pump/set"
curl -X PUT -d '{"value":"1"}'  "localhost/api/Filter_Pump/set"
```
Many devices have other options can be set, you address these in the URI for example, to set the filter pump RPM, you use the below
```
Example PUT to set the filter pump RPM.
curl -X PUT -d value=2895  "localhost/api/Filter_Pump/RPM/set"
curl -X PUT -d '{"value":"2895"}'  "localhost/api/Filter_Pump/RPM/set"
```
Below is a list of the URI's that can be used.
```
On Off commands. (value 1=on, 0=off)
/api/Filter_Pump/set
/api/Spa/set
/api/Aux_?/set                (<?=1 to 7>)
/api/Aux_B?/set               (<?=1 to 8> RS12 & RS16 panels only)
/api/Aux_V?/set               (<?=1 to 20> Any virtual devices you may have defined)
/api/Pool%20Light/set         (You can also use your Labels, %20 is space in a URI)
/api/Pool_Heater/set
/api/Spa_Heater/set
/api/SWG/Boost/set

Setpoint commands (value = 0 to 105)
/api/Pool_Heater/setpoint/set
/api/Spa_Heater/setpoint/set
/api/SWG/Percent/set           
/api/Freeze_Protect/setpoint/set

With rssa_device_id set, you can increase / decrease heater setpoints from their current value
/api/Pool_Heater/setpoint/increment   (number ie 1 or -1)
/api/Spa_Heater/setpoint/increment   (number ie 1 or -1)

Pump RPM/GPM commands. (value RPM or GMP to set)
/api/Filter_Pump/RPM/set
/api/MyPumpLabel/RPM/set

Or you can address the pumps through their #
/api/Pump_?/GPM/set    (? = 1 to 4)
/api/Pump_?/RPM/set    (? = 1 to 4)

Set color light mode. As with on/off you can use Aux_3 or Label
/api/Pool%20Light/color/set   (value will be 1 to 16 - or 0 for current mode)
/api/Pool%20Light/program/set (alias for above)

Timers can be set on anything with on/off
/api/Filter_Pump/timer/set    (value in minutes, will turn device on wait x min turn device off)
```


You can also open a websocket and receive realtime status updates. The status json will be posted to this socked every time it changes. You can also post json commands over the websocket, but this is NOT recomended. This is reserved for the webUI and as such does change between releases. If you do want realtime updates, MQTT is the prefered method. 
```
curl -i -N -H "Connection: Upgrade" -H "Upgrade: websocket" -H "Host: localhost" -H "Sec-WebSocket-Key: SGVsbG8sIHdvcmxkIQ==" -H "Sec-WebSocket-Version: 13" http://aqualinkd.ip:port
```


#
# MQTT
## MQTT<a name="MQTT"></a>

Aqualinkd supports generic MQTT implementations, as well as specific Domoticz one described above.
To enable, simply configure the main topic in `aqualinkd.conf`. 

```mqtt_aq_topic = aqualinkd```

Then status messages will be posted to the sub-topics listed below, with appropriate information. Each button uses the standard Aqualink RS controller name, so Aux_1 might be your pool light.
Note, all Temperatures will be in C, if you have your pool controller configured to F aqualinkd will automatically do the conversion.
```
Device state information. Devices <Buttons> will be a 1 or 0 for state. 1=on 0=off
aqualinkd/Filter_Pump
aqualinkd/Spa       
aqualinkd/Aux_?                     (<?=1 to 7>)
aqualinkd/Aux_B?                    (<?=1 to 8> RS12 & RS16 panels only)
aqualinkd/Aux_V?                    (<?=1 to 20> Any virtual devices you may have defined)
aqualinkd/Aux_?/delay               (<?=1 to 7>) (0 off, 1 on. If a device has been turned on, but a delayed start is active. Same as flashing LED on keypad)
aqualinkd/Aux_?/timer               (0 off, 1 on. Timer is active)
aqualinkd/Aux_?/timer/duration      (Duration left on timer, in minutes)
aqualinkd/Freeze_Protect            (0 off, 1 on. Freeze protect is activly turning on equiptment)
aqualinkd/Freexe_Protect/enabeled   (0 off, 1 on.)
aqualinkd/Pool_Heater               (0 off, 1 on. Heater is running, heating water)
aqualinkd/Pool_Heater/enabled       (0 off, 1 on. Enabeled means on but not necessarily heating ie, water has reached target temp)
aqualinkd/Spa_Heater                (0 off, 1 on. Heater is running, heating water)
aqualinkd/Spa_Heater/enabled        (0 off, 1 on. enabeled means on not necessarily heating ie, water has reached target temp) 
aqualinkd/SWG                       (0 off, 2 on and generating salt.) 
aqualinkd/SWG/enabled               (0 off, 2 on but might not generating salt - SWG reported no-flow or equiv.)

Temperatures simply be a number posted to the topic. (float or int)
aqualinkd/Temperature/Air
aqualinkd/Temperature/Pool
aqualinkd/Temperature/Spa
aqualinkd/Pool_Heater/setpoint
aqualinkd/Spa_Heater/setpoint
aqualinkd/Freeze_Protect/setpoint

aqualinkd/display_message           (Any text message to display, either from panel or aqualinkd)

Other Information that's available depending on equiptment
aqualinkd/SWG/Percent               ( SWG Generating %, i.e. 50)
aqualinkd/SWG/PPM                   ( SWG Parts Per Million i.e. 3100)
aqualinkd/SWG/Percent_f             (since we use a homekit thermostat for SWG and use degC as %, we need to pass degF for US phone)
aqualinkd/SWG/fullstatus            (0 on, 1 no flow, 2 low salt, 4 high salt, 8 clean cell, 9 turning off, 16 high current, 32 low volts, 64 low temp, 128 check PCB, 255 off)
aqualinkd/CHEM/pH                   (pH reading if Chemlink installed)
aqualinkd/CHEM/pH_f                 (since we use a homekit temperature for pH and use degC as pH, we need to pass degF for US phone)
aqualinkd/CHEM/ORP                  (ORP reading if Chemlink installed)
aqualinkd/CHEM/ORP_f                (since we use a homekit temperature for pH and use degC as ORP, we need to pass degF for US phone)
aqualinkd/Battery                   (0 Low, 1 Ok. State of the 9v battery in the RS control panel.)
aqualinkd/Service_Mode              (0 off, 1 on, 2 timeout mode)
aqualinkd/Alive                     (Last Will Message, 0 = aqualinkd offline, 1 = aqualinkd alive)

aqualinkd/Filter_Pump/RPM           (VSP RPM Information if available)
aqualinkd/Filter_Pump/Watts         (VSP Watt Information if available)
aqualinkd/Filter_Pump/GPM           (VSP GPM Information if available)
aqualinkd/Filter_Pump/Speed         (VSP Speed as a percent)
aqualinkd/Aux_?/RPM                 (<?=1 to 7>. If Aux_? is assigned to a VSP pumpID and information is available)
aqualinkd/Aux_?/Watts               (<?=1 to 7>. If Aux_? is assigned to a VSP pumpID and information is available)
aqualinkd/Aux_?/GPM                 (<?=1 to 7>. If Aux_? is assigned to a VSP pumpID and information is available)
```

To turn something on, or set information, simply add `set` to the end of the above topics, and post 1 or 0 in the message for a button, or a number for a setpoint. Topics Aqualinkd will act on. (Freeze_Protect does not support changing state, you can only change the setpoint)

```
aqualinkd/Filter_Pump/set
aqualinkd/Spa/set
aqualinkd/Aux_1/set
....Aux 2-6.../set
aqualinkd/Aux_7/set
aqualinkd/Pool_Heater/set
aqualinkd/Spa_Heater/set
aqualinkd/Pool_Heater/setpoint/set
aqualinkd/Spa_Heater/setpoint/set
aqualinkd/SWG/Percent/set           
aqualinkd/SWG/Percent_f/set          ( Set % as a degF to degC conversion for Homekit)
aqualinkd/Freeze_Protect/setpoint/set

# Change Pump RPM/GPM/Speed. RPM or GPM will be dependant on pump config. Speed is a %.
aqualinkd/Pump_?/GPM/set      (? = 1 to 4)
aqualinkd/Pump_?/RPM/set      (? = 1 to 4)
aqualinkd/Pump_?/Speed/set    (? = 1 to 4)
aqualinkd/Filter_Pump/RPM/set (can also address pump through label and not #)

# Set color light mode. 
aqualinkd/Aux_1/color/set    (value will be 1 to 16 - or 0 for current mode)

# Timers can be set on anything with on/off
aqualinkd/Filter_Pump/timer/set    (value in minutes, will turn device on, wait x min, turn device off)

# With rssa_device_id set, you can increase / decrease heater setpoints from their current value
qualinkd/Pool_Heater/setpoint/increment   (number ie 1 or -1)
aqualinkd/Spa_Heater/setpoint/increment   (number ie 1 or -1)
```

Example that would turn on the filter pump
```
aqualinkd/Filter_Pump/set 1
```

Since AqualinkD supports chemical feeders but many use their own, you can set the pH and ORP values from external sources (rather than RS485), this way you'll get the values in the AqualinkD web UI / Homekit / etc.  You set these in the exact same way as the above, either MQTT or HTTP, and you just use the set option
```
Using curl to do http put
curl -X PUT -d '{"value":"7.5"}'  "localhost/api/CHEM/pH/set"

Using mosquitto_pub to post MQTT message
mosquitto_pub -t aqualinkd/CHEM/pH/set -m 7.2
```

#
# Common Problems
## Common Problems<a name="Problems"></a>

### <li> Checksum
By far the most common problem is checksum errors, and these are usually due to wiring quality.  

If you are having issues of AqualinkD not being responsive to commands or not retrieving correct information from control panel, it is usually due to the quality of data that can be retrieved off the RS485 bus.

Look in the logs, if you see lots of checksum errors this is what's causing it. Checksum errors are caused by one of two things, a conflicting device on the RS485 bus or bad wiring.  Use the serial_logger to find out which.  If the serial_logger does not show checksum errors, then it's usually a conflicting device that causing the errors, if you see checksum errors in the serial_loger then it's usually a wiring issue. Replacing the USB2RS485 adapter would be the other problem.
Go to the [AqualinkD serial logging](#serial_log) section of this Wiki for more information.

<!--
### <li> Salt Water Generator bouncing to 0% and back.
This can happen for multiple reasons. The most common is wiring, the second most common is a VSP pump loosing connection (again sometimes wiring). This has only been reported with Pentair VSP (not Jandy VSP), if the control panel looses connection from the pump it will set the SWG to 0%, then back to it's previous % once the connection is back. I assume it does this to be safe since doesn't know the pump state. The control panel will activly hide this bounce to 0 and back from and devces (like keypads / PDA / iAqualink etc), since AqualinkD reads the SWG messages directly, it shows this bounce.  Usually it's no thing to worry about, but their are two config options you can use to hide this. One turn off reading SWG messages directly `read_RS485_swg = no`, this will make AqualinkD read the % from the control panel, which hides the bounce. Two use the option `swg_zero_ignore_count = 20`, that will make AqualinkD read 0% for 20 consecutive messages before it shows 0%.

### <li> Salt Water Generator beeping (usually with above bounce)
Again the most common cause is wiring.  There is one reported case of this happening (that wasn't fixed by wiring) and I think it may be covered in the next section.
-->

### <li> Understanging how RS458 with USB works
RS485 protocol basically works by 
* The master (control panel) sending a message with a specific device ID in it.
* The master then expects an acknowledgment reply from that device within a specific time period (~40ms).
* The master then send another message to a different ID (and again expect a reply). 
* If the device doesn't reply, it assumes it's dead. 

So if a device reply's too late, ie the master has already sent the next message, the device is replying to the wrong message, and this can cause havoc on the control panel.<br>
Pentair protocol has a TO and FROM ID's in each message, I assume to overcome this problem, so if a message is out of order, the master can figure it out. Jandy protocol only has a TO ID in the message, so has no way to tell the message was delivered late.<br>
Ontop of this, when you have Pentair devices (like VSP) on the same bus as Jandy (which is supported), the messages can become embedded in each other and out of sync, This leads to the SWG bouncing to 0% problem mentioned above.

Since RS485 doesn't support read & write at the same time, but USB devices do, the USB2RS485 devices have to manage this some how. Without going into details of how they overcome this, the FTDI converters seem to work the best. These devices also have to buffer the read & write, as does the linux kernel (and device driver) before AqualinkD even receives the message.  So with all this buffering that can happen, but with the control panel expecting a reply in under 20ms, that usually doesn't leave much room for error. Usually, AqualinkD will read calculate what to do and write the reply in under 2ms, then with buffering in linux / device it totals about 10ms. I have tested many USB2RS485 converters and some will take 20ms or longer simply to receive the message and post to kernel, and that's before AqualinkD receives it. So in those cases, there can be issues.
But if ANYTHING is taking up CPU or other USB bandwidth this can have a dramatic effect on messages being sent in time.

So if you believe you are hitting these problems, there are a few things to check.
* Make sure you have a FTDI USB2RS485 adapter (not clone), little more detail here [adapters](#RS485-adapters)
* Check the kernel sees it as FTDI adapter, and has loaded the right driver, 
  * As of AqualinkD 3.2.0f if you see the below message when AqualinkD starts up, you are good. (Or at least the kernal is identifying the adapter as FTDI)
    * ```RS Serial: Port /dev/ttyUSB0 low latency mode is set```
  * If you see either of the below, it's not so good.
    * ```Doesn't look like your USB2RS485 device (/dev/ttyUSB0) supports low latency, this might cause problems on a busy RS485 bus```
    * ```Unable to set port (/dev/ttyUSB0) to low latency mode```
* Check your Pi hasn't been throttled or seen undervolt. AqualinkD provides a script in the extras directory you can run to check this
    * if you see ERROR in any of the below lines, that needs to be fixed.
```
sudo ./extras/pi_health.sh 
CPU temperature: 47.6
CPU Voltage: 1.3500
Undervolt : OK
Undervolt history : OK
Throttled : OK
Throttled history : OK
Frequency Capped : OK
Frequency Capped history : OK
```
* Make sure you don't have anything running (or cron jobs) that take considerable CPU or USB bus time, on all pi's before the 4 that can be hard since a ton of stuff is built into the broadcom USB chip.  If things happen on a regular bases (like on the hour) this can be the problem.

* As or AqualinkD 3.2.0f, their are two config option that you can play with. These won't fix the problem, but might help highlight the source of the issue. <b>Both of these should be considered expermental.</b> And it's best not to use both at the same time.
  * `prioritize_ack = yes` This will send the Acknoligment before AqualinkD process the message.
  * `serial_readahead_b4_write = yes` This will read / clean out any kernel buffering before sending, it will simply highlight an issue, it will not fix it. If you see the below message in the logs, AqualinkD was about to send a message after it should have.
    * ```ERROR on RS485, AqualinkD was too slow in replying to message! (please check for performance issues)```

The serial_logger will let you know how fast your bus is (this will depend on how many devices you have), but below is an average bus. As you can see, that averages 45ms between each message.
```
RS Serial: RS485 interface received 600 packets in 28 seconds (~21.43 Msg/Sec)
```

#
# RS485 Logging
## RS485-Logging<a name="RS485-Logging"></a>
### Preamble 
At present AqualinkD will do everything a RS6/8/12 keypad can do as this is the protocol it mimics. But there are sometimes a few other pieces of equipment on the RS485 bus that are also sending information to the control panel, that the control panel will either not fully support or not support with a RS6 keypad.  For instance, Salt Water Generator (SWG) sends far more information to the control panel, than the control panel sends the RS6 keypad about the SWG. In this case, AqualinkD watches these messages so it can have a complete and upto date information about a SWG. At the moment, it's only SWG that AqualinkD can do this for. I'd like to do this for all other devices like Variable Speed Pumps, Chemical Feeders, Heat Pumps etc, but without personally having these devices to play with, I'll need the help of the community, so that's what this section is for.

### How to log and request support for equiptment.
First of all, don't expect this to happen over night, I'll usually need logs from several different people for each device, and maybe multiple sets.
There are 3 main steps to follow
1. Set AqualinkD to log the RS485 information.
2. Record what you actually did with the equipment.
3. Post it to the github discussion board. [AqualinkD discussion board](https://github.com/sfeakes/AqualinkD/discussions)

Details on each step

1. Edit /etc/aqualinkd.conf and make sure RS485 debugging is turned on `debug_RSProtocol_packets = yes`
   1. MAKE SURE to turn this off once finished (comment out or set to no)
   1. Each time you start AqualinkD a log file will be created `/tmp/RS485.log`. AqualinkD will overwrite this file every time it starts, and for speed will "lazy write" to the file. This means you have to stop AqualinkD for the complete information to be written. So please remember to move/rename it each time you start AqualinkD.

2. Run through a series of small commands recording everything you can.
    1. In general, you will need to start AqualinkD, change something on the equipment and stop AqualinkD. Keep logs in as many and as small changes as possible. for example, if logging a Variable Speed pump (VSP), the below would be very useful.
        1. Start AqualinkD, turn VSP on, record what RPM / Watts, stop VSP, stop AqualinkD. Save log and information.
        2. Start AqualinkD, turn VSP on, record what RPM / Watts, change RPM, record what RPM / Watts, stop VSP, stop AqualinkD. Save log and information.
        2. Start AqualinkD, turn VSP on, record what RPM / Watts, change RPM (different RPM than before), record what RPM / Watts, stop VSP, stop AqualinkD. Save log and information.
3. The logs might be quite large, so zip them up and post them to the forum. Please be aware that without detailed information of what you did / what was reported the logs are not very useful.
[AqualinkD discussion board](https://github.com/sfeakes/AqualinkD/discussions)


#
# AqualinkD debugging & logging
## AqualinkD debugging<a name="AqualinkD-debugging"></a>
### Preamble 

In full debug or serial debug mode AqualinkD will spit out a ton of information, most of which is probably not relevant to what you are trying to do. As such, you can set certain parts of AqualinkD into debug mode and leave other parts in normal logging.
First understand the normal logging options below, this will set the base level of logging. You ONLY select / uncomment one of these levels.
```
#log_level=DEBUG_SERIAL
#log_level=DEBUG
#log_level=INFO
#log_level=NOTICE
log_level=WARNING
#log_level=ERROR
```

Next you can put specific areas of AqualinkD into DEBUG mode, while leaving all others in the mode above. You can select / uncomment MULTIPLE of these.
```
#debug_log_mask = 1    // AQUA_LOG Aqualink general debug
#debug_log_mask = 2    // NET_LOG network utils debug
#debug_log_mask = 4    // AQRS_LOG AqualinkRS debug (general information fro panel)
#debug_log_mask = 8    // ONET_LOG Onetouch debug
#debug_log_mask = 16   // IAQT_LOG iAqualink debug
#debug_log_mask = 32   // PDA_LOG  PAD debug
#debug_log_mask = 64   // RSSA_LOG RS Serial Adapter debug
#debug_log_mask = 128  // DJAN_LOG Jandy device debug (SWG, VSP, etc)
#debug_log_mask = 256  // DPEN_LOG Pentair debice debug (VSP)
#debug_log_mask = 512  // RSSD_LOG Serial Connection debug
#debug_log_mask = 1024 // PROG_LOG Programming debug
#debug_log_mask = 2048 // DBGT_LOG Debug timing information
#debug_log_mask = 4096 // TIMR_LOG Timer & Scheduler debug
```

`debug_log_mask = 512  // RSSD_LOG` Will be like setting SERIAL_DEBUG, but you will only get RS485 messages and not put the rest of AqualinkD in DEBUG mode. If you are interested in a specific RS485 device only, then you can filter the messages further with the below, and is will only print RS485 messages from (and AqualinkD messages to) that specific ID. Only ONE ID is supported.
```
RSSD_LOG_filter = 0x48
```

Also don't forget the below options to log all RS485 information. (None of the above-mentioned settings will effect how these setting log).
```
# All RS485 Information will be written to /tmp/RS485.log & /tmp/RS485_raw.log respectively
debug_RSProtocol_packets = no  // Information will be formatted as AqualinkD decodes the bytes into packets.
debug_RSProtocol_bytes = no    // Raw byte bump of everything read.
```




#
# Panel Version and Protocols
## Notes on Panel Version and Protocols <a name="PanelVersionandProtocols"></a>

### AqualinkD supports many protocols the complete list is below. But for referance here are a few things to consider.
* AllButton is required and is the protocol AqualinkD uses for all of it's comunication (unless below options are set in which case it's used for most but not all comunication). This is the `device_id` seting
  * VSP is the only thing not supported with this protocol.
* OneTouch or iAqualinkTouch protocol is required for full VSP support, this is `extended_device_id` setting. If you have this enabeled, then using this protocol to changing time / setpoints / SWG is also slightly quicker than the Allbutton protocol and can be enabeled with `extended_device_id_programming=yes`.
  * If your panel supports it that iAqualinkTouch is prefered over OueTouch.
* Serial Adapter protocol is instant in changing heater setpoints, this is `rssa_device_id`. 
  * This will also poll the panel for setpoints at regular intervals to keep AqualinkD and Panel in sync. ie AqualinkD expects you to only change setpoints from AqualinkD and no other keypad unless this is enabeled.
  * RS16 Panels have 4 status LED's missing and information on these status is missing from all protocols so getting device updates on those 4 devices can be slow, using `rssa_device_id` will speed this up, but it won't be instant like the status of devices upto RS12.

Below is protocols and panel revisions.
```
# Possible Online       | As Shown in Diagnostics| Possible Unit  | Unit Order*  | Earliest PPD| AqualinkD |
# Devices               | While Online           | Numbers        | Important?   | Revision    | Support   |
#-----------------------|------------------------|----------------|--------------|-------------|------------
# All Button            | CONTROL PANEL          | 1,2,3,4        | No*          | C           | Yes 
# AquaLink PC           | CONTROL PANEL 4        | 4              | Yes**        | C           | No
# OneTouch              | ONETOUCH               | 1,2,3,4        | No           | I           | Yes 
# Wireless OneTouch***  | ONETOUCH               | 1,2,3,4        | No           | I           | (as above)
# Serial Adapter        | SERIAL ADAPTR          | 1,2,           | No           | I           | Yes 
# PHASTLink Serl Adptr  | SERIAL ADAPTR          | 1,2            | No           | I           | (as above)
# SpaLink® RS           | SPALINK                | 1,2,3          | No           | G           | No
# Dual Spa Side Switch  | SPA SW BOARD           | ----           | ----         | C           | No
# iAqualink Touch       |                        | 1,2,3,4        | No           | R           | Yes 
# Tele-Link®            | TELELINK 1             | 1              | ----         | C           | No
# Auxiliary Power Center| REMOTE PWRCNTR         | 1,2,3          | Yes          |             | No
# LX Heater             | LX HTR                 | 1,2            | Yes          | H           | Yes
# AquaPure® Chlorinator | AquaPure               | 1              | ----         | I           | Yes (read only)
# AquaPalmTM            | AQUAPALM               | 1              | ----         | MMM         | Yes (Beta)
# RS InterLink          |                        | ----           | ----         | N           | No
# LXi Heater            | LXi HTR                | 1,2            | Yes          | N           | Yes
# Jandy VSP (ePump)     | Jandy ePUMP            | 1,2,3,4        | No           | ??          | Yes 
# Pentair VSP (VF/VS)   | Intelliflo VS or VF    | 16 total       | No           | ??          | Yes (read only)
# iAquaLink 2.0         | iAQUALINK              | ??             | No           | R           | No

* Unit order. Yes means that the unit number must be set correctly or the device will not work properly. The unit number is set by slide-on jumpers, a DIP switch, or a wire, depending on the type of device.
**If an AquaLink PC is online, there must NOT be an All Button or OneTouch jumpered, as in number 4.
***Wireless OneTouch is shown as any other OneTouch. Its jumpers must not match the jumpers in any other OneTouch.
```

Below are the configuration variables along with valid ID's, the serial_logger tool can provide information about ones that are inuse or free
```
# AqualinkD.conf      | RS485 Protocol       | RS485 ID
# setting             |                      |
#---------------------|----------------------|------------------------
#  device_id          | All Button ID's      | 0x0a, 0x0b, 0x09, 0x08
#  extended_device_id | OneTouch ID's        | 0x40, 0x41, 0x42, 0x43
#  rssa_device_id     | Serial Adapter ID's  | 0x48, ?x??
#  extended_device_id | iAqualink Touch ID's | 0x30, 0x31, 0x32, 0x33
#  device_id          | PDA ID's             | 0x60
#  force_SWG = yes    | AquaPure® Chlorinator| 0x50
#  button_??_pumpID   | Jandy VSP ID's       | 0x78, 0x79, 0x7A, 0x7B
#  button_??_pumpID   | Pentair VSP ID's     | 0x60 to 0x6F


```

#
# RS485 adapters
## RS485 protocol, wiring  & adapters<a name="RS485-adapters"></a>

All pool equiptment uses a half duplex RS485 protocol to comunicate between Control Panel, Keypads and inteligent Devices like Salt Water Generators, Variable Speed Pumps, Chemical feeders & some heaters.  

There are a few main problems areas that you should have a basic understanding of, that can effect the performance.
* RS485 Wiring and Termination (The majority of issues new people have are here)
* RS485 USB Adapters and how they actually work in reguard to Pool equiptment. (this becomes very important on busy RS485 bus)

### Wiring and Termination

Below is a basic diagram of RS485 bus<br>
![x](https://raw.githubusercontent.com/wiki/sfeakes/AqualinkD/RS485-wiring.png)

As you can see, each device is connected to 3 wires (Data+, Data- & Ground), and there is a termination resistor at each end of the wiring (or bus).  
The ground connection is their so the adapter has a referance point for the voltages in Data+ & Data-, and there is some level of circuit protection.  
The termination resistors are their to prodide clear signals and stop reflection. [Here is a detailed article on that](https://e2e.ti.com/blogs_/b/analogwire/archive/2016/07/28/rs-485-basics-when-termination-is-necessary-and-how-to-do-it-properly)

### Picking the right RS485 Adapter.

Prefered hardware is [AqualinkD Serial Hat](https://github.com/chrisdaun/pi-zero-serial-hat) this is opensource hardware designed specifically to connect and power Raspberry Pi style devices from the RS485 buss.

Other option is to use USB2RS485 adapter. Many USB2RS485 adapters don't have the ground wire they only have 2 (data+ & -), and when they do they are not always correctly protected and that can cause a problem in the RS485 bus, like a nearby lightning strike, to kill the adapter (and sometimes the computer it's connected to). But in most cases the lack or ground will not cause you any major problems. But if you are having RS485 issues this is the first point to check.
Most (but not all) Pool equiptment has built in termination that can't be changed. Most cheap USB2RS485 adapters are also terminated internally. So this means if you blindly connect everything together you'll end up with too many terminations on the RS485 bus and that will also cause you problems.

The jandy RS485 bus will have aproximatly 20~30 messages a second when not much is going on, and will goes up from their depending on what devices are on the bus and how they are interacting with the control panel. AqualinkD (along with all devices) will read each message and make a quick decision, (ignore message, reply to message, act on message and reply). Since this specific RS485 implimentation is half-duplex, this means that while the interface needs to both read and write, it can't actually do both at the same time. This means that something needs to flip a switch in the adapter to set it to read OR write mode. Most / all adapters do this automatically by making a guess depending on TX/RX pin states. Ontop of that USB chips and/or OS Kernel will also cache messages, and the Jandy protocol only has a message TO id, not a message FROM id (so message order is highley important). So when you have ~30 messages a second on the bus that need to be read and about 0.1 of a second to reply, any form of read / write delay can cause havoc. The combination on these problems togeter means that USB2RS485 adapter choice is important. This is also more important for a Jandy control panel vs a Pentair since the Pentair RS485 protocol has a FROM id, so message order is not as important.  
On top of the above, the Raspberry Pi hardware (all version before Pi4) uses the same chip for USB/Network and a whole host of other things, making it IO bound. Can make for a whole host of issues when you consider AqualinkD's main putpost is to interface RS485 with network. While the Raspberry Pi4 has seperated network & USB chips, currently this doesn't help much as the USB interface of the Pre-Pi4's has had a huge developer influance to make it as solid as it currently is, and the Pi4 simply hasn't had that maturity yet.   

In writing all of the above, this doesn't mean that you'll get problems with using Pi / USB2RS485 adapter & AqualinkD, it run's exceptionally happily 24/7/365 for 95~97% of the users and installs out their. But if you do run into issues please consider the above, and read the below suggestions.

## TLDR

Most USB2RS485 adapters use a FTDI (or clone) chipset for the USB side, (USB to UART) and a variaty of RS485 chips for the other side (UART to RS458), or in the case of FTDI FT232R chipset it can handle both. 

Counterfeit FT232RL chips are quite common, especially on inexpensive hardware, and most simply do no have the realibility of FTDI.
[More on fake FT232](https://zeptobars.com/en/read/FTDI-FT232RL-real-vs-fake-supereal)


So in short, it's best to get an USB2RS485 that will give you the option to ground and the choice to terminate or not. Some adapters do this by the way of allowing you to solder a resistor to the board, and others (as in below link) you can simply connect 2 wires together. 

Official FTDI USB-RS485-WE-1800-BT [Prefered Adapter](https://www.amazon.com/gp/product/B01HI9CMT2/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B01HI9CMT2&linkCode=as2&tag=aqualinkd-20&linkId=3df06631e1294f62257208f912951b1d)  
OctagonStar USB to TTL/RS485 Serial Converter Adapter [Solid choice, but no termination options](https://www.amazon.com/gp/product/B01LCFRR3E/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B01LCFRR3E&linkCode=as2&tag=aqualinkd-20&linkId=f210a702a958d36a27b73d080f9f8e2b)

Please note, these recomendations are the official FTDI USB2RS485 adapters, there are many others that use the official FTDI chipset.  
Official FTDI adapters.
https://www.ftdichip.com/Products/Cables/USBRS485.htm

## Pi Hardware
As stated previously, Pi's can be very IO bound since they all (except Pi4) use the same chip for network & USB and getting the fastest/latest/greatest Pi doesn't really help this. But correct power does, if you have a bad PSU (like cheap wall USB charger) they usually can't keep up with the Pi, and the Pi will start to underclock iteself due to undervolt situations. AqualinkD has a quick and dirty bash script to test if this is the case, simply run ./extras/pi_health.sh as root from the aqualinkd download directory and if you see any errors in undervolt/throttled/frequency cap (or their history), you need to change your PSU. 

## Amazon shopping list

These two items are everything you need to get started.  
<a target="_blank" href="https://www.amazon.com/gp/product/B072N3X39J/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B072N3X39J&linkCode=as2&tag=aqualinkd-20&linkId=eb63ef1f78abba98785527d0c0a9a0cf">CanaKit Raspberry Pi Zero W (Wireless) Complete Starter Kit - 16 GB Edition</a><img src="//ir-na.amazon-adsystem.com/e/ir?t=aqualinkd-20&l=am2&o=1&a=B072N3X39J" width="1" height="1" border="0" alt="" style="border:none !important; margin:0px !important;" />  
<a target="_blank" href="https://www.amazon.com/gp/product/B01HI9CMT2/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B01HI9CMT2&linkCode=as2&tag=aqualinkd-20&linkId=0f02e0d331e66645bbcb742162ae404f">FTDI USB-RS485-WE-1800-BT Cable, USB to RS485 Serial, 1.8M, Wire END</a><img src="//ir-na.amazon-adsystem.com/e/ir?t=aqualinkd-20&l=am2&o=1&a=B01HI9CMT2" width="1" height="1" border="0" alt="" style="border:none !important; margin:0px !important;" />

#
### Advanced 
You can also power the Pi zero off the RS485 wiring. The below (with some soldering) is the perfect PSU for that

<a target="_blank" href="https://www.amazon.com/gp/product/B076P4C42B/ref=as_li_tl?ie=UTF8&camp=1789&creative=9325&creativeASIN=B076P4C42B&linkCode=as2&tag=aqualinkd-20&linkId=07b160dd0c10715bf0aac28d994aa72f">Wolfwhoop PW-D Control Buck Converter 6-24V to 5V 1.5A Step-Down Regulator Module Power Inverter Volt Stabilizer</a><img src="//ir-na.amazon-adsystem.com/e/ir?t=aqualinkd-20&l=am2&o=1&a=B076P4C42B" width="1" height="1" border="0" alt="" style="border:none !important; margin:0px !important;" />

This allows you to hide eveything (Pi / PSU / USB2RS485 adapter) inside a Jandy Keypad (Details to come)