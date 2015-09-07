Welcome to the masterpassword for Firefox wiki!

This is a Firefox addon implementing the masterpassword algorithm invented by Maarten Billemont. You can visit his website at [masterpasswordapp.com](http://masterpasswordapp.com).

**Please note that this plugin is not affiliated with mr Billemont**

# Why use MasterPassword
One of todays main security challenges on the web is passwords. You typically have to login at many different sites, and remembering a different password for every site is hard. Unfortunately, one of the sites you use will sooner or later be hacked, and passwords leaked. If that password is reused on other sites, the hackers will have access to all your accounts.
MasterPassword can help. With one master key a unique password can be generated for each site. When you need to login, this addon will complete the site password for you. And it is impossible to guess the master password from a site password. Read more at [masterpasswordapp.com](masterpasswordapp.com)
The MasterPassword algorithm is standardized. You can find app's for Ios, Android, Windows, Mac and Linux.

One of MasterPasswords strong points is that neither the master or site password is stored anywhere. The site password is rather generated mathematically every time. This is in clear contrast to many other password managers, like Firefox' built in password manager. If your computer or browser is hacked, solutions where the password is stored can give away all your passwords! Similar dangers exists with cloud based solutions.


# Installation
Download from the Mozilla addon store: 
* [Latest beta](https://addons.mozilla.org/firefox/downloads/latest-beta/583040/addon-583040-latest.xpi)
* [Latest stable](https://addons.mozilla.org/firefox/downloads/file/337000/masterpassword_for_firefox-1.0-fx.xpi)

or from the [github release pages](https://github.com/ttyridal/masterpassword-firefox/releases)


# Privacy mode
This addon is marked as respecting privacy mode.  When used from a private window no username or site settings will be stored. (note that settings -> privacy -> "firefox will never remember history" makes all your browsing considered private)

# Changing the site name
Many sites (like google) have localized url's (google.de, google.co.uk etc). It is recommended that you use the global (ie google.com) as the site name in such cases.

When you first open masterpassword on a localized domain, that domain will be suggested in masterpassword. You can change this. It will be remembered for your next visit.

If you have several accounts at a domain, it is suggested to prefix the site name with something like "username@" (ie myself@google.com). The site name in masterpassword will change to a dropdown if you have multiple variants.

# OS password vault integration
OSes like Linux and OSX (unfortunately not Windows) contains an encrypted database for storing
passwords. The Masterpassword for Firefox addon can make use of this for storing the master key.
It is convenient, but please note that, in the authors opinion, this will lessen your
password security. Read more [here](https://github.com/ttyridal/masterpassword-firefox/blob/master/README.md#kwallet-gnome-keyring-security)