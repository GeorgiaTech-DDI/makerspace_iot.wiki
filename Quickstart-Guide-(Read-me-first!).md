To quickly set up an IoT box, read me. To learn more about the project or previous work from the project, view the in-depth documentation. 

The previous iteration of this project utilized a BeagleBoneBlack, but due to network connectivity issues and connection issues with the Teensy, it was deprecated in the most recent iteration in exchange for a Raspberry Pi; however, much of the github documentation may make reference to the BBB. 

💡Everything you want to know about the project!

***
## ➡️Project Aim & Inspiration & User Stories & Goals
Enable data collection for various machine parameters in Flower Invention Studio.

After going through various research papers we realized there was no paper which provided holistic knowledge of principles of mechanical, electrical, electronics and computer science to set up predictive maintenance in makerspace environment. The predictive maintenance techniques being used in the industry are complex, proprietary and expensive to implement.

As a PI, I want to have a way to know when the Cold Cut Saw is broken and be able aware of it as soon as possible.
As a PI, I want to have a way to monitor the Cold Cut Saw in real time to know when it needs maintenance.

We have made an IoT infrastructure which utilizes sensors to noninvasively gather data on various machine parameters like current, vibration, temperature etc. These machine parameters are constantly measured and stored in a cloud warehouse.

## ➡️Hardware used
- Microcontroller: Teensy 4.0 <br />
- Microprocessor: Raspberry Pi <br />
- Vibration sensor: MPU 6050 <br />
- Temperature sensor MLX 90614<br />

## ➡️What steps do new people have to take to understand the project?
1. Setting up the AWS pipeline
2. Setup Circuit & Teensy
3. Setup Raspberry Pi to connect to the Teensy
4. Setup Raspberry Pi to connect to AWS 
5. Enclose everything

## ➡️Quickstart Guide
### 1. Setting up the AWS pipeline


### 2. Circuit Assembly & Teensy Connection
1. Assembly all relevant parts:
* MPU 6050 
* MLX 90614
* Teensy 4.0
* Raspberry Pi 4 Model B
2. Place parts into a circuit together ensuring the SCL is in Pin 19 and SDA is in Pin 18 if using a Teensy 4.0. Align all the SCL, SDA, GND, and VCC connections (make sure to utilize the 3.3V connection). There is a circuit diagram for [reference](https://github.com/GeorgiaTech-DDI/makerspace_iot/blob/main/2%20-%20Circuit%20and%20Sensors/Schematics/V2_Makerspace_IoT_Schematic_Fritzing_bb.png), although it is slightly inaccurate with the wiring which is why it has text annotations. **ENSURE ALL CONNECTIONS ARE SOLDERED PROPERLY** There is also a PCB file available (made in Eagle) [here](https://github.com/GeorgiaTech-DDI/makerspace_iot/tree/main/2%20-%20Circuit%20and%20Sensors/Schematics/Eagle%20-%20Breakout%20BRD).

3. Flash the Teensy with this [code](https://github.com/GeorgiaTech-DDI/makerspace_iot/tree/main/2%20-%20Circuit%20and%20Sensors/MPU6050_Full_Suite), ensure to change the assetID to be the machine you want and change the delay to be how often you want to collect the data points (both are at the end of the script). **You will need to install appropriate libraries**:
* Adafruit_MLX90614.h
* ArduinoJson.h
* Wire.h

### 3. Raspberry Pi to Teensy
1. Install Raspbian or your operative system of choice (preferably linux based). 
2. After creating the Teensy Circuit, to connect the Teensy to the Raspberry Pi interface, just plug it in with a usb connection. 
3. To test the Teensy connection make sure to create a python virtual env and install minicom (which can be seen in the next step) then you can run this [script](https://github.com/GeorgiaTech-DDI/makerspace_iot/blob/main/3%20-%20Raspberry%20Pi/serialInit.py), ensure to change the serial port to "/dev/ttyACM0" and Baudrate to 57600.

### 4. Raspberry Pi to AWS
1. Install Dependencies in a python environment
`python3 - m venv IoT`
2. Activate the python virtual environment
`source ~IoT/bin/activate` - Depends on the Path of your python virtual environment (don't copy and paste this)
3. Install python dependencies now that the python environment is active
`sudo apt-get install minicom`
`pip install AWSIoTPythonSDK`
`pip install pyserial`
4. Now you can run this [script](https://github.com/GeorgiaTech-DDI/makerspace_iot/blob/main/3%20-%20Raspberry%20Pi/serialToAWS.py) to connect to AWS after entering the token values for your AWS connection.
5. To ensure that the script will run regardless, we will create a tmux session and create a shell script to start the tmux session on reboot.
`sudo apt install tmux`
`nano ~/start_tmux_session.sh`
Type this within the shell script:
`. /home/VIP/IoT/bin/activate` --> activate your python virtual env. On a new line type this:
`tmux new-session -d -s myscript 'python3/home/VIP/Desktop/serialToAWS.py'` --> runs the AWS python script, depends on the path of the python script. Exit and Save. After exiting and saving, type `chmod +x ~/start_tmux_session.sh` to ensure that the script is active. To create the cron job type `crontab -e` and at the bottom of the script type `@reboot /bin/bash -c "sleep 10 && /home/VIP/start_tmux_session.sh"` --> exit and save, this will create a cron job to execute the shell script to start the tmux session on reboot. 

6. Test by reboot `sudo reboot`. Furthermore some useful commands:
`tmux ls` - shows all tmux sessions that are running
`tmux attach -t myscript` - will attach to the tmux session and show you the data stream
`ctrl + b , d` - to detach from a tmux session

7. Connect via SSH. To connect just type something like `ssh VIP@iotbox-1.atllocal.net` and to exit the ssh session, type `exit`.

### 5. Enclose Everything

## ➡️Learn more about the sensors. 
- Know everything about vibration sensor MPU-6050: https://docs.google.com/document/d/1r2neOi8uGhan92e9DjsKKtxxqDJiMkUF84l4lC0W1Pw/edit?usp=sharing <br />
-  Know everything about temperature sensor MLX90614: https://docs.google.com/document/d/1phhB3WFZrKpIGyd0-lIQMWgj1KDxEgaFxqxmANvgIL0/edit?usp=sharing


## ➡️Project Teams
| Analytics      | Cloud/AWS | Sensor |
| ----------- | ----------- | ----------- | 
| Goal 1: To analyze the gathered data and work towards predictive maintenance. | Goal 1: Handle process from IoT Core to Dashboard.       | Goal 1: Provide a sensor suite that can record machine data.       |
|    | Goal 2: Scale monitoring to multiple machines.   | Goal 2: Create and improve firmware for data transfer to cloud.   |
