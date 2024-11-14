## API Gateway Access

**Summary:** In the Spring 2024 semester, we have created an API Gateway hosted on AWS that has the capability to store the information that is taken from the IoT box. The information gets sent to a DyanmoDB table from IoT Core, which is then queried when the API gateway is called. 

## DynamoDB Table
The table created is fairly simple. We simply created a DynamoDB table using AWS and set the partition key to 'assetID' and the sort key to 'time_stamp' (Note: the word 'timestamp' is a keyword, and you cannot be used to query a database when it is an attribute). Using time_stamp as the sort key allows for easy queries on large amounts of data which helps when large amounts of data are in the database. We then stored all of the data into the table using a python lambda function found [here](https://github.com/GeorgiaTech-DDI/makerspace_iot/blob/main/Spring23_IoT/iot_box_dynamo_db.py). We included all of the acceleration data, as well as another attribute that states how long the machine has been running (denoted as machine_time). 

## API Gateway
The API gateway is also a simple application. I followed the following tutorial to produce the main API gateway function (shoutout to Chido for the link) the tutorial can be found [here](https://www.youtube.com/watch?v=snDW-5n01ak). A main key point is that you will have to create layers for the lambda function to work. The link to the files I used can be found [here](https://github.com/GeorgiaTech-DDI/makerspace_iot/blob/main/Spring23_IoT/aws_api_gateway_layer_flask-7869781d-8e5c-4c09-9d38-f3bc2138f84e.zip). For the API gateway, I created an ANY method for the basic API call, and a _/{proxy+}_ method with an ANY method attached as well. The link to the lambda function used is [here](https://github.com/GeorgiaTech-DDI/makerspace_iot/blob/main/Spring23_IoT/iotBoxDynamoDBAPI.py). 

Note: a sample call to the API may look like the following: https://tfoqg3fqx0.execute-api.us-east-1.amazonaws.com/dev/getByAssetID?limit=10&asset=IoT-1


Note: ignore if the link above does not work, as the link changes each time you deploy the api, simply review the format to see what a call typically looks like. 

There are 3 functions within the API users can call. They are discussed below. The format for all of them are similar, and as the link changes or function names change ensure that the format remains the same. The format should be:

[API LINK].com/dev/[FUNCTION_NAME]?[parameter]=[parameter_value]&[parameter]=[parameter_value]


## API Functions

### /getAllDataByAsset
Requires:
* Asset ID

Returns every data point that belongs to a certain asset within the DynamoDB table. Simply put the needed asset as the parameter within the API call.  


Example call: https://tfoqg3fqx0.execute-api.us-east-1.amazonaws.com/dev/getAllDataByAsset?asset=IoT-2

### /getDataByDateWithLimit
Requires:
* limit
* asset
* date_min
* date_max

limit: limits how many items are in the query

asset: the asset name you are looking for in the database

date_min: lower date on range

date_max: upper date on range (MUST BE GREATER THAN date_min)


This function returns all data from the DB for a certain asset, but this includes a date range as well as a limit to how many items are returned. 


Example call: https://tfoqg3fqx0.execute-api.us-east-1.amazonaws.com/dev/getAllDataByDate?asset=IoT-2&date_max=2024-11-20&date_min=2024-11-01&limit=10


### /getAllDataByDate
Requires:
* asset
* date_min
* date_max

asset: the asset name you are looking for in the database

date_min: lower date on range

date_max: upper date on range (MUST BE GREATER THAN date_min)

This function returns EVERY data point that is between the min and max date for a given asset. There is no limit so it returns every data point between the two values. 

Example call: https://tfoqg3fqx0.execute-api.us-east-1.amazonaws.com/dev/getAllDataByDate?asset=IoT-2&date_max=2024-11-20&date_min=2024-11-01



**Fall 2024 Note:** While I was trying to get the API up and running again, I was experiencing a lot of timeout issues within the API. When I tried debugging the lambda function and placed print statements in each function, the API suddenly worked. I'm not too sure why this worked, but it solved the timeout issues, so it might be the solution. 






