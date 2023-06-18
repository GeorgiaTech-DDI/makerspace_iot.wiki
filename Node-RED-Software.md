## Node-Red 🚨

We mainly used Node-Red as a platform tool to send data to IoT core through JSON messages. 
<img width="737" alt="Screen Shot 2023-03-09 at 9 56 30 PM" src="https://github.gatech.edu/storage/user/68643/files/d9e42354-0458-43bd-a62a-569cee3c66a9">
<br /> 
_Basic flow used in Node-Red_

<br /> 
Now I'd like to break down each of the images seen in the above _flow_ in this Node-Red window. With help on how to download Node-Red, check out this video
<a href="https://www.youtube.com/watch?v=9cHxLJq30AI">for Mac</a>, 
and this video 
<a href="https://www.youtube.com/watch?v=TbXU3PRDN1w">for Windows</a>.
<br />

### Breakdown


<img width="149" alt="Screen Shot 2023-03-09 at 10 31 51 PM" src="https://github.gatech.edu/storage/user/68643/files/b62921b0-b15b-4777-8c23-869274d9cb1f">
<br /> 

The button above is called the _**inject node**_ . The node above is used to send data to the IoT core. When you click on the button you send a message to wherever it goes to. The message I sent to the IoT core is the following, with the message being in the JSON format:
<br /> 
`{
    "time_stamp": 30,
    "amps": 20,
    "c": 30
}`
<br /> 
<br /> 

<img width="443" alt="Screen Shot 2023-03-09 at 10 42 48 PM" src="https://github.gatech.edu/storage/user/68643/files/9cb7b68f-71ed-474c-8866-f3bf705ecfc7">
<br />
The node to the right of the _**inject node**_ is a _**debugging node**_ . The following node can be utilized to check what information in being sent out. On the top right of the node-red window click on the _**bug**_ icon to see what the output is to debug your flow. You can connect the two nodes simply by dragging your mouse from the little grey box to the right of the inject node to the debug node. 
<br />

<img width="453" alt="Screen Shot 2023-03-09 at 10 50 52 PM" src="https://github.gatech.edu/storage/user/68643/files/330dd3d8-7809-45eb-b2ba-5b8698466397">

<br /> 
The new purple node you see above is an mqtt **_output node_** .This endpoint is how we will connect to the AWS IoT core. 