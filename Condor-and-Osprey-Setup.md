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

Following instructions from H[Here](https://blog.ssdnodes.com/blog/tutorial-installing-openvpn-on-ubuntu-16-04/)
`sudo apt install openvpn easy-rsa`

```
$ make-cadir ~/openvpn-ca
$ cd ~/openvpn-ca
```

Then change these lines in `openvpn-ca/vars`

```
# These are the default values for fields
# which will be placed in the certificate.
# Don't leave any of these fields blank.
export KEY_COUNTRY="US"
export KEY_PROVINCE="CA"
export KEY_CITY="Berkeley"
export KEY_ORG="UC Berkeley"
export KEY_EMAIL="theunissen@berkeley.edu"
export KEY_OU="Theunissen Lab"
```

Then source vars, and clean up environment and build the CA

```
source vars
./clean-all
./build-ca
```


