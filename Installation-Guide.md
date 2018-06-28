### Setting up the Assistant (DialogFlow) & Webhook
1. Create account on [DialogFlow](https://dialogflow.com/) platform & create new **Agent** with default settings.
2. Go to the "agent settings" -> "Export and Import" and use "Restore from zip" and choose the zip file `/dialogFlowAssistant/agent.zip`
3. Go to "ML settings tab" and make sure that "Match Mode" is set to "ML Only", if not change it so.
4. Create account on [Google Cloud Platform](https://cloud.google.com/) and Go to "Cloud Functions" (You may create new google project or use the same one with which your DialogFlow agent is linked)
5. Create new function with code from `/eYantraWebhook/index.js`
6. Fill up the "Project" & "Server" details in "fulfillment" JSON in code with your corresponding details of Google Project of DialogFlow agent & iot-platform server respectively.
7. Get the "access URL" of Cloud function and update it in DialogFlow's fulfillment section.

**Note:** make sure to complete the billing process of Cloud functions in order to allow the function to access outbound requests.

You can also use any other cloud functions alternative instead of Google cloud functions like AWS Lambda, etc. if you wish to do so.

***
