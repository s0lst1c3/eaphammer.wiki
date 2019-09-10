You can pass certificates and keys to EAPHammer manually at runtime, overriding the tool's static configuration. For example, the following command can be used to load a custom server cert, CA cert, and private key at runtime:
```
./eaphammer --creds 
 -e lolskillzshortage 
 -b 13:37:13:37:13:37 
 -i wlan0 
 --server-cert /path/to/server_cert.pem
 --ca-cert /path/to/ca_cert.pem
 --private-key /path/to/private_key.pem
```
Certificates and keys loaded at runtime are used once, and once only. EAPHammer then reverts to its active certificates and keys.

Certificates and private keys can be in any of the formats listed in Importing Certificates and Keys, so long as they are in PEM format. Additionally, the `--private-key-passwd` flag can be used to provide a private key password at runtime.