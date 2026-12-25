A connection uses TLS when any option of TLS is given. It then never runs without it, and fails when the server answers without TLS.

| Option | In `mysql.ini` | Value |
| --- | --- | --- |
| `SSL_ENABLE` | `ssl_enable` | require TLS |
| `SSL_VERIFY` | `ssl_verify` | verify the certificate of the server and its name |
| `SSL_CA_FILE` | `ssl_ca_file` | certificate authorities, a file |
| `SSL_CA_PATH` | `ssl_ca_path` | certificate authorities, a folder |
| `SSL_CRL_FILE` | `ssl_crl_file` | revocation lists, a file |
| `SSL_CRL_PATH` | `ssl_crl_path` | revocation lists, a folder |
| `SSL_CERT_FILE` | `ssl_cert_file` | certificate of the client |
| `SSL_KEY_FILE` | `ssl_key_file` | key of the client |
| `SSL_CIPHER` | `ssl_cipher` | ciphers of TLS 1.2 allowed, by their OpenSSL names |
| `TLS_VERSION` | `tls_version` | versions allowed, as `TLSv1.2,TLSv1.3` |
| `SSL_FINGERPRINT` | `ssl_fingerprint` | SHA1 to SHA512 fingerprint the certificate of the server must have |

On `localhost`, `127.0.0.1` and `::1` the name is not checked, and the authority only when one is given. A fingerprint suits a certificate signed by no authority. [mysql_get_tls](mysql_get_tls) gives the version and cipher in use. On Windows, `SSL_CIPHER` and `TLS_VERSION` cannot be set together, and only the ciphers without `ECDHE` can be chosen.

```ini
hostname = db.example.com
username = game
password = ${MYSQL_PASSWORD}
database = game
ssl_verify = true
ssl_ca_file = ca.pem
```
