  * [Basic Installation](#basic-installation)
  * [Developer Installation](#developer-installation)
  * [Main ](#main-)
    * [Remote Synchronization](#remote-synchronization)
    * [Local-Only Folders](#local-only-folders)
    * [Custom Local Folders](#custom-local-folders)
    * [Synchronized Content](#synchronized-content)
  * [Developer Install Folders](#developer-install-folders)
    * [Key Points:](#key-points:)

## Basic Installation
Upon installing the Labscript application, a labscript-suite folder is automatically created with the following subfolders:


* app_saved_configs


* labconfig


* logs


* userlib




## Developer Installation
After the regular install, you may need to perform a developer installation if you want modifications to the default labscript backend flow (which is what I have been working on). The developer installed folders include:


* blacs


* labscript-devices


* labscript-utils




## Main labscript-suite folders 

### Remote Synchronization
Each computer with  **Labscript** installed has its labscript-suite folder linked to a remote origin on GitHub: [https://github.com/shafinulh/RaX-labscript](https://github.com/shafinulh/RaX-labscript) .


### Local-Only Folders
The .gitignore file in the repository specifies that certain folders should not be synchronized with the RaX remote repository linked above:


* app_saved_configs/


* labconfig/


* logs/


* blacs/


* labscript-devices/


* labscript-utils/



These folders remain local to each computer and are not pushed to or pulled from the remote. 

The last 3 developer install folders are also remote folders, but they are NOT synched with the RaX-labscript repo. Keep reading to understand how those are synchronized to their own separate repos.


### Custom Local Folders
When creating a new local folder (e.g., network_testing for computer-specific scripts):


1. Create the folder within the labscript-suite directory.


1. Add the folder name to the .gitignore file to keep it local.



If you later decide to make a local folder accessible across all computers, you can remove it from .gitignore and push it to the remote repository.


### Synchronized Content
The primary synchronized content is the userlib folder. This folder contains subfolders for each apparatus_name. Keeping all RaX userlibs in one repository allows for easy reference and file copying between different computers. The computers cannot all share one common repository since they will be controlling different hardware and corresponding connection tables.

 **Note:**  The remote synchronization of the userlib/labscript-suite is primarily for development and testing purposes. In the final environment, you typically won't have multiple computers running different hardware simultaneously like we currently do with  **Lyman29** and  **Main Exp Control** .


## Developer Install Folders
The developer install folders (BLACS, labscript-devices, and labscript-utils) contain the main backend code. These folders are linked to separate remote repositories:


* [http://github.com/shafinulh/blacs](http://github.com/shafinulh/blacs)


* [http://github.com/shafinulh/labscript-devices](http://github.com/shafinulh/labscript-devices)


* [http://github.com/shafinulh/labscript-utils](http://github.com/shafinulh/labscript-utils)




### Key Points:

1. These repositories define the core functionality of Labscript and are not specific to individual computer installations like the labscript-suite previously discussed. They essentially determine the version of Labscript that runs "under the hood" on any given machine.


1. Each backend repository has multiple branches:


    * default-labscript: the original backend


    * master: Stable, optimized backend


    * Feature branches: For new experimental feature development



    
1. These are shared remote folders - when making local changes:


    * Push changes to the remote repository


    * Other computers can pull from remote to see those changes.



    



*****

[[category.storage-team]] 
[[category.confluence]] 
