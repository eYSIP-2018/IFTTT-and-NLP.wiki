### Setting up the Assistant (DialogFlow) & Webhook
1. Create account on [DialogFlow](https://dialogflow.com/) platform & create new **Agent** with default settings.
2. Go to the "agent settings" -> "Export and Import" and use "Restore from zip" and choose the zip file `/dialogFlowAssistant/agent.zip`
3. Go to "ML settings tab" and make sure that "Match Mode" is set to "ML Only", if not change it so.
4. Integrate DialogFlow agent with Google Assistant (and other platforms if you wish) in "Integrations" section.
5. Create account on [Google Cloud Platform](https://cloud.google.com/) and Go to "Cloud Functions" (You may create new google project or use the same one with which your DialogFlow agent is linked)
6. Create new function with code from `/eYantraWebhook/index.js`
    
    Note: for development purpose, one can use [Google cloud functions emulator](https://github.com/GoogleCloudPlatform/cloud-functions-emulator) along with localhost tunnelling applications like [Pagekite](https://pagekite.net/) or [ngrok](https://ngrok.com/). Just complete the setup of the Emulator and go to ```/eYantraWebhook/``` & run the following commands:
    ```
    _> functions start
    _> functions deploy eYantraWebhook --trigger-http
    
    (to read the logs)
    _> functions logs read
    ```
7. Fill up the "Project" & "Server" details in "fulfillment" JSON in code with your corresponding details of Google Project of DialogFlow agent & iot-platform server respectively.
8. Get the "access URL" of Cloud function and update it in DialogFlow's fulfillment section.
9. Go to Google Project page of your DialogFlow agent and create new "Application Credential Key" JSON file and save it somewhere safe in your PC where the server of iot-platform will be hosted.
10. Add "GOOGLE_APPLICATION_CREDENTIALS" in environment variables with path to that JSON key file. Check out [here](https://cloud.google.com/docs/authentication/production) for detailed procedure.

**Note:** make sure to complete the billing process of Cloud functions in order to allow the function to access outbound requests.

You can also use any other cloud functions alternative instead of Google cloud functions like AWS Lambda, etc. if you wish to do so.

***

### Setting up the IOT-Platform
1. Install Java JDK 8, MySQL and Gradle locally and set MySQL username and password to root/root
2. Create db named "iot"
3. Go to `/iot-platform/` directory and type "gradle server:fatJar". This generates a .jar inside "./server/build/libs/" file which will create the server on your machine when executed.
4. Run the server with command "sudo java -jar ./server/build/libs/&lt;name-of-jar-file&gt;" 
5. In your browser, visit the url "127.0.0.1:8002/install". This will add required tables, and seed data to your iot database 
6. Visit url "127.0.0.1:8002/login" and login with "admin@e-yantra.org" and "1234567" as password
7. In the table "configset" in the database, add following keys and their respective values:

    - `awsKey` (AWS Key of your AWS account)
    - `awsSecret` (AWS Secret key of your AWS account)
    - `endpoint` (IOT endpoint unique to your AWS account)    
    - `IoTRoleARN` (Role that grants IOT access to DynamoDB and other services, requires additional settings)
    - `lambdaCronArn` (ARN of the lambda function that manages cron, requires additional settings)
    - `lambdaNotificationArn` (ARN of the lambda function that manages SNS notification settings)
    - `lambdaActuatorArn` (ARN of the lambda function that manages Actuator actions on AWS)

   (Have look at "Additional AWS Setup" section below for more details on ARNs.)

8. Change the CERT_ROOT under StringConstants class to point to the directory where you want to store thing certificates

***

### Additional AWS Setup
**Note: You must be an admin IAM user for writing roles and pushing it to AWS.** 

For writing rules on the platform you need to do additional setup on AWS.
1. For creating rules that interact with other services such as SNS, DynamoDB, AWS IoT & AWS Lambda. This is required for writing rules for storing data in DynamoDB, sending notifications with SNS, invoking lambda functions, actuators to AWS IoT etc.
    1. Create an IAM role for AWS IoT. A role grants a service like IoT, the right to access other services.
    2. Give permissions to the roles by attaching policies (AWS IoTFullAccess policy, SNS Full Access policy, DynamoDB policy).
    3. Put the ARN of this role into configset table as `IoTRoleARN`.
2. Create three DynamoDB tables to hold corresponding data
    1. *NotificationDetail*
          - primaryPartitionKey: ruleName (String)
    2. *ThingDB*
          - primarySortKey: timestamp (Number)
    3. *actuatorStates*
          - primarySortKey: ruleName (String)
3. For creating CRON rules
    1. Create a [Lambda function](https://github.com/eYSIP-2018/IFTTT-and-NLP/tree/master/LambdaFunctions/lambda-cron) and put it's ARN into configset as a value to the key `lambdaCronArn`.
    2. Assign it a role with policies that give it access to AWS IoT, DynamoDB and SNS.
4. For using notification service
    1. Create a [Lambda function](https://github.com/eYSIP-2018/IFTTT-and-NLP/tree/master/LambdaFunctions/lambda-notification) and put it's ARN into configset as a value to the key `lambdaNotificationArn`.
    2. Assign it a role with policies that give it access to AWS IoT, DynamoDB and SNS.
5. For using actuators
    1. Create a [Lambda function](https://github.com/eYSIP-2018/IFTTT-and-NLP/tree/master/LambdaFunctions/lambda-actuator) and put it's ARN into configset as a value to the key `lambdaActuatorArn`.
    2. Assign it a role with policies that give it access to AWS IoT, DynamoDB and SNS.
