For more details, see the official labscript Connection Table documentation: [https://docs.labscriptsuite.org/projects/labscript/en/stable/connection_table/](https://docs.labscriptsuite.org/projects/labscript/en/stable/connection_table/)


# Overview:
The  **connection table** is an intuitive way to map out the way input/output devices are connected to each other in the lab. The following figure is a good visualization of a sample connection table and the connections between all the devices.

![image-20240819-141159.png](images/storage/image-20240819-141159.png)
## Device Hierarchy
There are 3 families of devices

PseudoclockDevice: 


* These are the top most device in the hierarchy. They do not have a parent device that tells them when to update their output.


* Each PseudoclockDevice instance should have one or more Pseudoclock children. Some PseudoclockDevice instances may automatically create these children for you (check the device specific documentation). In turn, each Pseudoclock will have one of more ClockLine instances connected to it. These ClockLine instances generally refer to physical outputs of a device which will be used to clock another device. However, in some cases, one or more ClockLine instances may be internally created for you (check the device specific documentation).


* Any NON-pseudoclock device must have a Pseudoclock as its parent



IntermediateDevice - Devices with hardware timed outputs


* you program these devices to store the hardware instructions in the on-board device buffer at the start of the shot.


* the clocking signal then steps through these instructions to provide hardware timed output during the shot



Device - Devices that don’t require hardware timed Devices


* they are communicated/set only during manual mode or before a shot using USB, COM, TCP/IP




# Examples

## Pseudoclock

```py
# PseudoClock
pb = PrawnBlaster(
    name='pb',
    com_port='COM5',
    num_pseudoclocks=2
)
```
Writing the Connection Table:


* import the device from the labscript official devices (labscript-devices folder) or from user defined devices (userlib/user_devices folder)


* when configuring a device with 











*****

[[category.storage-team]] 
[[category.confluence]] 
