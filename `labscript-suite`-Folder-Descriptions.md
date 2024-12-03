This document outlines the key folders and files within the labscript-suite directory. This directory should generally not be moved after labscript has been installed.

* [Core Folders](#core-folders)
  * [1. Labconfig](#1.-labconfig)
    * [Important Configuration Parameters:](#important-configuration-parameters:)
    * [Note on Path Modifications:](#note-on-path-modifications:)
  * [2. Userlib](#2.-userlib)
    * [2.1 analysislib/%(apparatus_name)](#2.1-analysislib/%(apparatus_name))
    * [2.2 labscriptlib/%(apparatus_name)](#2.2-labscriptlib/%(apparatus_name))
* [Supporting Folders](#supporting-folders)
    * [3. app_saved_configs](#3.-app_saved_configs)
    * [4. Logs](#4.-logs)
  * [Developer Installation Folders](#developer-installation-folders)
    * [5. BLACS](#5.-blacs)
    * [6. Labscript-devices](#6.-labscript-devices)
    * [7. Labscript-utils](#7.-labscript-utils)
  * [PC-Specific Folders](#pc-specific-folders)

# Core Folders

## 1. Labconfig
Contains configuration files for the application, including:

{COMPUTER_NAME}.ini

This is the main configuration file. Key sections include:


```none
[DEFAULT]
apparatus_name = main_experiment_control
shared_drive = C:
experiment_shot_storage = %(shared_drive)s\Experiments\%(apparatus_name)s
userlib = %(labscript_suite)s\userlib
pythonlib = %(userlib)s\pythonlib
labscriptlib = %(userlib)s\labscriptlib\%(apparatus_name)s
analysislib = %(userlib)s\analysislib\%(apparatus_name)s
app_saved_configs = %(labscript_suite)s\app_saved_configs\%(apparatus_name)s
user_devices = user_devices

[paths]
connection_table_h5 = %(experiment_shot_storage)s\connection_table.h5
connection_table_py = %(labscriptlib)s\connection_table.py
```

### Important Configuration Parameters:

* apparatus_name: Set this to a name that describes your specific experiment.


* shared_drive: Set this to the path where experiment shots will be saved.




### Note on Path Modifications:
All other paths can be modified as needed. If you choose to modify file names (i.e. connection_table file name or user_devices folder), remember to update the corresponding entries in this configuration file.


## 2. Userlib
The primary location for user-created scripts and analysis tools.


### 2.1 analysislib/%(apparatus_name)
Stores all analysis scripts to be used in the Lyse application.


### 2.2 labscriptlib/%(apparatus_name)
Contains all experiment control files, including:


* connection_table.py: Defines and represents all hardware connections in the experiment


*  **experiment sequence scripts** {\*.py}: Defines the experiment logic that is later compiled into hardware instructions by runmanager


*  **experiment sequence globals** {\*.h5}: Defines the global variables that are used during the runmanager compilation  




# Supporting Folders

### 3. app_saved_configs
Default folder for automatically created files storing configurations of each application (Runmanager, BLACS, Runviewer).


### 4. Logs
Contains log files for each application. Notable files include:


* BLACS.log: Particularly useful for troubleshooting BLACS errors or issues




## Developer Installation Folders
The application folder also includes developer installations of some backend components to customize Labscript flow:


### 5. BLACS
Backend code for the BLACS application (runtime engine). This is where the state machine of the buffered mode execution is defined. 


### 6. Labscript-devices
Backend code for device drivers. This is where device interactions for manual or buffered mode tasks are defined.


### 7. Labscript-utils
Backend code containing utility functions and features used throughout BLACS and labscript-devices. Generally doesn't require frequent modifications.

These folders contain the core functionality of the application and are typically not modified by end-users.


## PC-Specific Folders
Some folders may be specific to individual PC setups. These are created during the installation/configuration process of the labscript-suite and will be unique to each computer although the structure will be the same.



*****

[[category.storage-team]] 
[[category.confluence]] 
