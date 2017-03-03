Masterpassword browser plugin v2.1 and later requires additional software installed to be able
to store your master key in the OS' key vault. (see [[Webextensions]]).
Refer to the OS of your choice:

* [[NativeBridge-Linux]]
* [[NativeBridge-Windows]]
* NativeBridge-OSX (not yet available)

#troubleshooting

* Did you install the helper software?

* Open the browser log (typically Ctrl + Shift + J) and try again. 

 * The last line will likely be "pwvault_gateway failed ..." If the line above says File does not exist or permission error, the helper is not correctly installed.

 * if you see stderr output from .. the helper is installed, but malfunctioning. The message given may guide you further