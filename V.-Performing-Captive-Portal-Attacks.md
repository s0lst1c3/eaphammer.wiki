_Note: you will need to generate a certificate in order to perform this attack against most EAP networks. Please refer to [I. x.509 Certificate Generation](https://github.com/s0lst1c3/eaphammer/wiki/I.-x.509-Certificate-Generation) for instructions on how to do this._

_Note: you will need RADIUS creds in order to perform this attack against EAP implementations that use mutual authentication protocols such as MS-CHAPv2 for inner authentication. Please refer to [VIII.1 - Considerations When Attacking WPA2-EAP Networks](VIII.-Attacking-WPA-EAP-and-WPA2-EAP-Networks#viii1---considerations-when-attacking-wpa2-eap-networks) for additional information._

To perform a captive portal attack using eaphammer, use the --captive-portal flag as shown below.
```
./eaphammer --bssid 1C:7E:E5:97:79:B1 \
    --essid HappyMealz \
    --channel 149 \
    --interface wlan0 \
    --captive-portal
```
This will cause eaphammer to execute an evil twin attack in which the HTTP(S) traffic of all affected wireless clients are redirected to a website you control. Eaphammer will leverage Apache2 to serve web content out of /var/www/html if used with the default Apache2 configuration. Future iterations of eaphammer will provide an integrated HTTP server and website cloner for attacks against captive portal login pages.
