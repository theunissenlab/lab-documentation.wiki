Savio is one of three Berkeley Research Computing (BRC) high performance computing (HPC) clusters provided by the university. 

# Getting a user account

(and associated "once only" steps)

http://research-it.berkeley.edu/services/high-performance-computing/getting-account

1. Fill out [this account request form](https://docs.google.com/a/berkeley.edu/forms/d/e/1FAIpQLSc0ad8RZuetjRH8CaenEjzVWGtpXvhpphofI543h_biugERYQ/viewform).
Choose "Savio" as the cluster you'd like to access.
(The Theunissen lab has two projects, "ac_birdpow" and "fc_birdpow". I chose "fc_birdpow" and will come back to update this once I figure out whether that was the right choice or not...)

2. You should get an email requesting you to fill out [this access agreement form](http://research-it.berkeley.edu/services/high-performance-computing/user-access-agreement-form)

http://research-it.berkeley.edu/services/high-performance-computing/logging-savio

3. Once your account is active, fill out [this form](https://docs.google.com/a/berkeley.edu/forms/d/e/1FAIpQLScvGCdvrPULuXJpH5vTfCe2TwXodn76hVblQxHqUxOskUXXug/viewform) to link your CalNet (or Facebook/Google/LinkedIn) account to your BRC HPC account.

4. Download the Google Authenticator app on your phone (this will be used to create one-time passwords for logging into Savio)

# Connecting to Savio

[tutorial intro here](https://github.com/ucberkeley/savio-training-intro-2017/blob/master/intro.md)

1. Open the Google Authenticator app on your phone

2. Connect via SSH to hpc.brc.berkeley.edu: `ssh <username>@hpc.brc.berkeley.edu`. You will be prompted for your PIN, and a one-time password which will be displayed in the Google Authenticator app 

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

# Using Theano on the Savio GPU cluster

TODO

Include the following line in your job script: `#SBATCH --partition=savio2_gpu`

[This page](http://deeplearning.net/software/theano/tutorial/using_gpu.html#testing-theano-with-gpu) has a simple script to verify that you are using the GPU (and not the CPU)