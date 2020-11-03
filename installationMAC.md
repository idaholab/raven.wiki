### Installation of RAVEN libraries
For macOS systems perform the following:
* obtain the Xcode Command Line Tools by launching the Terminal and type:
```
xcode-select --install
```
* install XQuartz 2.7.9 https://dl.bintray.com/xquartz/downloads/XQuartz-2.7.9.dmg
* install Miniconda (you can install Miniconda from https://conda.io/miniconda.html)
* install raven libraries ([release branch](https://github.com/idaholab/raven/releases/tag/RAVENv1.1)). See 
Note that to install libraries, you need to clone the RAVEN repository (see below).

### Clone RAVEN
Open a terminal window and cd into the folder where you want to install RAVEN (e.g., projects)
```
[~]> mkdir projects
[~]> cd projects
[~/projects]> git clone https://github.com/idaholab/raven.git
[~/projects]> cd raven


```
### Install RAVEN Plugins (**ONLY IF YOU HAVE ACCESS TO PLUGINS**)
This step is optional, and you need to contact the raven developers to obtain the access first. [Contact us](contributing)
The installation instruction can be found: [RAVEN Plugins](Plugins)

### Install RAVEN libraries
```
cd raven/scripts
./establish_conda_env.sh --install
```
The `establish_conda_env.sh` process is maintained to provide the best libraries for each commit of RAVEN.  In the event libraries cannot be installed through conda, see [Installing RAVEN Libraries](https://github.com/idaholab/raven/wiki/Installing_RAVEN_Libraries).


### Compiling RAVEN
```
[~/projects/raven]> ./build_raven 
```
In case the RAVEN libraries have been installed without the ```conda``` installation package, 
In the event libraries have not been installed through conda (see [Installing RAVEN Libraries](https://github.com/idaholab/raven/wiki/Installing_RAVEN_Libraries) ), RAVEN needs to be built with the following option:
```
[~/projects/raven]> ./build_raven --skip-conda
```
### Test RAVEN installation
```
[~/projects/raven]> ./run_tests -j2
```
A large number of tests are run in order to check that the installation step has been successful.
At the end, a screen output is generated similar to the one below (though the number of tests will not be the same):
```
383 passed, 19 skipped, 0 pending, 0 failed
```
### Update RAVEN 
```
[~/projects]> cd raven
[~/projects/raven]> git pull
[~/projects/raven]> ./scripts/establish_conda_env.sh --install
[~/projects/raven]> ./build_raven
[~/projects/raven]> ./run_tests -j2
```

See also the [[Troubleshooting]] page if you have problems.
