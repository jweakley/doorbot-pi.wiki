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
* Using the name you found in the previous step, run the following command `diskutil unmountDisk <name_of_disk>`. _For example, if the name was_ `/dev/disk2` _you would run_ `diskutil unmountDisk /dev/disk2`_._
* Using `dd` you will copy the image to the SD Card. _For example, if the image is called_ `2015-05-05-raspbian-wheezy.img` _and the SD Card is named_ `/dev/disk2` _you would run_ `dd bs=1m if=2015-05-05-raspbian-wheezy.img of=/dev/disk2`_._ 
* _Alternativly, if you wanted to see the data transfer you can use_ `pv` _to watch it. The command is_ `dd bs=1m if=2015-05-05-raspbian-wheezy.img | pv | dd of=/dev/disk2`_. **Note:** You will need to run_ `sudo su` _before you run this command and will want to exit it using_ `exit` _once the transfer is finished._

## Step 2
_Coming Soon_