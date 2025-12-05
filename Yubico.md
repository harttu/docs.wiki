# Terminologiaa

## FIDO

### Toimintaperiaate
 - Palvelu (esim. Google) pyytää rekisteröintiä.
 - YubiKey tai muu laite luo avainparin (public/private key).
 - Palvelu saa public keyn, yksityinen avain jää laitteeseen.
 - Kirjautuessa palvelu lähettää haasteen.
 - Vain laitteesi voi allekirjoittaa sen → todistus oikeasta käyttäjästä.

### U2F (FIDO U2F) 
Vuosi: ~2014 
Käyttö: 2FA (toisen vaiheen todennus)
Rajoitus: Ei tue PIN:iä, biometriaa, käyttäjän vahvistusta tietyllä tasolla.

### FIDO2 
 - parantaa U2F:n puutteet
 - WebAuthn API: selaimet voivat kirjautua ilman salasanaa
 - CTAP2: laaja kommunikointistandardi
 - PIN/biometrinen käyttö: luotettava käyttäjän tunnistus
 - Resident keys: avain voidaan tallentaa laitteeseen → kirjautuminen ilman salasanaa tai käyttäjänimeä (passkey)

## Install in Linux

```bash
sudo apt install yubikey-manager
sudo apt install yubikey-manager-qt   # (GUI-versio)
```

```bash
sudo apt install libpam-u2f yubico-pam # install libraries (debian)

# luo Yubikeylle U2F-avain
mkdir -p ~/.config/Yubico
pamu2fcfg > ~/.config/Yubico/u2f_keys # creates FIDO U2F avaimet
```

```bash
vim /etc/pam.d/sudo
# auth required pam_u2f.so # if password plus yubikey
# auth sufficient pam_u2f.so cue # if only yubikey is enough
```

## How to use
```bash 
ykman
```