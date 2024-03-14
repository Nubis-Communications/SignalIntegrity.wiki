# How to get a clean installation for PySIApp

This was supplied by Jeremy Graef:

My steps for a fresh installation on Win 8.1

Install Python 2.7 from: https://www.python.org/download/releases/2.7/  
Install Get Pip: https://pip.pypa.io/en/latest/installing/  
Install Numpy from http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy  
PIP install matplotlib  

# How to set up the project with git
These instructions assume you've installed [Git](https://git-scm.com/) on you machine and have installed  [pip](https://packaging.python.org/tutorials/installing-packages/).

create a directory somewhere on your machine called SignalIntegrity  
from within that directory type:  
    git init  
This adds an empty repository.  Then type:   
    git remote add origin https://github.com/Nubis-Communications/SignalIntegrity.git   
This identifies where the git remote repository is on the internet.  Then type:   
    git pull origin InNextRelease   
this gets all of the files on the branch InNextRelease - this is where most of the work is done.  You could pull master if you wanted the latest sanctioned changes.  Then type:   
    pip install -e .   
This will install PySI on your machine, but the code executed will always be the code in your SignalIntegrity directory.  This way, you can keep pulling changes from origin and it will affect your SignalIntegrity installation.   

if you look in the SignalIntegrity directory, you will find the directory .git (hidden on linux machines).  You will want to edit the file under .git\info\exclude with a text editor and add the following lines to the end:

*.pyc  
*.aux  
*.log  
*.project  
*.pydevproject  

This will make sure that certain files are excluded from being checked in to git
# How to add the application on Ubuntu
First create a desktop launcher using:
    gnome-desktop-item-edit --create-new ~/Desktop

Fill in the information for the application as (using your appropriate paths based on your computer):

    #!/usr/bin/env xdg-open
    [Desktop Entry]
    Version=1.0
    Type=Application
    Terminal=false
    Icon[en_US]=/home/peterp/Work/SignalIntegrity/SignalIntegrity/App/icons/png/AppIcon2.ico
    Name[en_US]=SignalIntegrity
    Exec=SignalIntegrity
    Comment[en_US]=Signal Integrity Tools in Python
    Name=SignalIntegrity
    Comment=Signal Integrity Tools in Python
    Icon=/home/peterp/Work/SignalIntegrity/SignalIntegrity/App/icons/png/AppIcon2.ico

Copy this to `~/.local/share/application` and it will be available as an application that can then be added to the dash menu.

# How To Associate .si extensions with SignalIntegrityApp (on Ubuntu Linux)
from [here](https://askubuntu.com/questions/90214/how-do-i-set-the-default-program):

in the terminal, in the directory where your program is located, type:

    mimeopen -d theFile.si

There is the output:

    Please choose a default application for files of type application/x-ms-dos-executable
    1) vlc
    2) ...
    3) Other...

Use application #3
Use command: SignalIntegrity %f

In other words, type SignalIntegrity followed by %f.

Choice 2: Generic way

    mimeopen .si

And then do the step above.

I found that I still then had to right click on the file in nautilus and force SignalIntegrity to be the default.  Then, you can simply double click on the file!

# How to use SSH key with git and github
follow the directions at: [using ssh with github](https://help.github.com/articles/connecting-to-github-with-ssh/).

but then, at the command line, type:

    git config --global url."git@github.com:".insteadof "https://github.com/"

This will tell git to use SSH instead of the https address usually specified.


