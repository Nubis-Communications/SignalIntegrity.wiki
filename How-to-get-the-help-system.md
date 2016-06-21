If you download the prepackaged released software, the help system should work fine.  If not, please open an issue.

If you just download the source code and run PySIApp.py, the help system will not be there.  This is because the output of the help system is not under version control - only the source for it is.  The reason for this is that the help system consists of a multitude of .html files whose naming and numbering depend on the location in the original LyX document used to create it.  This means that potentially hundreds of files would change just from any simple edit.

If you want to run with a help system after downloading the source code, just get the release PySIApp.zip and copy the folder /Help/PySIHelp.html.Lyxconv over to your /Help directory.  When you restart PySIApp, it should operate with this help system.

If you want to compile the version of the help system that you downloaded with the source code, you will need a program called Elyxer.

If you want to edit the help system, you will need a program called LyX.

I'll fill in more details about Elyxer and Lyx Later