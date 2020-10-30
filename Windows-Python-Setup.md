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