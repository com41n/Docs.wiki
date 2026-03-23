# Proxmox things

# Ansible

# Ui

# Windows

# Step-CA
### initial install
Create apt file /etc/apt/sources.list.d/smallstep.list:
``` deb [signed-by=/etc/apt/trusted.gpg.d/smallstep.asc] https://packages.smallstep.com/stable/debian debs main ```
Commands to set up step ca:
```bash
step ca init
```
creating Root cert:
```bash
step ca root --ca-url https://192.168.11.134 --fingerprint 2b679b533f8bafdd7a5d0284c43b96dcb523b999c7e505b43395ee4ee1eed09e > root_ca.crt
``` 
setting up config:
```bash
step ca provisioner list --ca-url https://192.168.11.134 --root /etc/step-ca/certs/root_ca.crt
```
step ca provisioner options:
```bash

```