# IoT Box - Cloud

This is the overall software functionality and how we setup our IoT box. The services included are **Node_Red**, **IoT Core**, **DynamoDB**, **MySQL**, and many others.

***

## [Node Red 🌶](https://github.com/GeorgiaTech-DDI/makerspace_iot/wiki/Node-RED-Software)
Node Red is used to send data to AWS.


## [IoT Core 🐉](https://github.com/GeorgiaTech-DDI/makerspace_iot/wiki/IoT-Core-Software)
IoT Core is the key part of AWS we will be using. IoT core acts as a bridge to other AWS Applications like DynamoDB, or RDS.


## [Lambda Functions 🐅](https://github.com/GeorgiaTech-DDI/makerspace_iot/wiki/Lambda-Functions-Software)
Lambda functions allow you to give instructions to the data you want to manipulate.

## [Dynamo DB 🦕](https://github.com/GeorgiaTech-DDI/makerspace_iot/wiki/DynamoDB-Software)
Dynamo DB is an AWS app that allows you to get data in a data table and download it as a csv file.

## [RDS 🐠](https://github.com/GeorgiaTech-DDI/makerspace_iot/wiki/RDS-Software)
RDS uses MYSQL to create databases to store data.

## [Grafana 🥭](https://github.com/GeorgiaTech-DDI/makerspace_iot/wiki/Grafana-Software)
Grafana is used to create graphs based on data in an RDS

## [Spring 2024 Cloud API☔️](https://github.com/GeorgiaTech-DDI/makerspace_iot/wiki/Cloud-API-%F0%9F%AA%81)
In the Spring 2024 semester, we have created a cloud API that is used to query the data generated from the IOT box. 

## [How to Access API Gateway🍇](https://github.com/GeorgiaTech-DDI/makerspace_iot/wiki/How-to-Access-API-Gateway)
How to access the API gateway and access the data in the db