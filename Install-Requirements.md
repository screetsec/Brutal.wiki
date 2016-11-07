#Teensyduino
Teensyduino is a software add-on for the Arduino software.
Teensyduino 1.30 supports Arduino versions 1.0.6 and 1.6.5-r5 and 1.6.8 and 1.6.9 and 1.6.10 and 1.6.11.
Future versions of Teensyduino will drop support for Arduino 1.6.8 and 1.6.10.
On Macintosh, Arduino 1.6.1 (the last compatible with Snow Leopard) is also supported.
On Linux, PJRC tests X86 on Ubuntu and ARM on Raspbian. Other distros may work, but are not supported.

### Arduino Software
* First you must download [Arduino Software](http://www.arduino.cc/en/Main/Software)

###Teensyduino Files:

* [Macintosh OS-X Installer](https://www.pjrc.com/teensy/td_130/TeensyduinoInstall.dmg)
* [Linux Installer (X86 32 bit)](https://www.pjrc.com/teensy/td_130/TeensyduinoInstall.linux32)
* [Linux Installer (X86 64 bit)](https://www.pjrc.com/teensy/td_130/TeensyduinoInstall.linux64)
* [Linux Installer (ARM / Raspberry Pi)](https://www.pjrc.com/teensy/td_130/TeensyduinoInstall.linuxarm)
* [Windows XP / 7 / 8 / 10 Installer](https://www.pjrc.com/teensy/td_130/TeensyduinoInstall.exe)

###Other Files:

* [Linux udev rules](https://www.pjrc.com/teensy/49-teensy.rules)
* [Windows Serial Installer](https://www.pjrc.com/teensy/serial_install.exe)

##Install Step 1: Download & Extract Arduino

First, you must download the Arduino Software. Remember the location where you extracted the files.

##Install Step 2: (Linux only) Install udev Rules

The udev rule file gives non-root users permission to use the Teensy device. More Linux tips below.
`sudo cp 49-teensy.rules /etc/udev/rules.d/`

##Install Step 2: (Macintosh only) Pass Internet Download Question

You must run Arduino at least once before adding Teensyduino, to confirm you wish to run a program downloaded from the Internet.
If Teensyduino modifies your copy of Arduino before you confirm, recent versions of OS-X may not allow you to run Arduino, or even tell you Arduino will damange your computer. Simply run Arduino first to clear the question about running a program downloaded from the Internet, before adding Teensyduino!

##Install Step 3: Run Teensyduino Installer

The Teensyduino installer adds the necessary support files to Arduino.

![teensyduino_installer](https://cloud.githubusercontent.com/assets/17976841/20053671/3fd93a04-a50c-11e6-88d3-98a0bac34d31.png)

On Windows, this driver allows to you access the serial device type. This step is not necessary and does not appear on Mac OS-X and Linux.

![teensyduino_installer_2](https://cloud.githubusercontent.com/assets/17976841/20053674/4037b264-a50c-11e6-8fb3-d7b974683711.png)

Select the location where you extracted the Arduino Software. The Next button will only activate when a supported version of the Arduino Software is found.
![teensyduino_installer_3](https://cloud.githubusercontent.com/assets/17976841/20053673/4031e44c-a50c-11e6-8d75-eed605383b07.png)
Teensyduino can automatically install many libraries that are tested and verified to work with Teensy.
![teensyduino_installer_4](https://cloud.githubusercontent.com/assets/17976841/20053675/4038477e-a50c-11e6-929a-b62468c056c4.png)

The installer will copy all the necessary files into your Arduino Software.
![teensyduino_installer_5](https://cloud.githubusercontent.com/assets/17976841/20053676/405bd6b2-a50c-11e6-834a-506fa82589ab.png)

When installation is finished, you will see this final screen. Just click Done to quit the installer.

## Video Installer

* https://www.youtube.com/watch?v=ze-HiCr5s60 ( Installation for linux )
* https://www.youtube.com/watch?v=QjzIClyx5ak ( Installation for Windows )
