#Webextension NativeBridge for KWallet / Gnome Keyring

download: [pwvault_gateway_dbus.py](https://raw.githubusercontent.com/ttyridal/masterpassword-firefox/webextension_port/native_bridge/linux_dbus/pwvault_gateway_dbus.py)

and run it with 
```
python pwvault_gateway_dbus.py install firefox gnome
```
for Gnome Keyring or
```
python pwvault_gateway_dbus.py install firefox kde
```
for kde KWallet (kde4 and kde5 supported)

This will install the binary at `~/bin` and necessary configurations at `~/.mozilla/...`

Alternatively you can install the bridge for all users by adding the keyword `--global` after install, which will install to `/usr/local/bin`