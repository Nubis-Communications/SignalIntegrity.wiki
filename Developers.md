This page contains the instructions for developers that want to modify and contribute to the PySI project.
***
The topics covered here are:
* [Code develpment and releases](https://github.com/TeledyneLeCroy/PySI/wiki/Developers#code-development-and-releases)
* [Coding Standards](https://github.com/TeledyneLeCroy/PySI/wiki/Developers#coding-standards)
* [PySIApp help system development](https://github.com/TeledyneLeCroy/PySI/wiki/Developers/#pysiapp-help-system-development)
* [Package documentation](https://github.com/TeledyneLeCroy/PySI/wiki/Developers/#package-documentation)
* [Testing](https://github.com/TeledyneLeCroy/PySI/tree/master/Test#pysi-tests)

***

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
## Package Documentation
The SignalIntegrity library is organized in packages starting at a level just under PySI called [SignalIntegrity](https://github.com/TeledyneLeCroy/PySI/tree/master/SignalIntegrity).  In the [SignalIntegrity](https://github.com/TeledyneLeCroy/PySI/tree/master/SignalIntegrity) directory is an [__init__](https://github.com/TeledyneLeCroy/PySI/blob/master/SignalIntegrity/__init__.py) file that works its way through all of the other package directories importing them from the SignalIntegrity base.
Usually a script begins with the line:

     import SignalIntegrity as si

then all of the objects are listed as si.xxx where xxx are the initials in [__init__](https://github.com/TeledyneLeCroy/PySI/blob/master/SignalIntegrity/__init__.py) (using the initials added by other, deeper __init__ calls.

A software developer using scripts based on the SignalIntegrity package uses the [package documentation](http://teledynelecroy.github.io/PySI/Doc/xhtml/index.xhtml).  This documentation was generated using a tool called [Doxygen](http://www.doxygen.nl/).
Unfortunately, Doxygen is a tool made for C++ and Java and is not perfect for Python.  I chose it originally because it is capable of creating [LaTeX](https://www.latex-project.org/) documentation that was originally intended with my book - that idea was abandoned.  But still, it produces a very good documentation system.  Again, I've only been successful setting this up on a Linux machine.  When properly set up, it is invoked from the [Doc](https://github.com/TeledyneLeCroy/PySI/tree/master/Doc) directory using:

    doxygen SignalIntegrityWindows


or:


    doxygen SignalIntegrityLinux


depending on which platform you're on.

This uses the configuration provided in the [SignalIntegrityWindows](https://github.com/TeledyneLeCroy/PySI/tree/master/Doc/SignalIntegrityWindows) or [SignalIntegrityLinux](https://github.com/TeledyneLeCroy/PySI/tree/master/Doc/SignalIntegrityLinux) configuration file and creates a directory called xhtml with the web documentation.  Both need to use a hack of [doxypy.py](https://github.com/TeledyneLeCroy/PySI/tree/master/Doc/doxypy.py) that strips the triple quoted header required at the top of each Python file prior to processing.  This filter is specified in the [SignalIntegrityLinux](https://github.com/TeledyneLeCroy/PySI/tree/master/Doc/SignalIntegrityLinux) as:

    # The INPUT_FILTER tag can be used to specify a program that doxygen should
    # invoke to filter for each input file. Doxygen will invoke the filter program
    # by executing (via popen()) the command:
    #
    # <filter> <input-file>
    #
    # where <filter> is the value of the INPUT_FILTER tag, and <input-file> is the
    # name of an input file. Doxygen will then use the output that the filter
    # program writes to standard output. If FILTER_PATTERNS is specified, this tag
    # will be ignored.
    #
    # Note that the filter must not add or remove lines; it is applied before the
    # code is scanned, but not when the output code is generated. If lines are added
    # or removed, the anchors will not be placed correctly.
    #
    # Note that for custom extensions or not directly supported extensions you also
    # need to set EXTENSION_MAPPING for the extension otherwise the files are not
    # properly processed by doxygen.
    
    INPUT_FILTER           = doxypy.py

Usually, Doxygen can find the hacked doxypy.py in the /PySI/Doc/ directory - if it can't you might need to specify the path to this file directly.

In [SignalIntegrityWindows](https://github.com/TeledyneLeCroy/PySI/tree/master/Doc/SignalIntegrityWindows) this needs to be specified as:

    INPUT_FILTER           = doxypy.bat

Which uses the local [doxypy.bat](https://github.com/TeledyneLeCroy/PySI/tree/master/Doc/doxypy.bat), which simply calls the input filter file.

In order to render any equations in the documentation, you must have [GhostScript](https://www.ghostscript.com/download/gsdnld.html) installed.

***
## Testing

Testing of PySI is accomplished through the use of the unittest framework.  There are a variety of unit tests along with regression results in [Test](https://github.com/TeledyneLeCroy/PySI/tree/master/Test).

There are two directories containing tests for testing of different things:
* [Testing of the SignalIntegrity Library](https://github.com/TeledyneLeCroy/PySI/tree/master/Test/TestSignalIntegrity)
* [Testing of PySIApp](https://github.com/TeledyneLeCroy/PySI/tree/master/Test/TestPySIApp)

The main test that includes all of the others is located at [TestAll.py](https://github.com/TeledyneLeCroy/PySI/blob/master/TestSignalIntegrity/TestAll.py).  I usually run this from within the [Eclipse IDE](https://www.eclipse.org/).

The simplest way to test the software, however, along with running a coverage test, is to run either:

    bash CoverageTest.sh

or:

    CoverageTest.bat

depending on your platform.  I've noticed that [CoverageTest.sh](https://github.com/TeledyneLeCroy/PySI/blob/master/CoverageTest.sh) has all kinds of machine dependencies which should be fixed.  For now, you will need to make local modifications to run this.  The windows version [CoverageTest.bat](https://github.com/TeledyneLeCroy/PySI/blob/master/CoverageTest.bat) does not seem to have these issues.

When the coverage test runs, 

`C:\Work\PySI>CoverageTest`
`F...................................................................................................x........x...........................................................................................................................................................................................................................................................................................................E.....................................................................x....................................................................................................................................................................................................................................................................................................................................................................................................`
`======================================================================`
`ERROR: testRLGCFit2 (TestRLGCLevMar.TestRLGCLevMar)`
`----------------------------------------------------------------------`
`Traceback (most recent call last):`
  `File "C:\Work\PySI\TestSignalIntegrity\TestRLGCLevMar.py", line 448, in testRLGCFit2`
    `raise`
`TypeError: exceptions must be old-style classes or derived from BaseException, not NoneType`

`======================================================================`
`FAIL: testFiles (TestHeaders.Test)`
`----------------------------------------------------------------------`
`Traceback (most recent call last):`
  `File "C:\Work\PySI\TestSignalIntegrity\TestHeaders.py", line 198, in testFiles`
    `self.assertFalse(errors,'there were license errors')`
`AssertionError: there were license errors`

`----------------------------------------------------------------------`
`Ran 868 tests in 356.698s`

`FAILED (failures=1, errors=1, expected failures=3)`
`Press any key to continue . . .`

The batch or bash file that does this waits at this point and allows the user to examine the failures.  Here, the test ran 868 tests in 356 seconds, had one failure and one error.  You could then run those unit tests independently to debug things.

Pressing the enter key then causes the html coverage report to open - this will open in your browser.

You will find three major directories in the coverage report.  The testing should test these directories with various amounts of coverage:
* /PySIApp - this is the python based GUI application.  Being a GUI, this is usually tested by a human.  Because a headless version of this application is utilized within some tests, some portion of PySIApp gets covered.  Coverage here is considered a bonus and not required.
* /SignalIntegrity - this is the library used for scripted applications, and underneath by PySIApp.  This should be tested at 100 percent coverage.
* /TestSignalIntegrity - These are the tests.  We also don't really care about the coverage here.

Once the coverage report has been analyzed and closed, closing the command window where the script was executed deletes the html coverage report.  These reports should not be checked into the system.

***




