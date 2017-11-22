We are currently transitioning from Python 2.7 to Python 3.5. Most lab projects (e.g. soundsig, zeebeez, songephys) are not yet Python 3 compatible, but we are working on it. For now, use Python 2.7 but [try to write Python 3 compatible code](http://python-future.org/compatible_idioms.html).

The two preferred ways to manage Python packages are with [anaconda (miniconda)](https://conda.io/docs/user-guide/install/download.html), or with [virtualenv](https://virtualenv.pypa.io/en/stable/).

## Setup

Python 2 and Python 3 come pre-installed on new versions of Ubuntu and Mac, and should already be on your workstations. If you choose to use anaconda or anaconda3 (Python 3 version), it will modify your bashrc so that you use an installation of Python that comes with anaconda (rather than your default system version).

## Creating an environment

### anaconda

`conda create ENV_NAME`

### virtualenv

* In the root directory of each project you work on, type `virtualenv env --python [python|python3]` to create a new environment in `env/`

* Activate the environment by running `source env/bin/activate`. This modifies your PATH to point to the virtualenv packages. **Do this every time you need to install any packages or run any code, including starting a jupyter notebook**.

## Installing packages

### anaconda

`conda install PKG`

### virtualenv

`pip install PKG`

Packages installed with pip with a virtualenv activated are installed in `env/` and cannot be seen outside the env. Similarly, packages installed with pip outside the virtualenv cannot be seen inside the virtualenv.

To start with a blank slate, just delete the `env/` directory and create a new environment.

## Defining project dependencies in requirements.txt

Dependencies can be defined in a "requirements" file usually called `requirements.txt`. Typically, it lists pypi packages with version numbers in the form `PKG==VERSION`. It can also include references to git repositories and commit hashes to install from a repository.

Install from a requirements file:

`pip install -r requirements.txt`

## Style guide