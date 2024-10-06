To quickly set up an IoT box, read me. To learn more about the project or previous work from the project, view the in-depth documentation. 

The previous iteration of this project utilized a BeagleBoneBlack, but due to network connectivity issues and connection issues with the Teensy, it was deprecated in the most recent iteration in exchange for a Raspberry Pi; however, much of the github documentation may make reference to the BBB. 

💡Everything you want to know about the project!

***
## ➡️Project Aim
Enable data collection for various machine parameters in Flower Invention Studio.

## ➡️Project inspiration 
After going through various research papers we realized there was no paper which provided holistic knowledge of principles of mechanical, electrical, electronics and computer science to set up predictive maintenance in makerspace environment. The predictive maintenance techniques being used in the industry are complex, proprietary and expensive to implement.

## ➡️ User Stories
As a PI, I want to have a way to know when the Cold Cut Saw is broken and be able aware of it as soon as possible.

As a PI, I want to have a way to monitor the Cold Cut Saw in real time to know when it needs maintenance.

## ➡️Project Goals
We have made an IoT infrastructure which utilizes sensors to noninvasively gather data on various machine parameters like current, vibration, temperature etc. These machine parameters are constantly measured and stored in a cloud warehouse.

## ➡️Hardware used
- Microcontroller: Teensy 4.0 <br />
- Microprocessor: Raspberry PI <br />
- Vibration sensor: MPU 6050 <br />
- Temperature sensor MLX 90614<br />

## ➡️What steps do new people have to take to understand the project?
1. Setting up the AWS pipeline
2. Setup Circuit & Teensy
3. Setup Raspberry Pi to connect to the Teensy
4. Setup Raspberry Pi to connect to AWS 
5. Enclose everything

## ➡️Learn more about the sensors. 
- Know everything about vibration sensor MPU-6050: https://docs.google.com/document/d/1r2neOi8uGhan92e9DjsKKtxxqDJiMkUF84l4lC0W1Pw/edit?usp=sharing <br />
-  Know everything about temperature sensor MLX90614: https://docs.google.com/document/d/1phhB3WFZrKpIGyd0-lIQMWgj1KDxEgaFxqxmANvgIL0/edit?usp=sharing

## ➡️Project Expectations
## ➡️Project Teams
| Analytics      | Cloud/AWS | Sensor |
| ----------- | ----------- | ----------- | 
| Goal 1: To analyze the gathered data and work towards predictive maintenance. | Goal 1: Handle process from IoT Core to Dashboard.       | Goal 1: Provide a sensor suite that can record machine data.       |
|    | Goal 2: Scale monitoring to multiple machines.   | Goal 2: Create and improve firmware for data transfer to cloud.   |

## ➡️Hardware used
- Microcontroller: Teensy 4.0 <br />
- Microprocessor: Raspberry PI <br />
- Vibration sensor: MPU 6050 <br />
- Temperature sensor MLX 90614 <br />