
* BLACS


    * Interfaces between 2 modes of operation: the execution of shots under hardware timing, and the manual control of hardware devices (by users) via the GUI. The GUI is split into 2 sections: 


    1. The queue of shots to execute 


    1. The main GUI for each device allowing you to manually control the output of the hardware devices when not running shots. 


    1. We can control each of the signals independently, lock values that are sensitive and shouldn’t be changing 



    
    * What's different from cicero here? Not much. 


    1. Maybe a more modern interface to manually control your devices while doing some rapid manual mode tuning, debugging, or device calibration  


    1. Fundamentally, both control softwares give you simple control of DDS signals, Digitial outputs, Analog outputs, communication with serial devices and other instruments such as EMCCDs or SLMs 



    

    
* Connection Table


    * How do you specify and configure all the hardware devices and their respective connections



    
* Pseudoclocks (NEW)


    * The clocking device used internally by labscript. They handle compiling the pseudoclock signals and expect the devices being controlled to be timed using the output of the pseudoclock device. The pseudoclock is essentially a lossless-ly compressed clock signal that is used to step through the programmed instructions on your devices. Discuss the numbers associated with the timing resolution achievable with already implemented solutions. From 133MHz to 500MHz. Extensive work has gone into developing and benchmarking the timing. [https://arxiv.org/html/2406.17603v1](https://arxiv.org/html/2406.17603v1)  


    * If you are running into problems where your shot length is limited due to the hardware device being programmed not being able to support the number of instructions, a pseudoclock may be of interest to you 



    





*****

[[category.storage-team]] 
[[category.confluence]] 
