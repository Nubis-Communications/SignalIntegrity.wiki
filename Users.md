
***
## Requirements
Currently, PySI runs only on Python 2.7.  The installer should install everything needed for the installation, based on the [setup.py installation file](https://github.com/TeledyneLeCroy/PySI/tree/master/setup.py), but it does require the [numpy](http://www.numpy.org/) and [matplotlib](https://matplotlib.org/) packages.  If you want to output plots for use in [LaTeX](https://www.latex-project.org/) documents, you will also need [matplotlib2tikz](https://pypi.org/project/matplotlib2tikz/), but the software will run properly without this.
***
## Installation
To get started using PySI, simply extract the [archive](https://github.com/TeledyneLeCroy/PySI/archive/master.zip) to a directory on your machine (preferably called PySI), open a command window in that directory and type:

    pip install -e .

Of course, this requires that [pip](https://pip.pypa.io/en/stable/#) is installed.  This will install PySI within Python telling Python to use the files located in this directory as the files to run each time - this way, if you ever unzip another master archive on top of this, your installation is updated with these files.



