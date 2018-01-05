# Network summary

[ network diagram will go here ]

### What is `tdrive`?

We store data on it. It is virtually mounted at `/auto/tdrive/` on individual workstations (through `autofs` and `ldap`). 

### What is `fhome`?

Users home directories, physically stored on **zebra** and virtually mounted on individual workstations at `/auto/fhome/`. Don't store data in `fhome` because there isn't much space! Store data in `tdrive` instead!

# Setting up a new computer

1. Assign the desired hostname to the computer
2. Plug the computer into a ethernet port on our internal network (one of the 8 ports in LKS). *finch* assigns it an IP address.
3. Copy the script `activate-netlogin.sh` from *zebra* (located at `home/ubuntu/activate-netlogin.sh`) onto the new computer and run it. Just take the default responses when prompted.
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

* cuda, cudnn if GPU (see below)

* nvidia driver (if theres a graphics card)

* python-tk

#### Nvidia driver, cuda, cudnn

```
sudo apt purge nvidia-*
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt update
sudo apt install nvidia-381
```

* Add `LD_LIBRARY_PATH` and `CUDA_HOME` to path (set in bashrc)

```
export CUDA_HOME=/usr/local/cuda
export LD_LIBRARY_PATH=$CUDA_HOME/lib64:$LD_LIBRARY_PATH
export PATH=$CUDA_HOME:$PATH
```
* Install cuda and cudnn. This involves running a cuda install script and then adding cudnn files to /usr/local/cuda/lib64 and /usr/local/cuda/include

* Install a working version of libgpuarray (http://deeplearning.net/software/libgpuarray/installation.html). I had to build it from source (clone and build) but you might be able to just use conda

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
