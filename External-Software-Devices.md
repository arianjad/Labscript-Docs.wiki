* [Introduction](#introduction)
* [How is the communication done?](#how-is-the-communication-done?)
    * [Synchronous Communication](#synchronous-communication)
* [Features that can be implemented using the communication protocols:](#features-that-can-be-implemented-using-the-communication-protocols:)
* [Feature Implementation Examples](#feature-implementation-examples)
    * [Manual Control of LabVIEW Laser Lock:](#manual-control-of-labview-laser-lock:)
    * [Reflecting UNEXPECTED changes from ExternalSoftware GUI to BLACS GUI](#reflecting-unexpected-changes-from-externalsoftware-gui-to-blacs-gui)
    * [Reflecting EXPECTED changes from ExternalSoftware GUI to BLACS GUI](#reflecting-expected-changes-from-externalsoftware-gui-to-blacs-gui)
    * [Setting LabVIEW Laser Lock Before a Shot:](#setting-labview-laser-lock-before-a-shot:)
    * [Setting Ablation Laser Coords before Shot #1:](#setting-ablation-laser-coords-before-shot-#1:)
    * [Setting Ablation Laser Coords Before Shot #2:](#setting-ablation-laser-coords-before-shot-#2:)
    * [Keeping track of values for each shot:](#keeping-track-of-values-for-each-shot:)
* [Full Device Implementation Examples](#full-device-implementation-examples)

# Introduction
The ExternalSoftware (formerly known as RemoteControl) user_devices provides a way to perform synchronous and asynchronous communication between labscript BLACS and a program/software/GUI that is  _not_ implemented in labscript. 


# How is the communication done?
The  **client**  is the BLACS software, and they communicate with the  **server**  which is hosted on the external software. 

The  **server** opens up TCP/IP connections on a specific port, and the  **client**  binds to those ports. 


###  **Synchronous Communication** 
Implemented using REQ-REP sockets.


* The  **BLACS client** sends requests to the  **external software server.**  **BLACS client** waits for a response, this call is blocking


* The  **external software server**  processes those requests, then tells the BLACS client the request has been processed.


* The  **BLACS client** hears back a response and can continue with program execution


* Barring any processing time, the REQ-REP protocol typically completes within milliseconds. It's  **used for fast, low-latency, “real-time” communication** 



 **Asynchronous Communication** Implemented using PUB-SUB sockets.


* The  **external software publisher** publishes data to certain topics


* The  **BLACS client** can have multiple subscribers for as many topics they want to subscribe to


* When data is published, the  **BLACS client subscribers** receive those values and do whatever with them 


* There is typically a 300-500ms delay between when data is first published and when the subscriber reads it.  **Perfectly fine for human monitoring** .




# Features that can be implemented using the communication protocols:
Recall, BLACS allows for manual and buffered (hardware-timed) control of devices. The ExternalSoftware allows for both of these.

It is also crucial that our main Experiment Control/Data Acquisition Software has information of all the devices at all times, especially when saving shot data. 


* The ExternalSoftware ensures that we query and then save the current state of each ExternalSoftware when in their transition_to_buffered. If necessary, we can easily add a query to the state of the ExternalSoftware at the end of a shot. It should be simple to add in state machine flows to react to changes to the state during the shot.  





Each external software is unique, and the way we implement features such as manual/buffered mode programming or device querying will be different. 


# Feature Implementation Examples
Let’s go through a few examples to understand how communication protocols are used to achieve the aforementioned features. 


### Manual Control of LabVIEW Laser Lock:

* You make a change to the laser frequency in the BLACS tab


* This calls the program_manualBLACS worker function. 


* Inside program_manual we send a  **REQUEST** to LabVIEW to change the laser frequency to the new value.


* LabVIEW receives the request and internally changes the laser frequency to the request value. 


* LabVIEW **RESPONDS** that the new laser frequency has been set


* BLACS receives confirmation and moves 



A very similar structure can be used for manual control of Laser Raster program coordinates


### Reflecting UNEXPECTED changes from ExternalSoftware GUI to BLACS GUI

* you go into LabVIEW or Laser Raster program GUI and directly modify the laser frequency/coordinates instead of using BLACS.


* For the setpoints connections, we send a  **REQUEST** to poll the values of the ExternalSoftware. This is done at a low frequency (0.2Hz). The ExternalSoftware  **RESPONDS** with the value


* If BLACS and ExternalSoftware GUI are mismatched we warn the user in BLACS and the user can resolve it accordingly.




### Reflecting EXPECTED changes from ExternalSoftware GUI to BLACS GUI

* the actual frequency of lasers are constantly changing in LabVIEW.


*  **_each_** change results in the LabVIEW program to  **PUBLISH**  the new value to the corresponding topic named under the laser connection table name


* the BLACS tab  **SUBSCRIBER**  receives a value and updates the GUI tab accordingly.



As you can see, the asynchronous PUB-SUB communication is only used for manual mode feedback. 


### Setting LabVIEW Laser Lock Before a Shot:

* The user defines in the labscript sequence definition script to set the laser to a certain value (laser.set_frequency(value)). This can be a constant value (390.01238 nm), or can be a runmanager variable (LASER_FREQ_SWEEP).  


* The shot is executed and the state machine starts, calling the transition_to_bufferedBLACS worker function.


* In transition_to_buffered the .h5 file is unpacked for the value that each laser needs to be set to. A  **REQUEST**  is sent to set the value


* Once a  **RESPONSE** is received, we consider the Laser Lock device to be done transitioning to buffered. 




### Setting Ablation Laser Coords before Shot #1:

* The user defines in the labscript sequence definition script to set the laser position to a certain coordinate (laser.set_x_coord(value), laser.set_y_coord(value)). 


    * This can be a constant value (2.120mm), or can be a runmanager variable (LASER_X_COORD).  



    
* The shot is executed and the state machine starts, calling the transition_to_bufferedBLACS worker function.


* In transition_to_buffered the .h5 file is unpacked for the value that each coordinate needs to be set to. A  **REQUEST**  is sent to set each value.



It might make more sense to send both coordinates at the same time in one request. You would need to modify the Laser Raster program server side handling to accept the two values and then move in one go, rather than moving to x and y separately. 


* The Laser Raster program receives the new coordinates. It makes the driver calls to move the motors. Once the motors have stopped moving, send a  **RESPONSE** saying its complete.


* Once a  **RESPONSE** is received, we consider the Laser Raster device to be done transitioning to buffered.  




### Setting Ablation Laser Coords Before Shot #2:

* The user defines in the labscript sequence definition script, and they want the ablation laser to move, but not to a particular coordinate. The coordinate will be handled on the Laser Raster program side. The use can specify laser.trigger_laser_movement(bool) in the sequence. 


    * This can be a constant Boolean value or can be a runmanager variable (LASER_MOVEMENT=\[true, true, false, false]).  



    
* The shot is executed and the state machine starts, calling the transition_to_bufferedBLACS worker function.


* In transition_to_buffered the .h5 file is unpacked for the value that each coordinate needs to be set to. We see that we need to tell the Laser Raster program it needs to move to its next spot. A  **REQUEST**  is sent to communicate this.


* The Laser Raster program receives command. It internally queries what the next position is and makes the driver calls to move the motors. Once the motors have stopped moving, send a  **RESPONSE** saying it has been moved to \[NEW_X, NEW_Y].


* Once a  **RESPONSE** is received we save the values in an internal variable. we consider the Laser Raster device to be done transitioning to buffered.


* When the shot is complete, we save the internal variable value containing the new coordinates in the .h5 file.




### Keeping track of values for each shot:

* the external software is connected, but not being used in the shot. This can occur when you are not experimenting with laser frequency, you just have a value set inside LabVIEW. You are not setting it each shot.


* When the BLACS state machine begins executing the shot, it will call transition_to_buffered for ALL devices in the sequence connection table.


* In the ExternalSoftwaretransition_to_buffered we analyze the .h5 file and determine there is nothing for us to set.


* Instead of sending a  **REQUEST** of the value to set the ExternalSoftware to, we just query ALL the values and save them in the .h5 file at the end of a shot, in the post_experimentBLACS worker function.    




# Full Device Implementation Examples
This section will be a comprehensive rundown of the features of an example LaserLock and LaserRaster external software control, and how they are implemented in the user_devices folder.  

 **RemoteLaserLock - Controlling the Laser Lock GUI** labscript-devices



blacs_tabs



blacs_workers

Other Implementation Ideas?



 **RemoteLaserRaster - Controlling the Laser Raster GUI** Other Implementation Ideas?





*****

[[category.storage-team]] 
[[category.confluence]] 
