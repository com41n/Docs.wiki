# Proxmox things

# Ansible

# Ui

# Windows

# Step-CA
### initial install
Create apt file /etc/apt/sources.list.d/smallstep.list:
``` deb [signed-by=/etc/apt/trusted.gpg.d/smallstep.asc] https://packages.smallstep.com/stable/debian debs main ```
Commands to set up step ca:
```
step ca init
