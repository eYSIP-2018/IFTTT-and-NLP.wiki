### Setup IOT-Platform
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
9. Finally replace the _Project ID_ at `line 90` in `/iot-platform/server/src/main/java/org/kyantra/resources/HomeResource.java` with the _Project ID_ of your DialogFlow agent.