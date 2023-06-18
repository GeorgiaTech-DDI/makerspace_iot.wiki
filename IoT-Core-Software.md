# AWS IoT Core 🐉
**Introduction:** IoT Core is the center of all things, well Internet of Things. The possibilities are endless with this AWS application. For the VIP IoT box project we mainly used it as a means of receiving data from Node Red.

**Creation:** To get started with IoT Core create an **IoT** **Thing**. Yes, it really is called a thing. This will act as the endpoint to your NodeRed Flows. Creating a thing is easy. Simply choose a name, and auto generate a key. When creating a policy, we started off by simply giving it an allow all policy. Create a custom policy and use the following code to have an allow all policy (we will have to change this later to be more secure, but for testing let's do this to make it easy). 



`{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "*",
      "Resource": "*"
    }
  ]
}`


**IMPORTANT NOTE:** Upon creation of your thing, a pop-up will occur telling you to download your certificates. **DO THIS.** Put the someplace safe. You will need these later. 

Yup, now you're done. You can now send messages to your own IoT thing. 


***
**Receiving** **Data:** To get data into the IoT core, go to the tab on the left and select **MQTT** **Test** **Client**. The MQTT client is the actual endpoint where you can see the data you get from Node Red. Type in the topic into the box and select subscribe. The topic we are using is `/bbb_test`. Now, we have to ensure we correctly send the data from Node Red to IoT core.

**Back** **to** **NodeRed:** In Node Red there are only a few changes to make to ensure the data is sent to the Iot Core. Follow the following steps. 

1. Click on the MQTT out Node
2. Click on the pencil icon next to server
3. In the box next to **Server**, enter the endpoint location for your IoT core. The endpoint can be found in the **settings** tab in IoT core.
4. Update the **port** to 8883
5. Make sure connect automatically and Use TLS are clicked
6. Click the pencil icon next to TLS configuration
7. Now, upload your IoT thing certificate in the certificate upload button, and upload the private key
8. Also upload the **AmazonRootCA1.pem** key under CA certificate.
9. Hit update
10. The protocol should be **MQTT V3.1 Legacy**
11. Make sure use clean session is clicked
12. Hit update and you're done!

You can now inject data using the inject node in node red and you should see it populate on your MQTT broker page in AWS.