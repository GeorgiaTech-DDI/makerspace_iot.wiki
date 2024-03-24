## API Gateway Access

**Summary:** In the Spring 2024 semester, we have created an API Gateway hosted on AWS that has the capability to store the information that is taken from the IoT box. The information gets sent to a DyanmoDB table from IoT Core, which is then queried when the API gateway is called. 

## DynamoDB Table
The table created is fairly simple. We simply created a DynamoDB table using AWS and set the partition key to 'time_stamp' and the sort key to assetID (Note: the word 'timestamp' is a keyword, and you cannot be used to query a database when it is an attribute). We then stored all of the data into the table using a python lambda function found [here](https://github.com/GeorgiaTech-DDI/makerspace_iot/blob/main/Spring23_IoT/iot_box_dynamo_db.py). We included all of the acceleration data, as well as another attribute that states how long the machine has been running (denoted as machine_time). 

## API Gateway
The API gateway is also a simple application. I followed the following tutorial to produce the main API gateway function (shoutout to Chido for the link) the tutorial can be found [here](https://www.youtube.com/watch?v=snDW-5n01ak). 


