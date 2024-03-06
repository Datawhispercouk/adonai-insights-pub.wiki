# AdonAI Insights- API Releases: 
 
![](https://github.com/Datawhispercouk/AdonAi-insights-pub/blob/main/assets/adonai_logo.png)

## `Beta 1.1.0`  Release Notes  - 
![Maitained](https://img.shields.io/badge/Maintained%3F-yes-green.svg)  
### Description:
This release has changes only on the semantic 
### Change in Endpoints:  

|  | Endpoints                                   | Description                                       |
|-------|---------------------------------------------|---------------------------------------------------|
| 1     | `sessionservice/session` POST               | Create session                                    |
| 2     | `sessionservice/sessions` GET               | List all sessions                                 |
| 3     | `sessionservice/session/{session_id}` GET   | Get chat history for the specified session_id     |


## `Beta 1.1.0` Release Notes  - 
![Maitained](https://img.shields.io/badge/Maintained%3F-no-red.svg)  
### Description:
The first release contains a couple of APIs to use Adonai services to chat using AI. The endpoints are as below:

|  | Endpoints                   | Description                                                |
|-------|-----------------------------|------------------------------------------------------------|
| 1     | `/user/register`            | Create a new user                                          |
| 2     | `/user/login`               | Login using username and password. Generates access and refresh tokens |
| 3     | `/machine/register`         | Register a machine (requires authentication with user token) |
| 4     | `/machine/token`            | Generates Access and Refresh Token for machine access (requires username, password, and api-key) |
| 5     | `/machine/register`         | Use Refresh token to refresh access token                  |
| 6     | `/session/create-session`   | Returns a session_id to be used for chatting               |
| 7     | `/session/get-all-sessions` | Get a list of all sessions for the logged-in user          |
| 8     | `/chatbot/{session_id}`     | Chat using the session_id generated. Send query as described in the Postman collection |

