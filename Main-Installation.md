# Please notice:
### This software needs an Album-Art-Tool running on your Volumio-Device!
#### Album-Art-Tool is integrated in the NR1-UI (you need to select it during setup), if you don't use NR1-UI, please install [this](https://github.com/Maschine2501/Album-Art-Tool) on your Volumio device.

```
sudo apt install -y git

git clone https://github.com/Maschine2501/NR1-UI-Remote.git

sudo chmod +x NR1-UI-Remote/install.sh

bash NR1-UI-Remote/install.sh
```
## Please be patient! The installation takes a lot of time!
### (on a raspberry pi Zero around 3 hours!!!)

## Now just do a reboot:
```
reboot
```
# Here you are, all installed ;)
---

## If something is wrong:
### check the journal!

#### For NR1UI:
```
sudo journalctl -fu nr1ui.service
```


### Stop the service (the program):
```
sudo systemctl stop nr1ui.service
````

### Start the service (the program):
```
sudo systemctl start nr1ui.service
```