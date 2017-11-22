# Network summary

[ network diagram will go here ]

*zebra* - located at colo, this is where `fhome` lives and is connected directly to `tdrive`

*finch* - located in LKS, runs dhcp (assigns ip addresses to mac addresses), dns (maps domain names to ip addresses), IPsec (creates virtual link between *finch* and *zebra*)

*sirius, strfinator, goats, ...* - individual workstations

*chubbyninja, pumpkin* - located in 125 NAF, these are not connected to the rest of the network

[[ See more details here | Computers ]]

### What is tdrive?

store data on it

### What is fhome?

users home directories, physically stored on **zebra** hard drive. dont store data in fhome because there isnt much space! store data in tdrive!

# Setting up a new computer

1. Assign the desired hostname to the computer
2. Plug the computer into a ethernet port on our internal network (one of the 8 ports in LKS). *finch* assigns it an IP in the subnet.
3. Copy the script `activate-netlogin.sh` from *zebra* (located at `home/ubuntu/activate-netlogin.sh`) onto the new computer and run it.

# Setting up a new user

1. ??

# Troubleshooting

### Login loop after rebooting or /auto/fhome not accessible

* Press Ctrl-Alt-F1 (or enter a shell). As the "ubuntu" user run the command `sudo service autofs restart`. This resolves a timing bug between when fhome is mounted and when the network becomes accessible.

### Reset LDAP user password

* From ubuntu user on *zebra*, run `sudo ldapsetpasswd USERNAME`
