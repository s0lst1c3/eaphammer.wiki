If the private key is password protected and encrypted, you'll be prompted to input a passphrase when you run `--cert-wizard import`. Alternatively, you can skip the prompt by providing the password using the `--private-key-passwd` flag. For example:
```
./eaphammer --cert-wizard import 
 --server-cert /path/to/fullchain.pem 
 --private-key /path/to/server_key.pem 
 --private-key-passwd whatever
```