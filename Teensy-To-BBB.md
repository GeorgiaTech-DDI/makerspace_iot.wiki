# Teensy and BBB Circuitry
For the Teensy to send sensor data to the BBB, a serial communication must be established. 

This is easily done so by connecting a Teensy and BBB with a micro USB cable: the micro USB is connected to the Teensy and the USB-A side of the cable is connected to the BBB. The image below shows this simple connection.

![Teensy BBB Connection](https://github.com/GeorgiaTech-DDI/makerspace_iot/blob/315f0e2da76a6bdf28a2d7c3d904a11a80edfafb/images/elements/iot_Box_BBB.png)

By connecting via a micro USB cable, Teensy is able to serially print any data for the BBB to read. This will be achieved by creating a Node-RED flow that uses the `Serial.in` node which is explained in the page linked **[here](https://github.gatech.edu/InventionStudio/makerspace_iot/wiki/iot_Box_node_red_integration)**. The Arduino program to send Serial data from the Teensy is shown in this **[link](https://github.gatech.edu/InventionStudio/makerspace_iot/blob/main/spring23/teensy_serialJson/teensy_serialJson.ino)**. 