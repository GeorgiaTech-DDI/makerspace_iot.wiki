# Teensy JSON Formatting
JSON formatting is very important for sensor data organization in an Internet of Things (IoT)-based system. This allows for multiple sensor data to be sent in an organized manner to AWS IoT Core in one message. The final aim of this format is to replicate the Sparkplug format which send datas in JSON packages. In this project, the data will be sent in the following format and example below:
```
{
    assetID: "Cold_Cut_Saw_1",
    timestamp: 11398771,
    dataItemID: "Kalman_Machine_Angle_Roll",
    value: 24.30388832,
    currentTime: "2023-07-23T03:41:20.695Z"
}
```
This format can be easily understood by IoT Core and will be displayed in a "pretty print" JSON format as seen in the image below:

![IoT Core JSON formatting](https://github.com/GeorgiaTech-DDI/makerspace_iot/blob/315f0e2da76a6bdf28a2d7c3d904a11a80edfafb/images/iot_core_json_formatting.png)

To achieve this, the `ArduinoJSON` library will be utlized. This can be seen in the test code used linked [here](spring23/teensy_serialJson/teensy_serialJson.ino). Note that the test code uses a shared randomly generated variable at the moment as the electrical circuitry has not been finalized yet.