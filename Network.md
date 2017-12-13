# Network summary

[ network diagram will go here ]

| **hostname**  | **ws**  | **location**  | **description** |
|---|---|---|---|
| zebra  |   | data center  | Where `fhome` lives and is connected directly to `tdrive`; virtually connected to *finch* with IPsec. Is also the VPN gateway.  |
| finch  |   | LKS  | Runs dhcp (assigns ip addresses to mac addresses), dns (maps domain names to ip addresses, computers on the network look up ip's using *finch*).  |
| tdrive  |   | data center  | Data storage (13TB?) |
| aquila  | x  | LKS  | 64GB RAM, GPU  |
| corvus  | x  | LKS  | 64GB RAM, GPU  |
| --  | x  | LKS | motherboard RMA'd  |
| goats  | x  | LKS  | 32GB RAM  |
| sirius  | x  | LKS  |   |
| strfinator  | x  | LKS  |   |
| chubbyninja  | x  | 125 NAF  | not connected to the rest of the network  |
| pumpkin  | x  | 125 NAF  | not connected to the rest of the network  |

### What is `tdrive`?

We store data on it. It is virtually mounted at `/auto/tdrive/` on individual workstations (through `autofs` and `ldap`). 

### What is `fhome`?

Users home directories, physically stored on **zebra** and virtually mounted on individual workstations at `/auto/fhome/`. Don't store data in `fhome` because there isn't much space! Store data in `tdrive` instead!

# Setting up a new computer

1. Assign the desired hostname to the computer
2. Plug the computer into a ethernet port on our internal network (one of the 8 ports in LKS). *finch* assigns it an IP address.
3. Copy the script `activate-netlogin.sh` from *zebra* (located at `home/ubuntu/activate-netlogin.sh`) onto the new computer and run it.
4. Set up ssh by installing it with `sudo apt-get install ssh` and start it by `sudo service sshd start`
5. Write this to the file `/etc/lightdm/lightdm.conf.d/50-manual-login.conf`:
```
[Seat:*]
greeter-show-manual-login=true
allow-guest=false
```

#### Software that you should probably install on all workstations

* ssh

* screen

* htop

* git

* anaconda (if you use it)

# Setting up a new user

1. ??
2. Ask frederic
3. ??

# Troubleshooting

### Login loop after rebooting or /auto/fhome not accessible

* Press Ctrl-Alt-F1 (or enter a shell). As the "ubuntu" user run the command `sudo service autofs restart`. This resolves a timing bug between when fhome is mounted and when the network becomes accessible.

* You should be able to see fhome and tdrive now. (Check with `ls /auto/fhome` and `ls /auto/tdrive`). If not, you may need to rerun the `activate-netlogin.sh` script from above, in particular the line `pam-auth-update`. Then do `sudo service autofs restart` again.

### Reset LDAP user password

* From ubuntu user on *zebra*, run `sudo ldapsetpasswd USERNAME`
