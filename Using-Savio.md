Savio is a high performance computing (HPC) cluster provided by the university.

# Connecting to savio

BLah blah blah

[tutorial intro here](https://github.com/ucberkeley/savio-training-intro-2017/blob/master/intro.md)

summarize it?

# Accessing the lab network from savio

It will probably be useful to access the lab network and tdrive from savio in order to copy data to the HPC cluster. Here's how to do that.

1. While on a savio node, create a rsa key in `/global/home/users/username/.ssh` with `ssh-keygen -t rsa -f id_rsa_savio`

2. Edit `/global/home/uesrs/username/.ssh/config` on savio to tell it to use the correct key and point it to the host (**zebra**)

```
Host TheunissenLab
  User USERNAME_ON_FET_CLUSTER
  IdentityFile ~/.ssh/id_rsa_savio
  HostName 169.229.219.171
```

3. Copy the public key onto the FET cluster into `/auto/fhome/USERNAME_ON_FET_CLUSTER/.ssh/` directory