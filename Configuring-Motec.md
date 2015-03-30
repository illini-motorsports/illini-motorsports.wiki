####GPS-L5
Adjust -> General -> Communications -> RS232 Telemetry Setup
 1. Baud gets 19201
 * Data Set gets 0

#### CAN
Adjust -> General -> Communications -> CAN setup

_PCB data_
 1. CAN 0 Data gets 8
 * CAN 0 Address gets 512
 * CAN 0 transfer rate gets 33

_PCB ADL Messages_
 1. CAN 2 Data gets 4
 * CAN Address gets 144

####CAN Inputs
Adjust -> Sensor Setup -> Input Setup...

_Custom ADL Message (rotary switch, toggle switch, etc.)_
 1. select the User tab in the window
 * select an unused line
 * select Change button
 * in Channel section for Name: and Abbreviation: give the channel an appropriate name and nickname respectively
 * in Channel section for input source drop-down select appropriate ADL channel
 * in Calibration section select custom to enable the drop-down menu and choose a unit if possible
 * in Calibration section select Table and enter two points that define the desired scalar
 * select OK to save changes in the Calibration Table window
 * select OK again to save changes in the Input Setup window

_Accelerometer_
 1. select the Other tab in the window
 * select the line with “Lateral G Force (G Lat)” in Channel Name column
 * select Change button
 * in Channel section for input source drop-down select appropriate ADL channel
 * in Calibration section select custom to enable the drop-down menu and choose G 3 decimal places
 * in Calibration section select Table and enter two points that define the desired scalar
 * select OK to save changes in the Calibration Table window
 * select OK again to save changes in the Input Setup window
 * select the line with “Longitudinal G Force (G Long)” in the Channel Name column
 * repeat steps 3 through 8 to setup Longitudinal G Force