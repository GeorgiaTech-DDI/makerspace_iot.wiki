# Lambda Functions

**Introduction:** Lambda functions will be used to place the information into an RDS. 

The following will show you the lambda function we created to get the information into an RDS.

1. Create a name for your function and select **Python 3.9** for your runtime.
2. Keep architecture on x86_64
3. Create the lambda function. 

The following link is where we got most of our information from: https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/rds-lambda-tutorial.html

Follow the tutorial for the majority of setting up the connection of Lambda to RDS. The code is going to be a little different from the tutorial, as we had to adapt ours to fit our needs. 

Here is the code we used to get three data points from the sensors: adjust them to your needs. 

[Link to Python Code](https://github.com/GeorgiaTech-DDI/makerspace_iot/blob/main/Spring23_IoT/LambdaFunction.py)

Follow the tutorial to establish a connection between Lambda and RDS.

**Additional Note:** If you are having trouble getting the information from IoT Core to lambda, it may be because Lambda does not have permission. The following tutorial should help out in that aspect: https://docs.aws.amazon.com/lambda/latest/dg/services-iot.html
    
 