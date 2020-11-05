# On Ubuntu

As of November 2020, our workstations are running Ubuntu 16.04 which has python3.5 installed by default. However, python3.5's end-of-life (EOL) has passed (no more security or bug fixes). Thus, if possible new projects should start with the latest Python (e.g. [python3.9, which should have an EOL date some time in 2025](https://devguide.python.org/#status-of-python-branches)), and existing projects should try to upgrade their python version if possible.

Here is how to install python3.9 if is not already installed on your system. This installs 3.9 but does not replace the existing python installation(s) on your system. This is a good thing as many critical programs may require those older version.

```
sudo add-apt-repository ppa:deadsnakes/ppa
sudo apt update
sudo apt install python3.9 python3.9-dev python3.9-venv
```

When creating a new python virtualenv for a project, use `python3.9 -m venv ENVNAME`.

# On Windows

If you (god forbid) need to set up a Python/development environment on Windows, this is a page for any tips and tricks.

## Install Python 

[Download](https://www.python.org/downloads/windows/) and run the installer for the latest version of Python, or whatever version you want to install.

During installation, make sure you have the system at python to your PATH.

## Set up a virtual environment

Managing Python packages and dependencies is hard enough already, so you really don't want to screw something up on windows and be unable to fix it. Use a virtual environment (with `virtualenv`) so that python packages you install are neatly packaged into an environment stored in one directory.

### Install virtualenv (one time ever)

```
> pip install virtualenv
```

### Create an environment (one time per project)

```
> python -m virtualenv ENV_FOLDER_NAME
```

Replace ENV_FOLDER_NAME with the name of the environment you want to create (usually `env` is a good choice)

### Activate an environment (every time you start a new command line prompt)

Go to the directory your environment is in and run

```
> ENV_FOLDER_NAME\Scripts\activate
```

## Installing dependencies

Many scientific dependencies which are trivial to install on Ubuntu or Mac are challenging to install on Windows. For example, numpy, scipy, scikit-learn, pytables, among others will most likely fail.

To install these, go to [https://www.lfd.uci.edu/~gohlke/pythonlibs/](https://www.lfd.uci.edu/~gohlke/pythonlibs/) (hopefully this site is still active while you're reading this), download the packages for your version of Python. Install the ones you need, **starting with the package numpy+mkl** which all others depend on.

Install them like this:

```
> pip install FULL_PATH_TO_.whl_FILE_YOU_DOWNLOADED
```