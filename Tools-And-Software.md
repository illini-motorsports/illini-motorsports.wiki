# Tools and Software

## [MPLAB X](http://www.microchip.com/pagehandler/en-us/family/mplabx/)
This is the software that is used to program the microcontrollers. You can flash the microcontrollers directly and it also has debugging so you can step through the execution of the program. There are Windows, Linux, and Mac versions.

## [C18 Compiler](http://www.microchip.com/Developmenttools/ProductDetails.aspx?PartNO=SW006011)
You will also need the C18 compiler, which is specific to the PIC18 family of microcontrollers that we use. It is very outdated but should still work. I beleive the "LITE" version will be enough for our needs, but if not you'll have to get a licenced copy. You can download the compiler for Windows from the link above. If you are on Linux or Mac, installers for a relatively recent version of the C18 compiler can be found in the Electronics dropbox folder.

## A Git Client

### [Git CLI - Linux](http://git-scm.com/download/linux)
If you're an awesome person and on Linux, you can use the command line interface for git. Because you're awesome, I'm assuming you already know how to install things onto your computer.

### [Git CLI - Windows](http://git-scm.com/download/win)
If you're on Windows and slightly less awesome, but more awesome than average, you can use the Windows command line interface for git.

### [Git GUI - Mac](https://mac.github.com/)
If you are on Mac and not awesome, you can use Github's Mac app. It should be very easy to use, but I've never actually used it.

### [Git Plugin for MPLABX](https://code.google.com/p/nbgit/downloads/list?q=0.4)
This will interface directly with MPLAB X. Should also be very easy to use.

### [Git GUI - Windows](https://windows.github.com/)
If you are on Windows and in the least awesome of all the aforementioned groups, you can use Github's Windows app. Again, it should be easy to use but I've never used it so I can't say one way or the other.

## [Qt Creator](http://qt-project.org/downloads#qt-creator)
Qt Creator can be used to work on development for the `c++` GUI applications we made (currently: can-translator and telemetry-monitor). It can help with debugging but I don't reccomend using its drag-and-drop mess of a feature to build the actual GUIs, this can be acccomplished much cleaner and easier by just coding it directly. Using Qt Creator isn't necessary, you can also just use [your favorite text editor](http://www.vim.org/) as they are relatively small projects.