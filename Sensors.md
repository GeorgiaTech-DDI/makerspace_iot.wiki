# IoT Box - Sensors
## MLX906
### Introduction
#### The MLX906 sensor is a non-contact infrared temperature sensor that communicates using the I2C protocol. The temperatures that are detected are object temperature and ambient temperature. The object temperature range is -70 C to 380 C. The distance range for the temperature sensor is 1 cm - 5 cm. This was found by placing the soldering iron over the sensor and testing at various distance to see any noticeable changes in the temperature.
![](https://m.media-amazon.com/images/I/51xUoYbYdUL._AC_UF1000,1000_QL80_.jpg)

### How it Works?
#### The infrared radiation is detected on the convex lens of the detector called Thermopile. Based on the field of view, the thermophile is able to find how much infrared energy is detected and produce an electrical signal. The Signal-Conditioning Application Processor is then able to process this and send that information to the microcontroller. The temperature value will be based on average temperature in the field of view. This field of view is cone shaped being 90 degrees wide. 

### How to Implement on Arduino?
#### The pins on the temperature sensor are Vin, GND, SCL, and SDA. The Vin connects to the power supply (3 V), and the GND connects to ground. The SCL pin connects to the I2C clock pin (A5), and the SDA pin connects to the I2C data pin (A4). If more than one sensor needs to be connected to SDA and SCL, then the connection can be extended by either connecting the sensors on different buses or having an I2C extender.
![](https://static.wixstatic.com/media/c8d103_e2c3198b46d046e0a91499fab7c66699~mv2.png/v1/fill/w_700,h_423,al_c,q_85,enc_auto/c8d103_e2c3198b46d046e0a91499fab7c66699~mv2.png)



## Vibrational Sensor
