### Installation of RAVEN libraries
For macOS systems perform the following:
* obtain the Xcode Command Line Tools by launching the Terminal and type:
```
xcode-select --install
```
* install XQuartz 2.7.9 https://dl.bintray.com/xquartz/downloads/XQuartz-2.7.9.dmg
* install Miniconda (you can install Miniconda from https://conda.io/miniconda.html)
* install raven libraries ([release branch](https://github.com/idaholab/raven/releases/tag/RAVENv1.0))
```
conda create --name raven_libraries -y numpy=1.11.0 \
h5py=2.6.0 scipy=0.17.1 scikit-learn=0.17.1 \
matplotlib=1.5.1 python=2.7 hdf5 swig pylint lxml
```
or
* install raven libraries ([devel branch](https://github.com/idaholab/raven))
```
create --name raven_libraries -y h5py=2.6.0 scipy=0.17.1 \
scikit-learn=0.18.0 pandas=0.20.3 xarray=0.9.5 netcdf4=1.2.4 \
statsmodels=0.8.0 matplotlib=1.5.3 python=2.7 pyside swig pylint \
coverage lxml nomkl numexpr
```

### Clone RAVEN
Open a terminal window and cd into the folder where you want to install RAVEN (e.g., projects)
```
[~]> mkdir projects
[~]> cd projects
[~/projects]> git clone https://github.com/idaholab/raven.git
[~/projects]> cd raven
[~/projects/raven]> git submodule init moose
[~/projects/raven]> git submodule update moose
```
### Clone RAVEN Plugins
In case you have access to any RAVEN plugins' repository (e.g. CashFlow), you can clone that repository to
be functional with RAVEN (as submodule).
```
[~]> cd projects/raven
[~/projects/raven]> git submodule update --init **pluginName**
```
The result of the command is as follows:
```
Submodule 'pluginName' (https://github.com/idaholab/pluginName.git) registered for path 'pluginName'
Cloning into '/home/USER/projects/test/raven/plugins/pluginName'...
Submodule path 'pluginName': checked out '786576deef33a317e654558f39f5f45617c7442b'
```
### Compiling RAVEN
```
[~/projects/raven]> make -j2 
```
### Test RAVEN installation
```
[~/projects/raven]> ./run_tests -j2
```
A large number of tests are run in order to check that the installation step has been successful.
At the end, a screen output is generated similar to the one below:
```
383 passed, 19 skipped, 0 pending, 0 failed
```
### Update RAVEN 
```
[~/projects]> cd raven
[~/projects/raven]> git pull
[~/projects/raven]> make -j2
[~/projects/raven]> ./run_tests -j2
```

