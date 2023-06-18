# Node-RED Integration

Node-RED is an easy block programming software that is used to facilitate data around the BBB to a real-time teensy as well as AWS IoT Core. To use the Node-RED must be set up both locally and through WiFi on the BBB.

## Node-RED Setup
1. If the BBB is connected to WiFi, locally open Node-RED on the BBB using the link: `http://192.168.7.2:1880`. Note that this work only with Chrome and Firefox browsers.
2. Create a simple flow by connecting a inject node with a debug node.
3. Click `deploy`.
4. Test the flow by pressing the button beside the inject node. The payload message should be shown on the debug page.

## Node-RED Flow
The nodes used in this Node-RED flow is the:
1. Serial.in
2. JSON
3. MQTT
```
[{"id":"e3f21e83.ce01d","type":"tab","label":"Flow 2","disabled":false,"info":""},{"id":"dc469af1.e68c38","type":"debug","z":"e3f21e83.ce01d","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"payload","x":570,"y":140,"wires":[]},{"id":"f0693f9f.cadec","type":"json","z":"e3f21e83.ce01d","name":"","property":"payload","action":"str","pretty":false,"x":370,"y":140,"wires":[["dc469af1.e68c38","1dc4992e.513dd7"]]},{"id":"7779c8b7.357e18","type":"serial in","z":"e3f21e83.ce01d","name":"","serial":"91b8c1cb.f0b33","x":180,"y":140,"wires":[["f0693f9f.cadec","f469d975.2cadb8"]]},{"id":"f469d975.2cadb8","type":"debug","z":"e3f21e83.ce01d","name":"","active":true,"tosidebar":true,"console":false,"tostatus":false,"complete":"false","x":360,"y":240,"wires":[]},{"id":"1dc4992e.513dd7","type":"mqtt out","z":"e3f21e83.ce01d","name":"","topic":"","qos":"","retain":"","broker":"","x":580,"y":240,"wires":[]},{"id":"91b8c1cb.f0b33","type":"serial-port","z":"","serialport":"/dev/ttyACM0","serialbaud":"9600","databits":"8","parity":"none","stopbits":"1","newline":"\\n","bin":"false","out":"char","addchar":false,"responsetimeout":"10000"}]
```
![node-RED flow](https://github.gatech.edu/InventionStudio/makerspace_iot/blob/main/images/node-RED-flow.png)