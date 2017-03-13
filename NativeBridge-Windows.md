Before installing, the Windows visual c++ redistributable must be present on your system, please [download](https://www.microsoft.com/en-gb/download/details.aspx?id=48145#) and install first.


[msi installer, 64bit](https://github.com/ttyridal/masterpassword-firefox/releases/download/v2.1.0b2/pwvault_gw_installer_x64.msi)

[msi installer, 32bit](https://github.com/ttyridal/masterpassword-firefox/releases/download/v2.1.0b2/pwvault_gw_installer_x86.msi)


If you don't have install rights on your computer, you can extract the exe from the msi and
run `c:\program files\ttyridal\pwvault_gw\pwvault_gw.exe install` which will configure Firefox to find the bridge at the current 
location. (you should run that with full path)

## Trouble shooting
Verify that the gateway is working in a terminal window:
 `pwvault_gw.exe test pwget`

### Missing dlls
See top of this document, reinstall (or "repair") the pwvault_gw

