# IoT Box - Eletrical
## ➡️ SCT-13

![image](https://github.gatech.edu/storage/user/72235/files/0668a675-49c0-445a-a39d-1a15d20d9761)

The SCT is an analog current sensor, whose outputs are AC signals proportional to the current running through the middle. The SCT both outputs signals that the Teensy cannot read, both because they are too high in amplitude and have a negative piece of the waveform. In order to process the signal, we would have to employ a rectifying circuit. As such, we decided to pursue a different sensor.

## ➡️ ACSN-250-AE
![image](https://github.gatech.edu/storage/user/72235/files/738f0941-4061-4e66-b3ef-e788ec420db8)
This sensor is a digital current sensor that closes a switch in the presence of 120mA of current (as we observed). Our understanding of the sensor was that the switch only closed with more than 1.25 amps of current, but we later found this is the max trip point, not the minimum. Thus, we've determined to move forward with a different sensor.