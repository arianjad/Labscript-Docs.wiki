labscript has a large set of existing device drivers. An exhaustive list of devices and a general overview can be found here: [https://docs.labscriptsuite.org/projects/labscript-devices/en/latest/devices/](https://docs.labscriptsuite.org/projects/labscript-devices/en/latest/devices/) .



Being familiar with the files that make up a labscript-device can be useful for debugging, understanding where to add/modify functionality, and even adding your own custom devices



Each device is made up of 3 classes that handle the various tasks.


* labscript_device (derives from IntermediateDevice/Device)


    * Defines the interface for the API for the device


    * configuring the device settings and properties


    * the high level commands (e.g. AO.ramp, DO.go_high, camera.expose) 



    
    * Defines how the high level commands are translated to hardware instructions that are saved in the h5 file



    
* BLACS_tab (derives from DeviceTab)


    * Defines the graphical tab that is present in the  **BLACS**  GUI. This tab provides graphical widgets for controlling hardware outputs and visualizing hardware inputs.


    * configures which functions are run when each button is pressed



    
* BLACS_worker (derives from Worker)


    * Defines the software control to the hardware. Any action that involves the hardware will invoke the corresponding function inside the BLACS_worker file to make the driver call to the hardware. Perhaps this is best exampled using some examples:  


    * ![image-20240821-141712.png](images/storage/image-20240821-141712.png)
    * You interface with the camera GUI and click the snap button. This schedules the snap worker class function that configures the camera (tells the camera to acquire an image), retrieves the images, and then stops the acquisition.


    * If you instead press the continuous button, that will call a different function in the worker class that makes a driver call to tell camera to continuously acquire and starts up a thread to constantly retrieve those images. upon pausing the continuous, we will invoke the worker class function that make the driver call to stop acquiring and suspends the image retrieval thread    


    * you write a shot to use the NI card, you put the shot in the queue to execute it. this implicitly calls the worker class function to transition device buffered. this function unpacks the h5 file to know what hardware instructions to execute, and then configures a task using the NI DAQmx driver to load the NI card buffer with those instructions. 



    

    
* 





*****

[[category.storage-team]] 
[[category.confluence]] 
