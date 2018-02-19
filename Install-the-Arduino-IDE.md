### Manually install the Arduino IDE

_**Do not use atp-get**_ to install the Arduino IDE, or you will end up with a very ancient version - some sort of licensing issue with raspberrypi.org prevents them from incluuding the latest version in the apt-get library. Instead, do the following:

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

### Edit the ArduinoIDE Preferences file to specify the output location for compiled .hex files.

The exact path to the preferences.txt file you need to edit can be found by starting the Arduino IDE, then clicking on File -> Preferences and towards the bottom there will be a line that says 

_more preferences can be edited directly in the file_ 

then the full path to it will be listed. 

_**first close the Arduino IDE**_ then open that file in a editor:

    sudo nano /home/pi/.arduino15/preferences.txt

Add the following line (may as well keep it in alphabetical order) this is where the Arduino IDE will write the compiled.hex files:

    build.path=/home/pi/build

### Compile the Waft sketch

Open the Arduino IDE, then add the Adafruit VL6180x library

    Sketch->Include Library->manage Libraries

Type VL6180x in the "filter your search" box
Find the Adafruit library in the list, click on the 'more info' link then click Install

### Set the board type to Arduino Nano

    Tools->Board:  click on Arduino Nano in the list


### Install the Arduino make file

    pi@raspberrypi ~ $ sudo apt-get install arduino-mk

### Upload a compiled sketch to the atmega328p

When you compile the Sketch using the Sketch->Verify/Compile menu option, the compiled file waft.cpp.hex will be created in the waft directory, and can be uploaded to the Arduino using the following command:

    sudo avrdude -c linuxgpio -p atmega328p -v -U flash:w:/home/pi/build/waft.cpp.hex


