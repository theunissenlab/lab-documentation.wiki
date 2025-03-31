## TODO: Instructions

- Instructions for creating conda and accounts for condor and local machines
- make create_conda_env script that does the following
    - download and installs miniconda
    - clones songephys
    - installs songephys environment ‘song’
    - isolate suss code so its not imported

# 1- Songephys Setup

Note: The network is organized as 2 separate (but connected) subnetworks: The TLab network that you access from any desktop machine (ex aquilla, corvus..) and the data servers (ex condor). Any environment, software that you install under your account in one subnetwork will NOT "propagate" to the other and you will have to set them independently. 

## 1.1 - Install mini conda on your lab accounts under both the TLab network and Condor network:
Refer to this page for instructions, make sure you select the appropriate instructions (linux): https://www.anaconda.com/docs/getting-started/miniconda/install#macos-linux-installation




## 1.2 - Setup github ssh token on your lab accounts under both the TLab network and Condor network:

https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent

Note: you will have to restart the ssh agent each time you login (`eval "$(ssh-agent -s)"`) unless you do the following: (Ask LT!!)




## 1.3 - Creating songephys environment on your lab accounts under both the TLab network and Condor network:

Clone the songephys github where you store your code (ex: `auto/fhome/username/code` or `/nfs/zdrive/username/code`):

`git clone -b songephys-module [git@github.com](mailto:git@github.com):theunissenlab/songephys`

then go into the directory:

`cd songephys` 

and build the environment

`conda env create -f environment.yml`

then activate the environment

`conda activate song`

and then install the source code

`pip install -e .`



Copy probes to kilosort probe dir: Kilosort stores prb files for probes in ~/.kilosort/probes.

from songephys directory, copy the probes to the kilosort directory

`cp probes/* ~/.kilosort/probes`



## 1.4 - Setting up environment variables for the paths under your two accounts:

### 1.4.1 - Under Condor subnetwork (login to condor before setting these)

Open your bashrc file (~/.bashrc) with your preferred editor (vi, vim) and add the following lines:

`export DATA_DIR="/mnt/condor/Data/"` This is the root path to the raw data folder where data are transferred to from the acquisition computer in 131. These data are never touched after transfer. The exact path to raw data for a given experiment (=bird) is `/mnt/condor/Data/OperantEphys/<Birdname>`

`export SONGEPHYS_DIR="/mnt/condor/<username>/songephys_data/"` This is the path to the folder where you will append your analysis results in your own directory (ex spike sorting etc...)

`export PATH="/nfs/zdrive/<username>/<codeFolder>/songephys/bin":$PATH` This is the path to the code you cloned from github at step 3 on this network



### 1.4.2 - Under TLab subnetwork (login to your main desktop machine before setting these):

Open your bashrc file (~/.bashrc) with your preferred editor (vi, vim) and add the following lines:

`export DATA_DIR="/mnt/condor/Data/"` This is the root path to the raw data folder where data are transferred to from the acquisition computer in 131. These data are never touched after transfer. The exact path to raw data for a given experiment (=bird) is `/mnt/condor/Data/OperantEphys/<Birdname>`

`export SONGEPHYS_DIR="/path/to/local/ssd/"` (ex: on corvus `/mnt/Data/<username>/songephys-data/`) This is a path to a local SSD storage on which you want to refer to when running local code on your desktop machine and avoid data transfer over to condor

`export PATH="/auto/fhome/<username>/<codefolder>/songephys/bin":$PATH` This is the path to the code you cloned from github at step 3 on this network



# 2 - Process the data of your experiment

## 2.1 - Initial setup for an experiment (on Condor subnetwork)

Once your data is copied into `/mnt/condor/Data`


### 2.1.1 - Make your experiment folder under the condor subnetwork

`ssh condor`

`conda activate song` Activate your environment

`cd $SONGEPHYS_DIR` Go to root of the path to your own data folder under Condor

`mkdir -p OperantEphys/<BIRDNAME>` Make the folder for that experiment (=bird)

`song create-config OperantEphys/<BIRDNAME>` Create a project config file at `OperantEphys/<BIRDNAME>/project_config.yaml`

Edit that file to reflect accurate ML position of electrodes, and probe name. H10 is the standard Cambridge probe


### 2.1.2 - Generate filelists for this experiment (=bird).

ssh to condor and activate your song environment if not already done

`ssh condor`

`conda activate song` Activate your environment

`cd $DATA_DIR/OperantEphys/<BIRDNAME>` Go to your data directory e.g `/mnt/condor/Data/OperantEphys/<BIRDNAME>`

`song gen-filelists` generate txt files in `$DATA_DIR/OperantEphys/<BIRDNAME>/filelists`, 1 file per rhd folder in your raw directory (= 1 file per continuous recording with the Intan software = recording session). Each of these files contains the path to all files related to that recording session with respect to the experiment path `$DATA_DIR/OperantEphys/<BIRDNAME>/`:
the name of the settings file\n




## 2.2 - Setting up a site 

Now that we have a project, we can make our first site

We can see all the automatically detected sites by looking in `/mnt/condor/Data/OperantEphys/<BIRDNAME>/filelists`

first, make your site directory, 

`cd $SONGEPHYS_DIR/OperantEphys/<BIRDNAME>`

or

`cd /mnt/condor/user/songephys_data/OperantEphys/<BIRDNAME>`

`mkdir sites` 

now pick one of the filelists, and make a site directory for that filelist

lets say, you want to make a site for `filelists/RedXXX19XXM__241122_135651.txt`

first, you make a site directory (the name can be whatever you want, but make it descriptive

`mkdir sites/RedXXX19XXM_241122_135651_site1_op_pb`

Then copy the filelist into the site directory

`cp /mnt/condor/Data/OperantEphys/RedXXX19XXM/filelists/RedXXX19XXM__241122_135651.txt sites/RedXXX19XXM_241122_135651_site1_op_pb/filelist.txt`

To create a site config run this command

`song create-site sites/RedXXX19XXM_241122_135651_site1_op_pb --auto --depth 2.00`

At this point, you can add `bad_channels` to the site config

`bad_channels:
- 8
- 10
- 14
- 16
- 20
- 22
- 25
- 63`

Then generate binaries for the whole site using this command:

`song gen-singlesite-files sites/RedXXX19XXM_241122_135651_site1_op_pb`

## Helpful song functions

`song list-sites`

If run from the project directory, will list the sites in the project (even if you are remote and have not copied the sites

## Starting a remote processing directory

On the machine you want to do remote processing (e.g. spike sorting on a local machine)

make a project dir (should be the same as the project dir on condor or wherever your data is)

for me, this is `/aquilla_ssd/lthomas/songephys_data/OperantEphys/`

`mkdir RedYel9608M`

from the project dir (should be empty) run 

`song create-remote-config <path/to/condor/project>`

the path to remote project should be a path to the project hosted ona  different machine

e.g. `/nfs/condor/lthomas/songephys_data/OperantEpyhs/RedYel9608M` 

Confirm that `remote_config.yaml` now exists

You can confirm that this setup worked by running

`song list-sites`

### Spike sorting

from the project directory (remote or local) run

`song sort-singlesite <site> -d ks4_<intials>_<date>`

This will copy the binary if you are remote, and run spike sorting. Once this finishes, you can then make a local nwb file that has the sorting info as well