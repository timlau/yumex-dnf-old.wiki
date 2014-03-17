[RHBZ DNF Tracker bug](https://bugzilla.redhat.com/showdependencytree.cgi?id=1066869&hide_resolved=1)

## Missing functionality
* Package info
 * Updateinfo support ([missing dnf support](https://bugzilla.redhat.com/show_bug.cgi?id=850912))
 * Changelog support ([missing dnf support](https://bugzilla.redhat.com/show_bug.cgi?id=1066867))
 * Package requirement support
 * Package tag support.
* History
 * Search
 * Undo and redo
* GPG Key import handling

## Improvenments
* Better cleanup when something breaks, make sure all background services is closed. 
* Tooltip on package info buttons.
* Option for metadata refresh on launch (maybe minimum time between refresh)
* Option for auto search (on/off, periode of time before auto search is performed)
* Better Progress.
 * Download progress should show how many files downloaded **(DONE)**
 * Download progress should show KB/MB not bytes **(DONE)**
 * Applying transaction should show what is going on (install, cleanup etc) **(DONE)**


## Known bugs

## Ideas