## API Gateway Access

**Summary:** In the Spring 2024 semester, we have created an API Gateway hosted on AWS that has the capability to store the information that is taken from the IoT box. The information gets sent to a DyanmoDB table from IoT Core, which is then queried when the API gateway is called. 

## DynamoDB Table
The table created is fairly simple. We simply created a DynamoDB table using AWS and set the partition key to 'assetID' and the sort key to 'time_stamp' (Note: the word 'timestamp' is a keyword, and you cannot be used to query a database when it is an attribute). Using time_stamp as the sort key allows for easy queries on large amounts of data which helps when large amounts of data are in the database. We then stored all of the data into the table using a python lambda function found [here](https://github.com/GeorgiaTech-DDI/makerspace_iot/blob/main/Spring23_IoT/iot_box_dynamo_db.py). We included all of the acceleration data, as well as another attribute that states how long the machine has been running (denoted as machine_time). 

## API Gateway
The API gateway is also a simple application. I followed the following tutorial to produce the main API gateway function (shoutout to Chido for the link) the tutorial can be found [here](https://www.youtube.com/watch?v=snDW-5n01ak). A main key point is that you will have to create layers for the lambda function to work. The link to the files I used can be found [here](https://github.com/GeorgiaTech-DDI/makerspace_iot/blob/main/Spring23_IoT/aws_api_gateway_layer_flask-7869781d-8e5c-4c09-9d38-f3bc2138f84e.zip). For the API gateway, I created an ANY method for the basic API call, and a _/{proxy+}_ method with an ANY method attached as well. The link to the lambda function used is [here](https://github.com/GeorgiaTech-DDI/makerspace_iot/blob/main/Spring23_IoT/iotBoxDynamoDBAPI.py). 

Note: a sample call to the API may look like the following: https://tfoqg3fqx0.execute-api.us-east-1.amazonaws.com/dev/getByAssetID?limit=10&asset=IoT-1


Note: ignore if the link above does not work, as the link changes each time you deploy the api, simply review the format to see what a call typically looks like. 

## API Functions

### /all
Will return 200 values from the table, good for testing overall functionality of API.


Example call: https://tfoqg3fqx0.execute-api.us-east-1.amazonaws.com/dev/all

### /getByAssetID
Requires:
* limit
* asset

limit: limits how many items are in the query
asset: the asset name you are looking for in the database

Example call: https://tfoqg3fqx0.execute-api.us-east-1.amazonaws.com/dev/getByAssetID?limit=10&asset=Metal_Room_Horizontal_Band_Saw_1


### /getByDate
Requires:
* asset
* date_min
* date_max
* limit

date_min: lower date on range
date_max: upper date on range (MUST BE GREATER THAN date_min)

Example call: https://tfoqg3fqx0.execute-api.us-east-1.amazonaws.com/dev/getByDate?date_max=2024-11-08&date_min=2024-01-01&limit=10&asset=Metal_Room_Horizontal_Band_Saw_1


**Fall 2024 Note:** While I was trying to get the API up and running again, I was experiencing a lot of timeout issues within the API. When I tried debugging the lambda function and placed print statements in each function, the API suddenly worked. I'm not too sure why this worked, but it solved the timeout issues, so it might be the solution. 






