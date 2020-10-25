## 1st step:
---
### Install Volumio to an sd card

* download Raspberry Pi OS (32-bit) Lite Image:
```
https://downloads.raspberrypi.org/raspios_lite_armhf_latest
```
*download "Win32Diskimager":
```
https://sourceforge.net/projects/win32diskimager/
->run it to install the software
```
* Insert the SD card into your SD card reader -> Note the drive letter assigned to the SD card. (You can see the drive letter in the left hand column of Windows Explorer, for example G:)
* Run Win32DiskImager utility.
* Select the downloaded Raspberry Pi OS (32-bit) Lite image file
* In the device box, select the drive letter of the SD card. (Be careful to select the correct drive: if you choose the wrong drive you could destroy the data on your computer's hard disk!) 
* Click 'Write' and wait for the write to complete.
* Exit the imager and do NOT eject the SD card.

## 2nd step:
---
### Edit the config.txt
* Open your File-Explorer/File-Browser and open the SD-Card Folder, which is labled as "boot"
* There is a .txt file called "config.txt" -> open it with an texteditor.
* remove the "#" in front of:
```
dtparam=spi=on
``` 
* save the file (with same name and folder!)
* In the SD-Card Folder "boot", create a new textfile without any letters in it.
* rename the textfile to "ssh" ("newtextfile.txt -> rename -> ssh)

## 3rd step:
---
### Make a wpa_suplicant.conf file -> This is needed for the Wifi-Connection (Pi-Zero)
[Info](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md)

* Make a ne file in the "boot"-drive, called "wpa_supplicant.conf" and paste this:
```
ctrl_interface=DIR=/var/run/wpa_supplicant GROUP=netdev
update_config=1
country=<Insert 2 letter ISO 3166-1 country code here>

network={
 ssid="<Name of your wireless LAN>"
 psk="<Password for your wireless LAN>"
}
```
* Remember to customize it for your Network (SSID, PW) and your Country!
* save the file

## 4th step:
---
### Boot the Raspberry Pi up and get PuTTy / KiTTy ready
* put sd-card in the raspberry, (connet it to a network) and let it boot
* download either PuTTy or KiTTy (ssh clients) 
* research on how to connect to a Raspberry using ssh [search](https://www.google.com/search?client=firefox-b-d&q=raspberry+connect+by+ssh) 
* log in to the Pi with ssh, standard user=pi, standard pw=raspberry

## 5th step:
---
### [Continue with Main Installation]()
