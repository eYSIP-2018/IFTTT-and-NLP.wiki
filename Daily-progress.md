#### 22nd May, 2018
* Allotment of projects
* Meetings with mentors
* Importance and Goals are decided
* Creating new [AWS](https://aws.amazon.com) account
* Installing and Setting up environment for [iot-platform](https://github.com/manjrekarom/iot-platform)

#### 23rd May, 2018
* Understanding existing backend code of iot-platform.
* Getting to know about `REST API` calls
* Exploring and reading about chatbots is started

#### 24th May, 2018
* Meeting with mentors and understanding project flow 👍 
* Introduction to [Dialogflow](https://dialogflow.com) and [Rasa NLU](http://rasa.com/)
* Creating basic Dialogflow agent with single intent
* Points to choose DialogFlow over Rasa NLU are figured out. ([Check out](https://github.com/eYSIP-2018/IFTTT-and-NLP/wiki/DialogFlow-vs-RasaNLU))
* Fulfillment of DialogFlow using `web-hook` is studied

#### 25th May, 2018 
* Implementation of web-hook in [AWS Lambda](https://aws.amazon.com/lambda/) in JS
* Challenge : Implementing web-hook with outbound internet access for calling iot-platform apis
* Approaches : 
  1. web-hook in iot-platform using `Java Jersey-endpoint`.
  2. Using [Google Cloud Functions](https://cloud.google.com/functions/) over `AWS lambda`
* Implemented web-hook in Google Cloud Function in JS

#### 26th May, 2018
* Understanding the need of [OAuth2](https://developers.google.com/identity/protocols/OAuth2) for account linking in chatbot
* Implemented OAuth2 implicit authentication for Google Assistant by creating Java Jersey-endpoint ([Check out](https://github.com/eYSIP-2018/IFTTT-and-NLP/wiki/OAuth2-implicit-authentication-for-Google-Assistant))
* Challenge : Stuck at implementing authentication in web-chatbot
* Approaches :  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Without using Dialogflow's web integration, understanding the need of creating custom chatbot using [Detect Intent API](https://dialogflow.com/docs/sdks#detect_intent_and_agent_api)
* Learning Detect Intent API of DialogFlow
* Used Detect Intent API for custom chatbot using Java with google's service account setup

#### 28th May, 2018
* Studied DialogFlow's intents, entities, contexts and follow-up dialogues thoroughly along with proper flow of intent calls using contexts
* Created intents for unit and thing API calls

#### 29th May, 2018
* Challenge : Stuck at connecting `ESP8266 DHT` sensor to AWS-IOT through iot-platform
* Approaches :  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Changing the AWS region to ap-southeast-1 and creating mos-default policy at aws end solved the issues.
* contributed answer to _stackoverflow_ community about [how-to-implement-login-in-dialogflow-chatbot](https://stackoverflow.com/questions/49111526/how-to-implement-login-in-dialogflow-chatbot/50592087#50592087)
* created intents for cron and pubsub API calls

#### 30th May, 2018
* Agent training with more training phrases
* Web GUI of chatbot for iot-platform
* started working on fulfillment part

#### 31st May, 2018
* Challenge : Very low and dramatically changing accuracy of chatbot
* Approaches :  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Rebuilt almost whole DialogFlow agent with entity based learning mechanism.

#### 1st June, 2018
* Started working on fulfillment using webhook in `nodeJS` on Google Cloud Functions.

#### 3rd June, 2018
* Completed webhook part for deleting of things, units and users as well as getting their information by name.

#### 4th June, 2018
* Started working on First progress presentation.

#### 5th June, 2018
* Completed webhook part for `publish-subscribe` APIs.

#### 6th June, 2018
* Completed webhook part for setting, getting and removing parameter values using contexts.

#### 7th June, 2018
* First Progress Presentation.

#### 8th June, 2018
* Completed webhook part for creating, and updating things, units, devices and users.

#### 9th June, 2018
* Debugging and correcting DialogFlow webhook and adding more API endpoints.

#### 11th June, 2018
* Started looking for `JS libraries` to convert natural Cron phrases to Cron expressions.
* Working on integrating the assistant into web interface of iot-platform.

#### 12th June, 2018
* Started learning about Blockly and it's alternatives.
* Understanding iot-platform's rules and crons.
* Started working on Dynamic Entities using Database triggers in iot-platform.

#### 13th June, 2018
* Completed the web assistant with the use of "Detect Intent API"
* Understanding Blockly code generators.

#### 14th June, 2018
* Done with Dynamic Entities for Units, things, and devices.
* Challenge: Unavailability of good JS library to convert English phrases to Cron expressions!
* Approaches :  
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;After looking at all the available libraries we decided to build
our own JavaScript Library `(natural-cron.js)`
* Designing the `PushDown Automata for natural-cron.js` and starting to implement it in JS.

#### 15th June, 2018
* Working on natural-cron.js library

#### 16th June, 2018
* Working on natural-cron.js to allow it to work on different examples of phrases.

#### 18th June, 2018
* Integrating "Web Speech API" into web assistant
* Creating blocks for IFTTT `if-condition`

#### 19th June, 2018
* Worked on code generators to convert IF `blocks` into `JSON` String
* Added crons and attributes to webhook.

#### 20th June, 2018
* Started working on Then blocks using blockly
* Testing and debugging of Assistant

#### 21st June, 2018
* Preparing "Progress Presentation II" slides in Latex and testing Assistant with ESP-DHT.

#### 22nd June, 2018
* Progress Presentation II with Demo

#### 23rd June, 2018
* Added confirmation dialog to assistant.
* Completed blocks and generators for Then block
* Started working on Cron blocks
* Added attributes to webhook

#### 25th June, 2018
* Completed Blocks and generators of IFTTT
* Understanding `Rule` formats for AWS IOT
* Integrated Blockly GUI with iot-platform

#### 26th June, 2018
* Implemented Dynamic dropdowns into blocks with proper validations
* Understanding Save & Restore of blocks & working of `VueJS`
* Started working on Save & Restore of blocks using `XML`

#### 27th June, 2018
* Worked on Save & Restore of Blockly Blocks
* Completed Integration of Blockly Workspaces with iot-platform

#### 28th June, 2018
* Completed Save & Restore of Blockly
* Tested working of Blockly for IFTTT
* Started working on GitHub documentation as well as Code documentation
* Understanding Multi-language Agents in DialogFlow

#### 29th June, 2018
* Changed the logic of saving & restore of Blockly
* For saving `XML` to dB `LOB` field is added to bean
* Then block's `XML` is not needed to save in dB so it is removed because it cannot be changed after created.

#### 1st July, 2018
* getJson for restoring blocks from XML is changed
* `JSON` to `JS` condition of AWS code is added

#### 2nd July, 2018
* pub-sub logic of fullfillment is changed because complexity is `O(n^3)` result as timeout, so new endpoint is added.
* EntityHandler changes 

#### 3rd July, 2018
* delete-it as per `context` is added of previous query object like thing/device/unit/cron/attribute
* duplication of object is handled in get-name intent, like two thing/device/unit/cron/attribute with same name only displays list further action `show-details` is added in action.

#### 4th July, 2018
* attribute fullfillment code is added and working
* `CRUD` for attribute is tested with context
* device-list format is changed with addition of attributes name with their actuation status.
* testing all intents with `CRUD` queries + pubsub queries.

#### 5th July, 2018
* minor report changes 
* poster created

#### 6th July, 2018
* report is created
* all documentation work is pushed in github repo