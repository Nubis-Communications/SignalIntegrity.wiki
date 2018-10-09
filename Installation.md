# Installation
Before installing, you might want to check the [Software Requirements](https://github.com/TeledyneLeCroy/PySI/wiki/Installation/software-requirements).

There are four categories for installing the software:
* [You just want to use the PySIApp GUI based solution](https://github.com/TeledyneLeCroy/PySI/wiki/Installation/simplest-installation-for-pysiapp-gui-based-solution-users) - this is the simplest.
* You also want to use the SignalIntegrity library for Python scripted solutions - this assumes that you will be programming in Python.  It assumes that you are not a PySI developer.
* You want to contribute to the development of PySI.
## Simplest Installation for PySIApp GUI based solution users
In this installation method, you will:
* [Download the small released zip file](https://github.com/TeledyneLeCroy/PySI/wiki/Installation/downloading-releases)Download the small released zip file.
* Install the software.
* Run the PYSIApp GUI based software.
### Downloading Releases
Releases are found on the [releases page](https://github.com/TeledyneLeCroy/PySI/releases).  Click on the link named PySI-A.B.C.  This will open a download link.  Download and extract this software to a project or work directory.  The top directory of the extracted software will be PySI, so you don't need to create this directory.
You can then install and run the software.
***
### Installing the Software
Before installing, you might want to check the [Software Requirements](https://github.com/TeledyneLeCroy/PySI/wiki/Installation/software-requirements).

If you use pip for installing your Python packages (recommended), then, from within your PySI directory (where the setup.py file is located) type:

    pip install -e .

You probably need administrator privileges, so on Linux, type:

    sudo -H pip install -e .

If you don't have pip installed, or don't want to use it, type:

    python setup.py develop

or in Linux, you should type:

   sudo -H python setup.py develop

Then you can run the software.

### Running the Software
To run the PySI GUI application.
### Software Requirements
The PySI software runs under Python.  You must have some sort of Python 2.7 installation on your machine.  PySI will run under that installation. There are no binaries for PySI and no matter which platform you are on, Linux or Windows, it will run under that Python installation, OS independent.  The PySIApp GUI based application uses the native Tkinter for it's GUI operation.  Tkinter is part of any Python 2.7 installation by default, so there are no extra libraries to install.
