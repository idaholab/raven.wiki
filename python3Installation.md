Warning, this is still in the progress of being improved.  It should be better soon.  It also assumes you know how a typical python 2 raven install works.

First install python 2 conda.  

Next, directly into the python 2 conda install some dependencies of the testing system:
```
conda install  numpy=1.12.1 scipy=1.1.0 scikit-learn=0.19.1 pandas=0.20.3
```

Next get Raven estabilish conda to get the python 3 dependencies.

```
scripts/establish_conda_env.sh --install --py3
```

In order to switch to Python 3 the following environment variables need to be define:
```
export CHECK_PYTHON3=1
export CROW_USE_PYTHON3=TRUE
```

After that run_tests and raven_framework should use python3 instead of python2.

Note that if the establish conda script doesn't work, something like this can be tried:

```
conda create --name raven_libraries -y h5py=2.7.1 numpy=1.12.1 scipy=1.1.0 scikit-learn=0.19.1 pandas=0.20.3 xarray=0.10.3 netcdf4=1.4.0 matplotlib=2.1.1 statsmodels=0.8.0 python=3.6 hdf5=1.8.18 swig pylint coverage lxml
```