# Installing RAVEN on Windows

Installing RAVEN on Windows is a simple process:
* Install prerequisites, such as `git`, `conda`, and `c` compilers
* Clone RAVEN from `GitHub`
* Compile and build RAVEN
* Run tests

## Installing Prerequisites
For Windows systems perform the following:
* obtain the latest Git SCM for Windows installer from [https://gitforwindows.org/](https://gitforwindows.org/) and install it. Install Git Bash and have the installer add Git Bash to your Windows PATH environment variables. The PATH can be updated in two different ways:
    * Automatic: Allow the Git SCM installer to update it for you:
      ![Image: Git SCM Path](images/GitForWinAddPath.png)
    * Manually: Add the Git Bash in your PATH manually:
      ![Image: Add Git SCM Path](images/AddPathManually.png)
* obtain the Microsoft's Visual Studio Community Edition from [here](https://www.visualstudio.com/downloads/). After downloading and running the Visual Studio installer, it will ask what features to install.  For building RAVEN, "Desktop development with C++" is needed at a minimum.  Installation of other Visual Studio features should be fine.
* install Miniconda (you can install Miniconda from https://conda.io/miniconda.html). CONDA must be added
in the Windows PATH. The PATH can be updated in two different ways:
    * Automatic: Allow the Conda installer to update it for you:
      ![Image: Conda Path](images/CondaAddPATHWin.png)
    * Manually: Add the Git Bash in your PATH manually:
      ![Image: Add Conda Path](images/AddPathManually.png)

## Clone RAVEN
Open the Windows Command Line (cmd.exe) and cd into the folder where you want to install RAVEN (e.g., projects)
```posh
C:\projects> cd projects
C:\projects]> git clone https://github.com/idaholab/raven.git
C:\projects]> cd raven
```
### Clone RAVEN Plugins (optional)
In case you have access to any RAVEN plugins' repository (e.g. CashFlow), you can clone that repository to
be functional with RAVEN (as submodule).
```posh
C:\> cd projects\raven
C:\projects\raven> git submodule update --init **pluginName**
```
The result of the command is as follows:
```posh
Submodule 'pluginName' (https://github.com/idaholab/pluginName.git) registered for path 'pluginName'
Cloning into '/home/USER/projects/test/raven/plugins/pluginName'...
Submodule path 'pluginName': checked out '786576deef33a317e654558f39f5f45617c7442b'
```

## Compile and Build RAVEN
### Installing Python libraries
* First, find where your `conda` was installed. Open a Windows command line terminal and get the following result:
```posh
C:\> which conda
/c/Users/TALBPW/AppData/Local/Continuum/miniconda3/Scripts/conda
```
**Your exact path will be slightly different** depending on how `conda` was installed, and possibly using your user name. The result above is simply **an example**.

Whatever your result is, copy it and modify it as follows:
* Remove the last two entries (the part after `miniconda`)
* * Example: `/c/Users/TALBPW/AppData/Local/Continuum/miniconda3/`
* Add `/etc/profile.d/conda.sh`
* * Example: `/c/Users/TALBPW/AppData/Local/Continuum/miniconda3/etc/profile.d/conda.sh`
This is **the location of your `conda` definitions**, used during the next step.

* Then, open Windows Command Line (cmd.exe) and install raven libraries ([release branch](https://github.com/idaholab/raven/releases/tag/RAVENv1.0))
```posh
C:\> cd projects\raven
C:\projects\raven> bash.exe scripts\establish_conda_env.sh --install --conda-defs <yourCondaDefsLocation>
```
Make sure to **replace `<yourCondaDefsLocation>` with your conda defs location** found during the last step above.

The `establish_conda_env.sh` process is maintained to provide the best libraries for each commit of RAVEN.  In the event libraries cannot be installed through conda, see [Installing RAVEN Libraries](https://github.com/idaholab/raven/wiki/Installing_RAVEN_Libraries).

### Compiling RAVEN
```posh
C:\projects\raven> bash.exe build_raven 
```
In case the RAVEN libraries have been installed without the ```conda``` installation package, 
In the event libraries have not been installed through conda (see [Installing RAVEN Libraries](https://github.com/idaholab/raven/wiki/Installing_RAVEN_Libraries) ), RAVEN needs to be built with the following option:
```posh
# USE ONLY if not using conda (non-standard install)
C:\projects\raven> bash.exe build_raven --skip-conda
```
## Test RAVEN installation
```posh
C:\projects\raven> bash.exe run_tests -j2
```
A large number of tests are run in order to check that the installation step has been successful.
At the end, a screen output is generated similar to the one below (though the number of tests will not be the same):
```posh
383 passed, 19 skipped, 0 pending, 0 failed
```

# Other Activities
Once RAVEN has been installed, there are several activities that can be done with it:
* Running RAVEN
* Receiving new updates
* Accessing documentation

## Running RAVEN
To run in Windows see the running instructions [here](https://github.com/idaholab/raven/wiki/runningRAVEN)

## Updating RAVEN 
```posh
# navigate to the RAVEN repository
C:\projects> cd raven
# pull down any new changes
C:\projects\raven> git pull
# update libraries
C:\projects\raven> bash.exe scripts\establish_conda_env.sh --install
# compile and build
C:\projects\raven> bash.exe build_raven
# run tests
C:\projects\raven> bash.exe run_tests -j2
```

## Accessing RAVEN Documentation
The RAVEN distribution includes several documents including user and theory manuals.  These have been created using the [LaTeX document preparation system](https://latex-project.org/intro.html) and therefore need to be built using LaTeX typesetting software.  There are several implementations of such software for all platforms, on Windows we have successfully used [MiKTeX](http://miktex.org/).  To successfully build the documentation, the LaTeX distribution must provide the _pdflatex_ and _biblatex_ commands, and these commands must be in current system PATH.

### Checking to See if Needed LaTeX Commands are in Your PATH
The _which_ command can be used in CMD shells to see if a command is in the current system PATH.  If a command can be found in the system PATH, the output looks like this:
<pre>
C:\projects\raven\doc> <b>which pdflatex</b>
/c/Users/_you_user_name_/AppData/Local/Programs/MiKTeX 2.9/miktex/bin/x64/pdflatex
</pre>
If a command is not found, the output instead looks like this:
<pre>
C:\projects\raven\doc> <b>which pdflateks</b>
which: no pdflateks in (<i>Listing of directories in PATH</i>)
</pre>
### Additional LaTeX packages needed to build RAVEN Documentation
There are several freely available add-on packages for the LaTeX typesetting system that are needed to build the RAVEN documentation:

* appendix, mathtools, bigints, soul, placeins, xcolor, preprint, titlesec, mptopdf, cite, url, stmaryrd, booktabs, txfonts, listings, symbol, subfigure, fancyhdr

These may be installed using the package manager of the installed LaTeX distribution or allowing MiKTeX to automatically download them in case of need (automatic download on the-fly)

### How to Build the RAVEN Manual
A script _make_docs.sh_ is provided in the _doc_ directory of the RAVEN distribution that will build all available documentation in one step.  The script is needed to properly mark the version of the code in the documents:
```posh
C:\projects> cd raven\doc
C:\projects\raven\doc> bash.exe make_docs.sh
```
If only a specific document needs to be built, navigate to the containing folder and type:
```posh
  bash.exe make_win.sh
```
For example:
```posh
C:\projects> cd raven\doc\user_manual
C:\projects\raven\user_manual> bash.exe make_win.sh
```

