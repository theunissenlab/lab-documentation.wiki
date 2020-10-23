To access our data remotely, you can do so by mounting our remote data drives (e.g. zdrive) so that you can access files on your laptop/home computer. So far this has been solved Mac by Logan, but similar procedures should be possible for Windows / Linux.

## OSX

You can mount zdrive locally on OSX via any of the workstations if you can connect to the VPN. If you cannot connect to the VPN for whatever reason, you can mount via zebra which is publicly accessible.

* Make sure you have brew installed [https://brew.sh/](https://brew.sh/)

* Install osxfuse and sshfs:  `brew cask install osxfuse` then `brew install sshfs`

* If not using VPN, make sure you have ssh-key access to zebra

* Make a folder to mount: `mkdir zdrive` (suggest to use `mkdir /auto/zdrive`)

* Run `sudo sshfs -o allow_other,defer_permissions,noapplexattr,noappledouble,IdentityFile=/Users/<USERNAME>/.ssh/id_rsa <USERNAME>@169.229.219.171:/auto/zdrive zdrive` where zdrive is the local folder you want the mount to be on. Note you have to spell out the ip because running this on sudo uses sudo’s sshconfig which dosnt have all of your local defs. Also change `/Users/<USERNAME/.ssh/id_rsa` to wherever your id_rsa is. (You cant use `~` because sudo has a different `~` than you do.)

This will mount it and allow you to get any files accessible to <USERNAME>@zebra user all files created locally then will get permissions as if <USERNAME>@zebra created them. If you have your vpn set up you can obviously do this with any accessible server and drive (can replace zebra's IP above with your preferred host name).

### Unmounting

To unmount use `umount -f zdrive`

## Ubuntu

Mounting remotely on ubuntu is similar to the intructions for OSX.

* Install sshfs: `sudo apt install sshfs`

* Make a local location to mount, e.g.: `mkdir /auto/zdrive`

* While connected to the VPN, `sudo sshfs -o allow_other,IdentityFile=/home/kevin/.ssh/id_rsa <USERNAME>@<HOSTNAME>:/auto/zdrive/ /auto/zdrive` where <USERNAME> is your username on the lab network and <HOSTNAME> is one of the lab workstations, e.g. aquila. If you do not have VPN access for some reason, you can use the public ip of zebra instead: 169.229.219.171.

