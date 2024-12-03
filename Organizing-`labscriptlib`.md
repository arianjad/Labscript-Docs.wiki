Maintaining a well-organized folder structure is crucial for the efficient management of experiments. This document outlines the current folder structure I suggest using, but is by no means the only way to go about it.

As you read this documentation, follow along with a real example at [https://github.com/shafinulh/RaX-labscript/tree/master/userlib/labscriptlib/main_experiment_control](https://github.com/shafinulh/RaX-labscript/tree/master/userlib/labscriptlib/main_experiment_control). 


## Current Folder Structure
Our experiment control application uses the following folder structure:


```
experiment_specific_folder_name/
├── sequences/
│   └── device_testing/
├── sequences_globals/
├── subsequences/
├── subsequences_globals/
└── connection_table.py
```

### Detailed Description

1.  **sequences/** 


    * Scripts that define the high-level logic of the experiment shot. These scripts are built up using labscript primitive operations for each device, along with more complex custom defined subsequences.



    1.1  **device_testing/** 


    * Scripts demonstrating individual functionality of different lab devices, to isolate and test specific hardware components.



    
1.  **sequences_globals/** 


    * .h5 files with global variables used in the sequences. 


    * I have been making a globals file for each of the sequences.



    
1.  **subsequences/** 


    * A single script subsequences.py that defines subsequence and utility functions serving as building blocks for larger experiment sequences. 


    * These functions are imported as reusable components in multiple sequences



    
1.  **subsequences_globals/** 


    * .h5 files with global variables specific to subsequences.


    * I have been making globals files for each of the subsequences defined in subsequences.py. The name of the globals file matches that of the subsequence function name. 



    
1.  **connection_table.py** 


    * Defines all hardware connections and configurations for the lab setup. 



    

 **NOTE:** the ENTIRE labscriptlib/%(apparatus_name) is saved in the h5 after each shot. Therefore, spreading an experiment sequence across multiple files (subsequences.py, utils.py, etc.) is not a problem. 





*****

[[category.storage-team]] 
[[category.confluence]] 
