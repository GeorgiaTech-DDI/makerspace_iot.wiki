# Python Alternative Method for Serial Communication 

Due to Node-RED permissions issues, Node-RED cannot access the USB0 port without full access to the BBB. This would lead to a major security risk as an external user will have full access to the BBB. Hence, in order to communicate data between the BBB and the Teensy, the root or the BeagleBone user must be the one accessing it. To achieve this we use a python script that we can continuously while the BBB is turned on. The following steps are to show the process of getting the data communication set up.

1. Update any package information.

```sudo apt-get update```

2. Install minicom.

```sudo apt-get install minicom```

3. Set minicom settings to the correct configuration.

```sudo minicom -s```

4. When configured, exit the menu to get access to the data.

5. Run this [python file](https://github.com/GeorgiaTech-DDI/makerspace_iot/blob/main/BeagleBone/serialInit.py) on the beagle bone to turn on the serial communication.

6. After receiving data, run the [main file](https://github.com/GeorgiaTech-DDI/makerspace_iot/blob/main/BeagleBone/serialToAWS.py) which starts the sending of received data to IoT Core.
