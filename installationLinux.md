## Installation of RAVEN libraries
RAVEN libraries can be installed using two alternative methods:
* apt-get
```
sudo apt-get install libtool git python-dev swig g++ python3-dev python-numpy python-sklearn python-h5py
```
* Miniconda (you can install Miniconda from https://conda.io/miniconda.html)
```
conda create --name raven_libraries -y numpy=1.11.0 \
h5py=2.6.0 scipy=0.17.1 scikit-learn=0.17.1 \
matplotlib=1.5.1 python=2.7 hdf5 swig pylint lxml
```

Optionally, if you want to be able to edit and rebuild the manual, you can install TEX Live and its related packages:
```
[~/projects]>sudo apt-get install texlive-latex-base texlive-extra-utils texlive-latex-extra texlive-math-extra
```

### Clone RAVEN
Open a terminal window and cd into the folder where you want to install RAVEN (e.g., projects)
```
[~]>mkdir projects
[~]>cd projects
[~/projects]>
[~/projects]>git clone https://github.com/idaholab/raven.git
```
### Clone Crow and MOOSE
```
[~/projects]>cd raven
[~/projects]>git checkout devel
[~/projects/raven]>git submodule update --init crow moose
```
### Compiling RAVEN
```
[~/projects]>cd raven
[~/projects/raven]>make -j2 
```
### Test RAVEN installation
```
[~/projects/raven]>./run_tests -j2
```
### Update RAVEN 
```
[~/projects]>cd raven
[~/projects/raven]>git pull
[~/projects/raven]>./run_tests -j2
```
