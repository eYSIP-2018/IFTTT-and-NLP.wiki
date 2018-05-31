Any user willing to use Google Assistant for iot-platform should be first authenticated as a user on iot-platform. Google assistant allows this through a process called "account linking". Account linking happens through OAuth2 authentication flow between google assistant and iot-platform's server.
## Methods of OAuth2 authentication:
* **Authorisation code flow:** Authorisation code flow uses two side token flow system to authenticate user. This type of flow is considered to be more secure than the next one as user token can be easily revoked.
* **Implicit flow:** Implicit flow uses single server side token system to allow user access to the service. This method is used due to its greater correspondence with existing unique user token generation system of iot-platform.

## How does it work ?
1. User starts iot-platform app on google assistant
2. If user is already authenticated before she/he can directly use iot-platform through Google Assistant
3. If not, a prompt showing login link of iot-platform is showed by google assistant
4. User visits the link, which open login page of iot-platform in popup and logs in there.
5. After successful login iot-platform redirects user to Google's redirect URL with unique user token.
6. And user starts using iot-platform through Google Assistant