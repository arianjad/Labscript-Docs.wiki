
# Configuring the Python Environment:
We will use an environment manager to organize the files, packages, and package dependencies of our labscript installation. We are currently using miniconda since we will be installing most of the packages ourselves, but a full Anaconda distribution could also be used just fine.


## Install miniconda

* [https://docs.anaconda.com/miniconda/](https://docs.anaconda.com/miniconda/)


* Command line install:




```
curl https://repo.anaconda.com/miniconda/Miniconda3-latest-Windows-x86_64.exe -o miniconda.exe
start /wait "" miniconda.exe /S
del miniconda.exe
```

## Making conda visible in your terminal

```
conda init
```

# Installing Labscript

1.  **Define or grab an** environment.yml **file ** 




```yaml
name: labscript
channels:
  - defaults
  - conda-forge
  - labscript-suite
dependencies:
  - python==3.11.9
  - matplotlib
  - numpy
  - pyzmq=23.2.0
  - pyqt
  - pip
```

* It is important to create the environment from a .yml file that defines all our packages such that all the package dependencies can be resolved automatically and installed all at once.


* incrementally adding packages to the environment may cause issues with package versions and dependencies.




1.  **Make the environment** 




```
conda env create -f ./environment.yml
```

* This will create a a conda environment with the name listed under the .yml file.




## Activating the environment

```
conda activate labscript
```

## First time Labscript setup:

* creating the above environment will result in labscript to be properly installed


* activate the labscript environment


* automatically create the labscript-suite folder that contains initial/example labscript configurations in your home directory




```
labscript-profile-create  
```

* to create executables for the 4 labscript applications




```
desktop-app install blacs runmanager runviewer lyse
```
more details: [https://docs.labscriptsuite.org/en/latest/installation/regular-anaconda/](https://docs.labscriptsuite.org/en/latest/installation/regular-anaconda/)


# Developer Install 

*  If you want to customize the operation of labscript, you can install editable versions of the backend code.


* The following folders


* In order to install developer versions of certain folders, use one of the following options with the labscript conda env activated and from the labscript-suite directory




```
C:\Users\wkheisenberg\labscript-suite> pip install --no-build-isolation --no-deps ^
-e labscript -e runmanager -e blacs -e lyse -e runviewer -e labscript-devices -e labscript-utils
```


*****

[[category.storage-team]] 
[[category.confluence]] 
