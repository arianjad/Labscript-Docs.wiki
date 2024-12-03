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


* these devices are programmed to store the hardware instructions in the on-board device buffer at the start of the shot.


* the clocking signal then steps through these instructions to provide hardware timed output during the shot



Device - Devices that don’t require hardware timed instructions


* they are communicated/set only during manual mode or before a shot using USB, COM, TCP/IP




# Setting Up Physical Devices in Python
The connection table is defined in the connection_table.py file, that lives in the path defined in your labconfig .INI settings. The following code snippets are examples of how you can set up the basic functionalities of the devices and then define the settings to configure the device however you want. 


## Importing the Devices

```py
##### Import from the official Labscript Devices ###########
from labscript_devices.PrawnBlaster.labscript_devices import PrawnBlaster
from labscript_devices.NI_DAQmx.models.NI_PXIe_6361 import NI_PXIe_6361
from labscript_devices.NI_DAQmx.models.NI_PCIe_6363 import NI_PCIe_6363
from labscript_devices.NI_DAQmx.models.NI_PXIe_6739 import NI_PXIe_6739
from labscript_devices.NI_DAQmx.models.NI_PXIe_6535 import NI_PXIe_6535

##### Import from the custom RaX user_devices ###############
from user_devices.RemoteControl.labscript_devices import RemoteControl, RemoteAnalogOut, RemoteAnalogMonitor
from user_devices.NuvuCamera.labscript_devices import NuvuCamera
```

* import the device from the labscript official devices (labscript-devices folder) or from user defined devices (userlib/user_devices folder)


* when configuring a device with 




### Importing Other Connections/Devices: (??)

```py
from labscript import (
    DigitalOut,
    AnalogOut,
    AnalogIn,
    start,
    stop,
    add_time_marker
)
```

## Examples

### Pseudoclock

```py
# PseudoClock
pb = PrawnBlaster(
    name='pb',
    com_port='COM5',
    num_pseudoclocks=2
)

clockline_0 = pb.clocklines[0]
clockline_1 = pb.clocklines[1]] ]></ac:plain-text-body></ac:structured-macro><ul><li><p>this implicitly creates 2 <code>pseudoclock</code> devices, and a <code>clockline</code> for each.</p></li></ul><h3>NI Device</h3><ac:structured-macro ac:name="code" ac:schema-version="1" ac:macro-id="258877d4-908b-433b-a160-3bf21b4e3808"><ac:parameter ac:name="language">py</ac:parameter><ac:plain-text-body><![CDATA[# NI-6361 Multi-Function Card used for.....
ni_6361_max_name = "PXI1Slot8" # NI card name configured in and obtained from NI MAX software
ni_6361_clockline = pb.clocklines[1] 

ni_6361_mio = NI_PXIe_6361(
    name='ni_6361_mio', 
    parent_device=ni_6361_clockline,
    clock_terminal=f'/{ni_6361_max_name}/PFI1',
    MAX_name=f'{ni_6361_max_name}',
    acquisition_rate=1000e3,
)
```

* will implicitly set up the device based on the internal settings/capabilities of the device


* 




### Input/output Signals

```py
ao0_6361 = AnalogOut(name='ao0_6361', parent_device=ni_6361_mio, connection='ao0')
ao1_6361 = AnalogOut(name='ao1_6361', parent_device=ni_6361_mio, connection='ao1')

do0_6361 = DigitalOut(name='do0_6361', parent_device=ni_6361_mio, connection='port0/line0')
do1_6361 = DigitalOut(name='do1_6361', parent_device=ni_6361_mio, connection='port0/line1')

ai0_6361 = AnalogIn(name='ai0_6361', parent_device=ni_6361_mio, connection='ai0')
ai1_6361 = AnalogIn(name='ai1_6361', parent_device=ni_6361_mio, connection='ai1')
```

* 




### Nuvu Camera

```py
# Nuvu Camera
# NOTE: The initialization of the NuvuCamera creates an implicit DO under the name "camera_trigger" at the specified connection.
camera = NuvuCamera(
    name="camera",
    parent_device=ni_6361_mio,
    connection="port0/line2",
    serial_number=0xDEADBEEF, # NUVU camera initialization does not require serial_number, no need to touch this
    mock=False
)
# NOTE: The NI-DAQmx driver requires an even number of digital output channels.
# If you have an odd number of DOs in use, create a dummy DO to satisfy this requirement.
DigitalOut(name='dummy_for_even', parent_device=ni_6361_mio, connection='port0/line3')
```

* s




## Customizable Settings

* you have a high level idea of what settings the device supports and how it can be configured.


* you have no idea how to configure those in labscript, and what the labscript drivers supports


* hovering over the device name will give you a glimpse into what parameters the device accepts.



![image-20240819-154859.png](images/storage/image-20240819-154859.png)
* you can further understand what each of the parameters does by ctrl+click on the device class name, which brings you to the initialization function. the doc string in the initialization function will hopefully provide you with a lot more details on the params. Here is the init and docstring of the PrawnBlaster pseudoclock: 




```py
def __init__(
    self,
    name,
    trigger_device=None,
    trigger_connection=None,
    com_port="COM1",
    num_pseudoclocks=1,
    out_pins=None,
    in_pins=None,
    clock_frequency=100e6,
    external_clock_pin=None,
    use_wait_monitor=True,
):
    """PrawnBlaster Pseudoclock labscript device.

    This labscript device creates Pseudoclocks based on the PrawnBlaster,
    a Raspberry Pi Pico with custom firmware.

    Args:
        name (str): python variable name to assign to the PrawnBlaster
        com_port (str): COM port assigned to the PrawnBlaster by the OS. Takes 
            the form of `'COMd'`, where `d` is an integer.
        num_pseudoclocks (int): Number of pseudoclocks to create. Ranges from 1-4.
        trigger_device (:class:`~labscript.IntermediateDevice`, optional): Device
            that will send the hardware start trigger when using the PrawnBlaster
            as a secondary Pseudoclock.
        trigger_connection (str, optional): Which output of the `trigger_device`
            is connected to the PrawnBlaster hardware trigger input.
        out_pins (list, optional): What outpins to use for the pseudoclock outputs.
            Must have length of at least `num_pseudoclocks`. Defaults to `[9,11,13,15]`
        in_pins (list, optional): What inpins to use for the pseudoclock hardware
            triggering. Must have length of at least `num_pseudoclocks`. 
            Defaults to `[0,0,0,0]`
        clock_frequency (float, optional): Frequency of clock. Standard range
            accepts up to 133 MHz. An experimental overclocked firmware is 
            available that allows higher frequencies.
        external_clock_pin (int, optional): If not `None` (the default), 
            the PrawnBlaster uses an external clock on the provided pin. Valid
            options are `20` and `22`. The external frequency must be defined
            using `clock_frequency`.
        use_wait_monitor (bool, optional): Configure the PrawnBlaster to
            perform its own wait monitoring.

    """
```

* it should be simple enough to read through the code associated with a param you are interested in to see how it is configured in the backend.







*****

[[category.storage-team]] 
[[category.confluence]] 
