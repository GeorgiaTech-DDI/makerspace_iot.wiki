# IoT Box - Housing

## Current Implementation - Last Updated Fall 2024

## Archived - V2

### sticker - (download from original source for printing)
<img src="https://raw.githubusercontent.com/GeorgiaTech-DDI/makerspace_iot/main/images/Housing_Fall_2023/Sticker.png" width="300" height="225" />

### Fastener-Based Housing - Photos & Implementation

<img src="https://raw.githubusercontent.com/GeorgiaTech-DDI/makerspace_iot/main/images/Housing_Fall_2023/Image_4.PNG" width="300" height="225" />
<img src="https://raw.githubusercontent.com/GeorgiaTech-DDI/makerspace_iot/main/images/Housing_Fall_2023/image_2.jpg" width="300" height="225" />
<img src="https://raw.githubusercontent.com/GeorgiaTech-DDI/makerspace_iot/main/images/Housing_Fall_2023/image_3.jpg" width="300" height="225" />
<img src="https://raw.githubusercontent.com/GeorgiaTech-DDI/makerspace_iot/main/images/Housing_Fall_2023/image_1.jpg" width="300" height="225" />

 The Housing Implementation features a two-part assembly: the top assembly and the bottom assembly, both of which assembly together to create a robust, comprehensive housing. The top assembly features two countersunk holes for M2 x 0.4 x 8mm bolts (McMaster-Carr: 95836A111) to go through and secure the sensor-suite circuitry with 2 M2 x 0.4mm nuts (McMaster-Carr: 90591A111). The bottom assembly features built-in standoffs for mounting the BBB (Beagle Bone Black) which include blind holes for a M2 x 0.4 8mm bolts (McMaster-Carr: 95836A111) to screw into and secure the BBB. Furthermore, it includes blind holes for 6mm x 3mm magnets to be attached with a friction fit and glue if necessary.  

 Both parts of the housing assembly include adequate openings on the shorter ends to provide clearance or cables to be plugged into the BBB or the sensor-suite circuitry without having to either increase the size of the housing or circuit integration.  

 The entire housing assembly is assembled with 4 M5 x 0.8 x 60 mm bolts (McMaster-Carr: 91290A268) and 4 M5 x 0.8 nuts (McMaster-Carr: 90592A095). The nuts are integrated within the housing and the bolts screw in from the top side. The entire housing assembly once secured can be attached magnetically to the machine in question which in this instance is the horizontal band saw. Additionally, the housing features a laminated sticker implemented as a preventative measure for user tampering. Both the sticker, housing, and implementation can be seen in the pictures above. 

## Bill of Materials
            Part Name        | McMaster-Carr #| Quantity
    3D Printed – Bottom Half |       N/A      |    1
    3D Printed – Top Half    |       N/A      |    1
    M2 x 0.4 x 8mm Bolts     |    95836A111   |    6
    M2 x 0.4mm Nuts          |    90591A111   |    2
    M5 x 0.8 x 60 mm Bolts   |    91290A268   |    4
    M5 x 0.8 Nuts            |    90592A095   |    4


***
## Archived - V1

<img src="https://github.gatech.edu/storage/user/72235/files/a92aaaf5-8618-4c3f-83d4-7320ca37bf9b" width="400" height="300" />

For the most part, mechanical assembly of the IoT box follows the steps outlined in the IoT box guide on the FIS website:
https://www.fis.gatech.edu/multisensor-kit-mechanical-assembly/
We obtained the materials listed from Andrew Dugenske from the FIS team, but you can also find the parts of digikey (their part numbers are listed on the site).

The only modifications we've made to the above are:
1. Drill bits: The guide calls for a hole saw (see below), but at the invention studio we do not have hole saws in the correct size. We replaced the hole saws with Forstner bits if the sizes matched and a standard drill bit if they did not. If you are using the Invention Studio wood room tools, feel free to do the same. Make sure to turn the ventilation on (so you aren't breathing in ABS particles the whole time). I would also recommend drilling pilots holes to make it easier for the larger bits to catch.
2. Solder cape: We did not have to solder a cape onto the BBB. We are able to attach the Teensy with a mircoUSB, so no need to solder the cape on.

We were halted in our progress by complications with our sensor arrays, so we did not move past Task 4 on the guide.
![image](https://github.gatech.edu/storage/user/72235/files/667bd36c-b612-4b61-90c8-b9ba6c500e44)
Found at https://bestdrillbit.com/forstner-bit-vs-hole-saw/