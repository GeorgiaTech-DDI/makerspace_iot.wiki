# Setup

## Etching the BBB Firmware Image
A Beagle Bone Black also abbreviated as BBB is a microprocessor that has the capability to connect to AWS IoT Core through an MQTT publish and subscribe communication. To use the BBB, an image must be flashed to the BBB. This will be firstly done by etching the image into a SD Card.

1. Install the [balenaEtcha](https://www.balena.io/etcher) application.
2. Download the required software from the [Beagle Bone Website](https://beagleboard.org/latest-images).
3. Once downloaded, the `.img` must be extracted from the compressed file. Note that using Windows to extract file will not work; instead use other applications like 7-Zip or WinRAR.
4. Click `Flash from file` and choose the image that have just been extracted.
5. Click `Select target` and select the SD card that will be used to flash the BBB.
6. Begin the flashing.

Once the image has finished etching ...

## Connect BBB to GTOther WiFi (at Georgia Tech) (FIS)
For non-graphical desktop machines like BBBs, the `GTOther` WiFi must be used. This makes the WiFi connection more complciated. To connect the BBB to `GTOther`, the MAC address of the BBB must be identified.

1. View the status of the network interfaces on the BBB.
`debian@beaglebone:~$ ifconfig`
2. The MAC address is located at the `ether` in the paragraph that contains `UP,BROADCAST,RUNNING,MULTICAST,DYNAMIC`.
3. Follow the rest of the steps on the [FIS guide](https://www.fis.gatech.edu/how-to-configure-bbw-wifi/). 

After connecting the BBB to `GTOther`, the device must be registered with Georiga Tech LAWN for security reasons.

1. Go to the Georgia Tech [LAWN](https://portal.lawn.gatech.edu/) webpage.
2. Login into your GT Account.
3. Click `Enter a Different Device`.
4. Fill out the needed inputs, including the MAC address,  and the amount of duration of the connection.
5. Double-check if there is a working connection by running the Connman network manager and running `services`. `A0` or `AR` means that there is a connection.

**Note:** if connecting to Georgia Tech GTOther Wi-Fi, there can often be disconnections. An alternative to this is through eduroam which is documented [here](https://github.gatech.edu/InventionStudio/makerspace_iot/wiki/iotBox_bbb_eduroam).

## References
Factory Information Systems Center
