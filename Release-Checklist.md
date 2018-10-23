To make a release, a subset zip file of the software is created:
1. Make sure the branch _master_ is up to date with what is intended to be released - make sure it's up to date on the remote system.
1. Edit `SignalIntegrity.__about__` and bump the version to the next intended number - check it in and push to remote.
1. Make a copy of the `PySI` directory
1. Rename it to `PySI-X.Y.Z`
1. Delete `*.pyc`
1. Delete `*cached*.p`
1. Delete `.*` (all hidden files) - especially .git
1. Delete the `PySI.egg-info` directory
1. Delete everything in `Doc` except for the `README.md` file
1. Delete the `Test` directory
1. Delete the `PySIApp/PowerIntegrity` directory
1. Delete the `PySIApp/Help` directory
1. Compress the `PySI-X.Y.Z` directory to a zip file - the zip should be named `PySI-X.Y.Z` and if opened, the first directory in the tree should be `PySI-X.Y.Z`.
1. On GitHub, start a new release
    1. tag it with the new version number.
    1. enter the release notes.
    1. drag the zip file in.
    1. at the end, add the line `See [Installation](https://github.com/TeledyneLeCroy/PySI/wiki/Installation) for installation instructions.`


