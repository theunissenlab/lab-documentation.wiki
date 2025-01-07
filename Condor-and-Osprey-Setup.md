## Received new raid arrays from gallant lab
Specs:
* 120tb raw storage
* [raid controller that supports RAID5/6](https://www.supermicro.com/en/products/accessories/addon/AOC-S3108L-H8iR.php)
* 96gb RAM
* 256 gb SSD
Notes:
* In previous lab, I setup software raid controllers using Ubuntu 16.04 and ZFS. Given we dont need to do software RAID, I will use Ubuntu 22.04, and download drivers for the raid controller.
* Ideally we will set this up to be RAID5 or RAID6, enabling ~100TB servers
* Currently, they are located in LKS, however we could move them to NAF if we can get high speed internet down there.


Setup Notes (condor and osprey):
1. Install Ubuntu 22.04 user fet pw fff via flash drive (labelled U22.04)
- Install ssh `sudo apt install openssh-server`

2. Setup RAID arrays (CTRL-F2 on startup, brings you to AVAGO3108 MEGARAID BIOS CONFIG)
- Single RAID-5 Volume, using all drives (could change this to be multiple volumes if we want.)
3. Set up raid mount:
- get size of drive: `sudo fdisk -l /dev/sda` 
- set up drive: `sudo parted /dev/sda`
- confirm you are on the right drive `(parted) print free /dev/sda` (should be no partitions all free)
- `(parted) mklbael gpt`
- make one partition taking up whole drive `(parted) mkpart primary 0% 100%`
- confirm it worked `(parted) print`
- exit parted `q`
- format the partition: `sudo mkfs.ext4 /dev/sda1` (this takes a couple seconds)
- make the folder `sudo mkdir -p /mnt/nfs_share`
- `sudo chown -R nobody:nogroup /mnt/nfs_share/`
- `sudo chmod 777 /mnt/nfs_share/`
- get UUID for sda1 `sudo blkid /dev/sda1`
- set line in /etc/fstab `UUID=<UUID>      /mnt/nfs_share  auto    rw,user,auto    0       0`
- mount drive: `mount /mnt/nfs_share`
- confirm it is mounted `df -H`
4. setup NFS share
- install package `sudo apt install nfs-kernel-server`
- add to exports `sudo vim /etc/exports` and add `/mnt/nfs_share *(rw,secure,hide,root_squash,sync,subtree_check,anonuid=99,anongid=99)`
- update and restart nfs `sudo exportfs -a` `sudo systemctl restart nfs-kernel-server`

**TODOS**
- get python environments set up, and luigi

## Logan python environment setup

1. First install vscode: `sudo snap install code --classic`
2. [Install Conda](https://conda.io/projects/conda/en/latest/user-guide/install/linux.html)
3. Setup github `gh auth login` and add in auth token from github
4. installing theunissenlab packages: *note had to install hdbscan via conda* `gdrive_python  load_intan_rhd_format  python-neo  solid-garbanzo  soundsep2  soundsig`
5. cloned songephys and installed requirements.txt * had to apt-get install build-essentials*
6.  add `/home/lthomas/Code/songephys/bin` to my PATH in my bashrc

## Luigi Setup
For now, the luigi scheduler is running on a screen on condor

## Emu setup
Emu is setup the same as condor and osprey, except has `minicom` installed via:

`sudo apt install minicom`

## Setting Up OpenVpn Server on finch

First copy over `easy-rsa` dir from zebra

Generate new server key for finch
`./easyrsa build-server-full finch nopass`

then copy both `finch.key` and `finch.crt` to `/etc/openvpn/`

Edit `/etc/openvpn/server.conf` to reflect edits made in zebra's

Then Need to allow port 1192 through the firewall, and make sure that the ip tunnel is set up. need to confirm openvpn ip

https://blog.ssdnodes.com/blog/tutorial-installing-openvpn-on-ubuntu-16-04/
and
https://blog.opstree.com/2021/08/17/openvpn-a-custom-iptables-journey/#:~:text=Iptables%20works%20along%20with%20OpenVPN,specific%20rules%20applied%20for%20OpenVPN.
and 
https://community.openvpn.net/openvpn/wiki/EasyRSA3-OpenVPN-Howto


# Now installing slapd on finch

`sudo apt install slapd`
set ldap password to `fff`
`sudo apt install ldapscripts`

Migrating LDAP server from zebra to finch


ON ZEBRA: make backups of config, and database:
```
sudo slapcat -n 0 -l config_backup_230213.ldif
sudo slapcat -n 1 -l data_backup_230213.ldif
```

move those over to finch
`rsync *230213.ldif finch:/home/ubuntu/zebra_ldap_230213`

ON FINCH:

stop LDAP `sudo systemctl stop slapd`

backup clean slap.d `sudo mv /etc/ldap/{slapd.d,slapd.d-backup-after-fresh-install}`

load backup config db 

added LDAP to reflect zebra in `/etc/nsswitch.conf`

editing pam.d/common-* to reflect zebra

```
# here are the per-package modules (the "Primary" block)
auth    [success=2 default=ignore]      pam_unix.so nullok_secure
auth    [success=1 default=ignore]      pam_ldap.so use_first_pass
```

what worked for ldap:
`sudo apt-get install libpam-ldapd`
and configuring for `ldap://localhost`

## Setting up bond0 load balancing
These servers have 2 ethernet devices, which means we can use both to load balance and double bandwith. I saved the script to set this up in the ~/admin_scripts folder on both servers, however it ammounts to the following commands:
```
# Create the bond
sudo nmcli con add type bond con-name bond0 ifname bond0 bond.options "mode=balance-rr"

# Add your interfaces to the bond
sudo nmcli con add type bond-slave ifname eno1np0 master bond0
sudo nmcli con add type bond-slave ifname eno2np1 master bond0

# Configure bond0 to use DHCP (since you're currently using DHCP)
sudo nmcli con modify bond0 ipv4.method auto

# Disable the original connections
sudo nmcli con down "Wired connection 1"
sudo nmcli con down "Wired connection 2"

# Bring up the bond
sudo nmcli con up bond0
```

## Finch debugging

IT told us we had a trojan on finch. to check this I disabled login by non root users and disabled non-password logins

To disable non root logins I removed user write on `/auto` so that `autofs` cannot mount fhome etc. This disables ssh logins to non root users. ubuntu will still be able to be accessed via ssh keys

I changed `/etc/ssh/sshd_conf` to be the same as zebras, namely disabling non-password logins