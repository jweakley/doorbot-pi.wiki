Concept:
Setting up an unformatted Raspberry Pi with node.

Parts:
* Raspberry Pi
* SD Card (At least 8G)
* Power Adaptor for Raspberry Pi
* Raspbian _Debian Wheezy_ image (https://www.raspberrypi.org/downloads/)
* Computer to setup the SD Card

## Step 1
Setup the SD card with the Raspbian image. You can follow the guides on the http://elinux.org/RPi_Easy_SD_Card_Setup.

Alternatively if you have a Mac running OS X you can do the following:

* Use `Disk Utility` to format the SD card with FAT-32.
* Open the terminal and use `diskutil list` to find the SD Card you just formatted. _It should be something like_ `/dev/disk2`.
* Using the name you found in the previous step, run `diskutil unmountDisk <name_of_disk>`. _For example, if the name was_ `/dev/disk2` _you would run_ `diskutil unmountDisk /dev/disk2`_._
* Using `dd` you will copy the image to the SD Card. _For example, if the image is called_ `2015-05-05-raspbian-wheezy.img` _and the SD Card is named_ `/dev/disk2` _you would run_ `dd bs=1m if=2015-05-05-raspbian-wheezy.img of=/dev/disk2`_._ 
* _Alternativly, if you wanted to see the data transfer you can use_ `pv` _to watch it. The command is_ `dd bs=1m if=2015-05-05-raspbian-wheezy.img | pv | dd of=/dev/disk2`_. **Note:** You will need to run_ `sudo su` _before you run this command and will want to exit it using_ `exit` _once the transfer is finished._

## Step 2
* Insert the SD Card into the Pi
* Connect the Pi to your network via the network cable.

### Step 2 1/2a Configuring keyboard + monitor (Easier)
* Connect the monitor and keyboard.
* Plug the power connector into the Pi.
* Open terminal.
* You should be greeted with the following prompt `pi@raspberrypi ~ $`.

### Step 2 1/2b Configuring using ssh (Harder)
* Plug the power connector into the Pi.
* Locate the Pi's IP. _You can use a utility such as [Angry IP Scanner](http://angryip.org/) to scan for it_
* Using the IP located in the previous step, run `ssh <IP_of_pi> -l pi`. _For example, if the IP was_ `192.168.1.105` _you would run_ `ssh 192.168.1.105 -l pi`_._ 
* You should be greeted with the following prompt `pi@raspberrypi ~ $`.

## Step 3
* Run the following command `sudo raspi-config`.
* Select `8 Advanced Options` then `A0 Update` to update the configuration tool.
* If you plan on not using an external monitor, you can adjust the memory split by selecting `8 Advanced Options` then `A3 Memory Split`. _16 is a good selection for this option._
* Select `1 Expand Filesystem` to expand the filesystem to take up the entire card.
* Select `Finished` using the right arrow key and when it asks you if you would like to reboot, pick `yes`.

## Step 4
_Coming Soon_