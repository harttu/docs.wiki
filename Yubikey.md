# Yubikey



## Yubikey Linux sudo
Install lib
```bash
sudo apt install libpam-u2f
``

Add key to user dir from
```bash
mkdir -p ~/.config/Yubico
pamu2fcfg > ~/.config/Yubico/u2f_keys
#pamu2fcfg >> ~/.config/Yubico/u2f_keys
chmod 600 ~/.config/Yubico/u2f_keys
```
Add to */etc/pam.d/sudo*

```bash
auth sufficient pam_u2f.so
```

```bash
auth required pam_u2f.so
```

Try
```bash
sudo ls
``

