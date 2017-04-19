For both methods the XCode command line tools package from Apple Computer is needed.  This package provides the C++ compilers and git source code control tools needed to obtain and build RAVEN. It is freely available from the
Apple developer site (download and install the appropriate link for your version of OSX): 
 * For El Capitan download and install: 

     https://developer.apple.com/downloads/index.action?name=for%20Xcode

 * For Yosemite download and install: 

     https://developer.apple.com/downloads/index.action?name=for%20Xcode%20-

# Installation through GitLab
<a name="GitLab"></a>
### Setup SSH keys

### Installation of RAVEN libraries
For macOS systems perform the following:
* obtain the Xcode Command Line Tools by running 
```
xcode-select --install
```
* get XQuartz 2.7.9 https://dl.bintray.com/xquartz/downloads/XQuartz-2.7.9.dmg
* install Miniconda (you can install Miniconda from https://conda.io/miniconda.html)
* install raven libraries
```
conda create --name raven_libraries -y numpy=1.11.0
h5py=2.6.0 scipy=0.17.1 scikit-learn=0.17.1
matplotlib=1.5.1 python=2.7 hdf5 swig pylint lxml
```

### Clone RAVEN
Open a terminal window and cd into the folder where you want to install RAVEN (e.g., projects)
```
[~]>mkdir projects
[~]>cd projects
[~/projects]>git clone https://github.com/idaholab/raven.git
[~/projects]>cd raven
[~/projects/raven]>git submodule update --init crow moose
```
### Compiling RAVEN
```
[~/projects/raven]>make -j2 
```
### Test RAVEN installation
```
[~/projects/raven]>./run_tests -j2
```
A large number of tests are run in order to check that the installation step has been successful.
At the end, a screen output is generated similar to the one below:
```
383 passed, 19 skipped, 0 pending, 0 failed
```
### Update RAVEN 
```
[~/projects]>cd raven
[~/projects/raven]>git pull
[~/projects/raven]>./run_tests -j2
```

