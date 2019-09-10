Certificates that are created or imported with EAPHammer are stored for future use in the `certs` directory. CA certificates are stored in `certs/ca`, and full certificate chains (with integrated private keys) are stored in `certs/server`. To view a list of all certificates currently in Cert Wizard's inventory, along with their basic attributes, use `--cert-wizard list` as shown below:
```
./eaphammer --cert-wizard list
```