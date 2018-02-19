### manually install the Arduino IDE

Do not use atp-get to install the Arduino IDE, or you will end up with a very ancient version - some sort of licensing issue with raspberrypi.org prevents them from incluuding the latest version in the apt-get library. Instead, do the following:

Point the Pi web browser at:

    https://www.arduino.cc/en/Main/Software

In the right-hand panel, click on the Linux ARM download link.
Once it has downloaded, open a teminal window and navigate to 

    cd ~/Downloads

Check the name of the tarball that has been downloaded, as you'll need to refer to it next:

    pi@raspberrypi:~/Downloads $ tar xvf arduino-1.8.5-linuxarm.tar.xz     

This will decompress it into a directory called something like arduino-1.8.5 change to that directory and run the install script

    cd arduino-1.8.5
    sudo ./install.sh

### Add AVRDude as a 'programmer' to the Arduino IDE

    sudo nano /usr/share/arduino/hardware/arduino/programmers.txt

Add this somewhere near the end of the file:

    rpigpio.name=RPi GPIO
    rpigpio.protocol=linuxgpio 

Overwrite the symlinks that come with the Arduino IDE

    sudo ln -fs /opt/avrdude/bin/avrdude /usr/share/arduino/hardware/tools/avrdude
    sudo ln -fs /opt/avrdude/etc/avrdude.conf /usr/share/arduino/hardware/tools/avrdude.conf

### Compile the Waft sketch

Open the Arduino IDE, then add the Adafruit VL6180x library

    Sketch->Include Library->manage Libraries

Type VL6180x in the "filter your search" box
Find the Adafruit library in the list, click on the 'more info' link then click Install

### Set the board type to Arduino Nano

    Tools->Board:  click on ASrduino Nano in the list


### Install the Arduino make file

    pi@raspberrypi ~ $ sudo apt-get install arduino-mk

