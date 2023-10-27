# Python Alternative Method for Serial Communication 

Due to Node-RED permissions issues, Node-RED cannot access the USB0 port without full access to the BBB. This would lead to a major security risk as an external user will have full access to the BBB. Hence, in order to communicate data between the BBB and the Teensy, the root or the BeagleBone user must be the one accessing it. To achieve this we use a python script that we can continuously while the BBB is turned on. The following steps are to show the process of getting the data communication set up.

1. Update any package information.

```sudo apt-get update```

2. Install minicom.

```sudo apt-get install minicom```


```
import serial
import json
import time
from AWSIoTPythonSDK.MQTTLib import AWSIoTMQTTClient

# Set up AWS IoT Core parameters
iot_endpoint = "Thing Endpoint"
iot_topic = "Name of topic"

# Paths to your AWS IoT Core certificate and private key
cert_path = "cert.pem.crt location"
key_path = "private.pem.key location"
root_ca_path = "AmazonRootCA1.pem location"

# Initialize the MQTT client
mqtt_client = AWSIoTMQTTClient("your-client-id")
mqtt_client.configureEndpoint(iot_endpoint, 8883)
mqtt_client.configureCredentials(root_ca_path, key_path, cert_path)

# Connect to AWS IoT Core
mqtt_client.connect()

# Set up the serial port
serial_port = "/dev/ttyACM0"
baud_rate = 57600
ser = serial.Serial(serial_port, baud_rate)

try:
    while True:
        # Read data from the serial port
        data = ser.readline().decode("utf-8").strip()
        
        if data:
            # Process the data (parse, manipulate, etc.)
            # In this example, we assume the data is in JSON format
            try:
                data_dict = json.loads(data)
                
                # Publish the data to the IoT topic
                payload = json.dumps(data_dict)
                mqtt_client.publish(iot_topic, payload, 1)
                print(f"Published: {payload}")
                
            except json.JSONDecodeError:
                print(f"Received invalid JSON data: {data}")

        # Sleep for a period (e.g., 1 second) before reading the next data
        time.sleep(1)

except KeyboardInterrupt:
    pass

# Disconnect from AWS IoT Core
mqtt_client.disconnect()

# Close the serial port
ser.close()
```