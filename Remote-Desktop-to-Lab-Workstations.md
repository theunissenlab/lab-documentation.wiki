You can use TeamViewer for free, but they seem to be getting more strict with their license. Alternative is to set up remote desktop on ubuntu. ONLY USE THIS WITHIN THE VPN, DO NOT EXPOSE TO INTERNET DIRECTLY.

## Remote Desktop (to Ubuntu)

* Go to `Settings > Sharing > Turn on Screen Sharing` (if you can't find that, try searching for the program Desktop Sharing)

* Set it to be password protected on the network, turn off the option that says you must confirm each access to this machine (otherwise you have to confirm incoming connections while physically at the computer)

* Note down the server address (if you don't see it, its of the form `vnc://<hostname>`).

* In terminal, type `gsettings set org.gnome.Vino require-encryption false`. _This is required to connect from Mac and Windows. It makes encryption optional, which makes it doubly important to only use this through our VPN_. 

* If you get compatibility issues when connecting, try this: https://gerard.wordpress.com/2014/11/23/fix-screen-sharing-mac-os-x-ubuntu/

* If you are still getting issues, set up remote desktop using [Xtightvnc by following the instructions here](https://github.com/theunissenlab/lab-documentation/wiki/vnc-remote-desktop-server-working), then add a port to the commands below (5900->5910 depending on your vncport)

### Connect from Mac

* Connect to VPN

* From Finder's menu, go to Go > Connect to Server...

* Put in the remote server address from above (e.g. `vnc://<hostname>`)

### Connect from Windows

* Connect to VPN

* TBD - try following instructions from here https://www.howtogeek.com/429190/how-to-set-up-remote-desktop-on-ubuntu/