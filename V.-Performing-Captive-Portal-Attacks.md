_Note: you will need to generate a certificate in order to perform this attack against most EAP networks. Please refer to [I. x.509 Certificate Generation](https://github.com/s0lst1c3/eaphammer/wiki/I.-x.509-Certificate-Generation) for instructions on how to do this._

_Note: you will need RADIUS creds in order to perform this attack against EAP implementations that use mutual authentication protocols such as MS-CHAPv2 for inner authentication. Please refer to [VIII.1 - Considerations When Attacking WPA2-EAP Networks](VIII.-Attacking-WPA-EAP-and-WPA2-EAP-Networks#viii1---considerations-when-attacking-wpa2-eap-networks) for additional information._

_Note: you will need a template from which to build the captive portal. There are two example templates included with eaphammer, but they aren't designed to be particularly convincing. Using eaphammer's integrated portal cloaner is high recommended. ___link here-___



To perform a captive portal attack using eaphammer, use the --captive-portal flag as shown below.
```
./eaphammer --bssid 1C:7E:E5:97:79:B1 \
    --essid HappyMealz \
    --channel 149 \
    --interface wlan0 \
    --captive-portal
```
This will cause eaphammer to execute an evil twin attack in which the HTTP(S) traffic of all affected wireless clients are redirected to a website you control. Eaphammer will leverage Apache2 to serve web content out of /var/www/html if used with the default Apache2 configuration. Future iterations of eaphammer will provide an integrated HTTP server and website cloner for attacks against captive portal login pages.

# Logging Keystrokes and Capturing Credentials

When a user visits a captive portal login page served by EAPHammer, their credentials can be captured in two ways:

1. **Form Submission** - The user enters their credentials into the portal's input fields and submits the login form. When this occurs, the credentials are sent to EAPHammer as a POST request and subsequently logged.
2. **Keystroke Capture** - EAPHammer's captive portal includes a browser-based keylogger that monitors all input fields within the login page. Each time the user enters or deletes a character from an input field, the field's current value is sent to EAPHammer in realtime. The results are stored in a  `user.log` file which is created in EAPHammer's root directory, along with a user ID, input field ID, and metadata about the user's device. This allows the operator to gather credentials even if the user decides not to submit the form.

So long as the selected portal template has a login form, both of these options will be enabled by default.

# Payload Delivery

Some portal templates support payload delivery, allowing the captive portal page to be used to prompt the user install implants or rogue certificates. For security reasons, EAPHammer will only serve payloads that have been placed in the `payloads` directory. To serve a payload using a captive portal, first place it into this directory, then use the `--payload` flag to select it by name.

```
./eaphammer --captive-portal -e guestnet -i wlan0 --portal-template rogue-cert-prompt --lhost 10.0.0.10  --payload secure.crt
```

