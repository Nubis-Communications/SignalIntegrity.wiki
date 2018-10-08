This page contains the instructions for developers that want to modify and contribute to the PySI project.
***
The topics covered here are:
* [Developer Installation](https://github.com/TeledyneLeCroy/PySI/wiki/Developers/#developer-installation)
* [Code develpment and releases](https://github.com/TeledyneLeCroy/PySI/wiki/Developers#code-development-and-releases)
* [Coding Standards](https://github.com/TeledyneLeCroy/PySI/wiki/Developers#coding-standards)
* [PySIApp help system development](https://github.com/TeledyneLeCroy/PySI/wiki/Developers/#pysiapp-help-system-development)
* [Building SignalIntegrity package documentation](https://github.com/TeledyneLeCroy/PySI/tree/master/Doc#building-the-package-documentation)
* [Testing](https://github.com/TeledyneLeCroy/PySI/tree/master/Test#pysi-tests)

***
## Developer Installation
In order to develop PySI, you will need to use [git](https://git-scm.com/).
Once you have git installed, create a directory somewhere on your machine, like PySI.  Then, from within that directory, type the following:

    git init
    git remote add origin https://github.com/TeledyneLeCroy/PySI.git
    git pull origin changes
    pip install -e .

This initializes an empty git repository, defines the remote location as the GitHub website, pulls the current state of the branch changes to your repository and installs PySI in a development mode with the source for the installation pointing to your current directory.  See [getting pip](https://stackoverflow.com/questions/35700063/pip-install-python-2-7-windows-7) if you don't already have it installed.

## Code Development and Releases
Currently there are two main branches of the git repository used.
* changes - where all derived branches for code development should be made from.
* master - where the _released_ code is.

For the time being, only the originator of PySI retains the ability to check in on the master branch.  Anyone can check in on any other branches.  Periodically, during development, developers should merge the branch changes onto their branch to keep up to date with any currently approved changes - meaning they are not released, but they are intended to be released at some point in time.  When any development branches are complete enough, the changes branch should be merged onto the development branch, any problems resolved, and then the development branch should be merged onto changes.  A release occurs by merging the changes branch onto the master branch.
***
## Coding Standards
PySI doesn't really adhere strictly to any particular coding standards.  There are, however, a few things to make sure of.  One is that unit tests are generated for any new code and that code coverage is checked.  Because this code is developed in conjunction with a text book, there are listings that appear in the book and this causes the need for certain special things done during the existing unit tests.  You will find that some tests write listings that are included in the book.  The code that writes these listings strip off the comments (as these can be read in the accompanying code documentation), and removes certain esoteric code that is deemed to not be of interest in the textbook.  In other words, the textbook is concentrating on the algorithms themselves and as such don't need to list certain exception checking and handling, results caching and other things that would detract from the understanding of the algorithm.
The control over the listings is performed through the use of comment lines containing the word _pragma_ .  Comment lines containing this will look for other tokens that control how the pragma is executed during code listing generation:
* exclude - tells the generator to begin excluding lines.
* include - tells the generator to begin including lines again.
* silent - tells the generator to be silent when excluding lines.  Silent exclusion means the lines simply disappear from the listing.  Otherwise, excluded lines are replaced with an ellipses (...) to indicate that something is not being shown.
* outdent - sometimes code is excluded that would normally cause the subsequent code to be indented, and removing the code would cause the indentation to be incorrect.  For example, the removal of an if statement.  outdent tells the generator to outdent the subsequent code.
* indent - after a section that is usually indented, but has been outdented in the listing, indent tells the generator to begin indenting again.
All of this detail really only pertains to the accompanying book, but while code is being modified, it is good to keep these areas properly up to date.  Since the code listings are written in unit tests, the regression tests will fail whenever code that generates a listing is modified, but prior to relearning the test, the proper listing format should be checked.  Also, code listings that appear in the book must meet certain criteria that is also tested by the unit tests, these are:
* number of lines (cannot exceed a hard-coded constant number currently set to 67)
* line length (cannot exceed a hard-coded constant number currently set to 88 characters)
Any listing generated that exceeds these numbers and fails the test simply cannot be included in the book until fixed.  Fixing can be made by reduction of line lengths, usually by breaking lines, and reduction of code length either through the use of pragmas, or by breaking up the method.  Class listings are made often with multiple methods listed, and sometimes these class listings can be broken into multiple listings showing the multiple methods.
***
## PySIApp Help System Development
The help system for PySIApp is written in LyX in the file [PySIHelp.lyx](https://github.com/TeledyneLeCroy/PySI/tree/master/PySIApp/Help/PySIHelp.lyx).  The file is converted into a sort of website under the directory [PySIHelp.html.LyXconv](https://github.com/TeledyneLeCroy/PySI/tree/master/PySIApp/Help/PySIHelp.html.LyXconv) using a program called [elyxer project](http://pinchito.es/elyxer/).  I have only ever been successful in setting this up on a linux machine, and when set up properly, the help system is built using the file [convert.sh](https://github.com/TeledyneLeCroy/PySI/tree/master/PySIApp/Help/convert.sh).
Linkage between the help system and PySIApp is very important, especially in the area of control help.  If you examine PySIApp, you will find that the UI is put together using a class called _Doers_.  Doers do something when executed and maintain the help system linkage (through labels placed throughout the help system) and the code that the doer executes, the pull-down menu system and ribbon bar icons.  This was mostly done to avoid all of the coordination required with activating and deactivating things (a doer can be deactivated and it's ribbon bar icon goes gray along with the pull-down menu item.  But the important thing here is to maintain the connection between the help system links in each doer and the labels in the help system.  Someday a test should be made for this, but for now, one simply needs to be careful.
***

