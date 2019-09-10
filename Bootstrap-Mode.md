The `--bootstrap` flag is shorthand for `--cert-wizard create --self-signed`.

In other words, this:
```
./eaphammer --bootstrap --cn MySecureWiFi.biz
```
…is logically equivalent to:
```
./eaphammer --cert-wizard create --self-signed --cn MySecureWiFi.biz
```