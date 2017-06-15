<img align="right" src="https://lh3.googleusercontent.com/0FpZmWwnKfNOjLbzfFhuAe0mcbIC4rBPQJvVZhch3AKDE_WYq_InDW8cY7WNBJKd9xTWrPivyQ=s220-h140-e365">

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
* [Latest stable](https://addons.mozilla.org/firefox/downloads/latest/583040/addon-583040-latest.xpi)

or from the [github release pages](https://github.com/ttyridal/masterpassword-firefox/releases)

# Legacy API warning
![mozilla legacy api warning](https://user-images.githubusercontent.com/726063/27158318-54aa6456-5134-11e7-80a1-89cd1f5afbdc.png)

Don't worry. Masterpassword for Firefox has been rewritten for the new webextension API. The warning is currently present because the stable version is a duo-release to transition existing users over to webextension. A pure webextensions version will be released well ahead of time for Firefox 57