### Setup account linking in Google Assistant
1. In the DialogFlow console, goto _Integrations_ and select _Google Assistant_
2. In the popup, **check** the "Sign in required" checkbox for _Explicit Invocation_
3. Click on "Manage Assistant App" to open google actions page
4. Select _account linking_ from the Advanced options in the bottom left corner
5. Select "Only allow account creation on my website"
6. Choose "OAuth" & "Implicit" in _Linking type_
7. Enter any particular String in _Client ID_ box (this can be anything)
(It can be used to check on the server side that the request coming from google for account linking is actually coming from google)
8. Enter `<eyantra-iot-server-url>/oauth` in _Authorisation URL_ box
(This requires `https` enabled url, make sure your eYantra server is hosted with `https`)
9. Leave the _Client configuration_ empty
10. Put working pair of `<username>` & `<password>` in _Testing instructions_ part
(This will be used by google review team. Don't provide real user account, a trial working account with no rights will be fine)