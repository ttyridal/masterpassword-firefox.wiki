# A bright new world
Mozilla is making fundamental changes to how addons like MasterPassword for firefox are written and work.
This means that some features have to change, some are more difficult to implement, and some may be impossible.

In MasterPassword for Firefox's case the following areas are problematic:

## Credential Store
Saving the master key in os' credential store (keyring, kwallet, etc) will need to install an 
external program going forward.

[[NativeBridge-Linux]]

Windows and Mac versions are not yet available

## Keyboard shortcut
The shortcut (Alt-Shift-P on linux/windows, Ctrl-Shift-P on mac) is not configurable from the plugin,
and, to my knowledge, neither from Firefox itself.

It's also not possible to auto-hide the plugin-dialog after completing the password.