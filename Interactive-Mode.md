This is Cert Wizard's default mode of operation. It can be activated by using either `--cert-wizard` or `--cert-wizard interactive`.

Interactive mode walks the user through a series of guided prompts in order to create a self-signed server certificate and private key, which are added to EAPHammer's static configuration.

Example:
```
./eaphammer --cert-wizard
```
OR
```
./eaphammer --cert-wizard interactive
```