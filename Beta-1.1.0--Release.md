# AdonAI Insights- API Releases: 
 
![](https://github.com/Datawhispercouk/AdonAi-insights-pub/blob/main/assets/adonai_logo.png)

## `Beta 1.1.0`  Release Notes  - 
![Maitained](https://img.shields.io/badge/Maintained%3F-yes-green.svg)  
### Description:
This release has changes only on the semantic changes and a new endpoint  for getting chat history. 

The staging port for the new release is  `8800`. This is a staging port for testing. After the testing period is over, the release would be deployed on the production port. Get your host-ip from Adonai Team!

### Change in Endpoints:  

| Request Type | Endpoints                                   | Description                                       |
|--------------|---------------------------------------------|---------------------------------------------------|
| POST         | `sessionservice/session`                    | Create session, was `sessionservice/create-session`|
| GET          | `sessionservice/sessions`                   | List all sessions, was `sessionservice/get-all-sessions`|
| GET          | `clientservice/users`                       | Get list of users, was `clientservice/userlist`|
| GET          | `sessionservice/session/{session_id}`       | Get chat history for the specified session_id       |




## `Beta 1.1.0` Release Notes  - 
![Maitained](https://img.shields.io/badge/Maintained%3F-no-red.svg)  
### Description:
The first release contains a couple of APIs to use Adonai services to chat using AI. The endpoints are as below:

The port for the production deployment is  `8900`. Get your host-ip from Adonai Team!


| sr.no | Request Type | Endpoints                   | Description                                                |
|-------|--------------|-----------------------------|------------------------------------------------------------|
| 1     | POST         | `/user/register`            | Create a new user                                          |
| 2     | POST         | `/user/login`               | Login using username and password. Generates access and refresh tokens |
| 3     | POST         | `/machine/register`         | Register a machine (requires authentication with user token) |
| 4     | POST         | `/machine/token`            | Generates Access and Refresh Token for machine access (requires username, password, and api-key) |
| 5     | POST         | `/machine/register`         | Use Refresh token to refresh access token                  |
| 6     | POST         | `/session/create-session`   | Returns a session_id to be used for chatting               |
| 7     | GET          | `/session/get-all-sessions` | Get a list of all sessions for the logged-in user          |
| 8     | GET          | `/chatbot/{session_id}`     | Chat using the session_id generated. Send query as described in the Postman collection |
| 9     | GET          | `/clientservice/userlist`  | Returns a list of users for the organization associated with the logged in user |
