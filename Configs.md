# Step-CA configs
## ca.json
Located at `$(step path)/config/ca.json`. This is the main server config loaded at startup.
```json
{
        "root": "/etc/step-ca/certs/root_ca.crt",
        "federatedRoots": null,
        "crt": "/etc/step-ca/certs/intermediate_ca.crt",
        "key": "/etc/step-ca/secrets/intermediate_ca_key",
        "address": ":443",
        "insecureAddress": "",
        "dnsNames": [
                "ca.dorseynet.page",
                "192.168.11.134"
        ],
        "logger": {
                "format": "text"
        },
        "db": {
                "type": "badgerv2",
                "dataSource": "/etc/step-ca/db",
                "badgerFileLoadingMode": ""
        },
        "authority": {
                "provisioners": [
                        {
                                "type": "JWK",
                                "name": "corey.dorsey@dorseynet.page",
                                "claims": {
                                        "defaultTLSCertDuration": "8760h0m0s"
                                },
                                "key": {
                                        "use": "sig",
                                        "kty": "EC",
                                        "kid": "gMpakL4qxthCHuSbNHxu2KqrN-JKRsK4fGE13g-B9yU",
                                        "crv": "P-256",
                                        "alg": "ES256",
                                        "x": "TaYdxmhIOQywOlmO6Fw4oEYvvS-Ie1ZY7k0US9-OyKk",
                                        "y": "XWBn3kwU5t7hsh-8Ogcxiz6mkF6vTMCCZguEmONy7jM"
                                },
                                "encryptedKey": "eyJhbGciOiJQQkVTMi1IUzI1NitBMTI4S1ciLCJjdHkiOiJqd2sranNvbiIsImVuYyI6IkEyNTZHQ00iLCJwMmMiOjYwMDAwMCwicDJzIjoiWEp2bWZ1SF9EYld0LXZDUVNObEJPdyJ9.Zvl7Y2LzfcqevZHJ16SZVRlpP_Zwvd_FC6OBXQ7nxykGUFygF5ql9w.Olq_TWpIvR20bLr7.TX-FTt4-D_KjJNCxG-iU5qXCbkVZDpw3mZeyh7a63iwff5ZjnHtoX5Ci9n_4iiqi5K9tIG9O4CrJ-aLus9Z3s43Lmm9zMaH3LvCqNbpYZ_C2EHfvPn5wMjQv3K9YQzkTzsbVilmNCKRcODgPbn-1WMfEBM5LQTm276_MjFJ4b2wOzHO6xJyrc1o55jeIRpWdV_a_NGjHrthVTzkNBjT82VsLspyf3DXjr50ypkbKStgx0s5hiiMS82HgDZkriHmvRb2MBjjlsyPOmEZFpLikJBjsdr3udFykFTuYZ3qBfg3o6UzrIzQmN0uRLkH-weW6T2AXJO0_2MmauPJJvrU.uwd2LiFer1vMcM4Ml6D1hw"
                        },
                        {
                                "type": "ACME",
                                "name": "acme",
                                "claims": {
                                        "defaultTLSCertDuration": "8760h0m0s",
                                        "enableSSHCA": true,
                                        "disableRenewal": false,
                                        "allowRenewalAfterExpiry": false,
                                        "disableSmallstepExtensions": false
                                },
                                "options": {
                                        "x509": {},
                                        "ssh": {}
                                }
                        }
                ],
                "template": {},
                "backdate": "1m0s"
        },
        "tls": {
                "cipherSuites": [
                        "TLS_ECDHE_ECDSA_WITH_CHACHA20_POLY1305_SHA256",
                        "TLS_ECDHE_ECDSA_WITH_AES_128_GCM_SHA256"
                ],
                "minVersion": 1.2,
                "maxVersion": 1.3,
                "renegotiation": false
        },
        "commonName": "Step Online CA"
}
```

## Key Fields
| Filed | Description |
|-------|-------------|
| `root` | Path to root CA Cert |
| `crt` | Intermediate cert served to clients |
| `key` | Encrypted private key for intermediate |
| `address` | Listen address (`:443` = all interfaces) |
| `dnsNames` | SANs the CA responds to |
| `db.type` | Storage backend (`badgerV2` recommended) |

## defaults.json
Located at `$(step path)/config/default.json`
```json
{
        "ca-url": "https://ca.dorseynet.page",
        "ca-config": "/etc/step-ca/config/ca.json",
        "fingerprint": "2b679b533f8bafdd7a5d0284c43b96dcb523b999c7e505b43395ee4ee1eed09e",
        "root": "/etc/step-ca/certs/root_ca.crt"
}
```