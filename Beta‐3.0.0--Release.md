
# Smart Insights- API Release Beta-3.0.0

# What's new? 🔥  
The release notes for Datawhisper SmartInsights Beta-3.0.0 highlight several key updates, including the introduction of GuardianShield for policy compliance, enhancements to Virtual Data Sources (VDS), the addition of voice input features, and infrastructure scalability improvements. There are also changes to user types, chat APIs, and session management, emphasizing improved security and performance. The new release also includes modified API response structures to better support future updates.



# Features
## Guardianshield  :rotating_light: : 
This is a new and important feature through which you can keep your chats compliant with your business policies, state laws,etc. It works in real time to make sure the conversations by both `user` and the `chatbot` don't violate certain rules. We have implemented it in  form of `input_pipelines` and `output_pipelines`. Each pipeline is a customisable set of policies that you implement over chat.  `input_pipelines`  are policies that check the human input for any kind of violation and `output_pipelines` check if the AI chatbot violates any of the policies attached on `output_pipelines`. 

Upon Violation, the guardian shield responds in a few different ways.  

For `input_pipelines` the responses are :  
a. `Block`    : Completely block the input from the user to the chatbot without giving the user any explaination of how to improve the input. These could be used in case of forbidden topics that are strictly no-no.
b. `Block and Suggest` : This response blocks the input from going into the chatbot but also suggests the user what can be changed in the response in order for the validation to pass.  


For `ouput_pipelines` the responses are :  
a.  `Override and Inform`  : The response for the AI is overriden with the response that is compliant with your policies.  

This can go overhead but we will have examples up ahead!  Or better just test it out! 

The policies that we support are: 

1. Forbidden Topic : You can specify what topics and phrases you dont want in the conversations.We have created a template that allows you to define these rules.
2. Regulatory: These are documents that you can add and the guardianshield will automatically detect whether any of the policies were violated.
3. Business Rule : These are internal policies that your business has in place. For eg: if a user asks for a specific data. You need to use our template document to define these rules.
4. Competitor Rule : You can use this policy to mention about any entities you would not like the conversation to be about.  

You can edit each policy by going to `Company Settings` > `Safe A.I`. It lists all the policies available for use. You can change the VDS associated to each policy here. 

You can take a bunch of policies and create  a   `input_pipeline`    or a `output_pipeline` . You are free to create multiple pipelines! Pipelines are attached to VDS(s)  .  You can create these pipelines using our Web UI!

To create pipelines using existing policy Go to  `Company Settings` > `Input pipelines`    to create `Input pipelines`   and to create `output pipelines`  go to  `Company Settings` > `Output pipelines`. 

You have few options like `Name`, `Execution` , `Polcies` and `Response`.   

`Name` : Name of the pipeline, you could use any pipeline name 
`Execution` : Parallel or Sequential, Currently we support only sequential which means each policy is executed sequentially 
`Policy` : Select which policies this pipeline should contain. The sequence of policy selected is the sequence in which the policies are executed 
`Response` : It determines the response for failed validation.   


To assign these created Pipelines,  Go to  `Data Sources`  > `VDS Management`  > `Select input Icon for VDS you want to apply input pipeline and same for output pipeline with output icon`

You can assign the `input_pipeline` and `output_pipeline` accordingly. Keep in mind that the pipelines affect the already created sessions as well. So any new messages in the older sessions that were created with the same `vds_id`  when pipelines didnt exist will block using the pipelines in the `new messages/chat`.   It will not validate any of the older messages since it works in real time. 

You can assign these pipelines using `edit VDS API` as well which would be described later!  

Below is a GIF showing the overall process of creating a safeguard > creating a pipeline > assigning to a VDS 

![guardian_shield_gif](https://dwassets.blob.core.windows.net/assets/release_notes_media/Create%20safeguard%20pipeline%20%20guardian%20shield.gif)

In the GIF, first the company policies were created. You can create policy out of the policies that DataWhisper offers. Then you also assign a VDS which contains the documents that the policy will use to assess the content. Then pipelines are created and then assigned. 

You can reach out to us for any assistance regarding usage of Guardianshield. 



## VDS Mods
We listened to feedback and we have added few new features under VDS.  
1. `VDS Prompt`  : We have added the possibility to add a specific `system_prompt` to a specific VDS which will be used on the chat. Earlier the `system_prompt` was static.  `system_prompt` allows you to define how the chatbot should process information and how it should respond.  It greatly increases your ability to fine tune prompts for specific use cases. 
2. `VDS Name`  : Created a random VDS  `test_vds_123` and now it has become important? Yes you can rename it now. 

Both these options are available under   `Data Sources`  > `VDS Management`  >  `VDS You want to edit`  > `Edit Icon`. 

You can refer the GIF below: 

![VDS Mods Gif](https://dwassets.blob.core.windows.net/assets/release_notes_media/VDS%20Mods.gif)

You can edit these using API too. API definitions later!

## Voice Input 
Conversational Chat assistant is available now, it allows you to ask questions and the bot will respond in the voice feedback. Also the same response would be visible in the chatwindow in the background.  The Voice Input is still in experimental stages and we are open to feedback! 

To try out voice feature, click the Voice button on left of the send button on the chat screen. It starts the voice assistant. 

![Voice Assistant tutorial](https://dwassets.blob.core.windows.net/assets/release_notes_media/Voice%20assistant.gif)


To disable voice input for all the users in the organisation, Customer Admins can go to `Company Settings` > `Voice feature`. This toggle enables/disables voice feature for all the users. This feature is available **only** via the UI at the moment. 

![voice enable disable tutorial gif](https://dwassets.blob.core.windows.net/assets/release_notes_media/voice%20enable.gif)


We will be rolling out the code snippets for Widget as well!

## Scalable Infrastructure 

We have added scale in and scale out capabilities to better address the growing user base. We are continously working on infrastructure to ensure best experience for you! Also we have adopted a distributed Vector Database which means your embeddings are much more faster and reliable!

##  Widget 
The widget has the following changes: 
1.  Use of Voice
2. Customization Options: Implement the ability for customers to modify the background text of the widget.
3. Updated Disclaimer Text: Update the bottom text of the widget to: “Powered by DataWhisper®. DataWhisper can make mistakes. Please double-check responses.”
4. Login Support: The widget must support both machine login and user login, ensuring that merchants use machine login and partners use user login.
5. Analytics Channel Control: Implement a feature to temporarily disable the analytics channel within the widget. Users should be able to specify which agents/channels are allowed when calling the widget.



# Changes 

## 1. User types

Users have a new attribute `UserType` which can have the values `internal`, `external` and `machine`. This differentiation has been done to better match with the needs of the businesses such that: 

a. `internal` users are those who can login to the platform directly 
b. `external` users are those who login to the platform but through other means like widget, app,etc. 
c. `machine` users are machines who sit on a specific device. The users who interact with it don't `login` to that device. Eg : Terminal machines,etc. 

We will be coming in with more customisations which allow you to better play around with these usertypes with respect to access and functionality. 

From this release it also implies that the `machine` users won't be able to the platform UI. They can only use it via the API Key.

This `IsHuman` flag is discontinued and UserType will be used for all purposes of user creation and listing users. For eg: 

1. `/user/register` Json input body is now as follows: 
```json
{
    "FullName": "User Full Name",
    "UserName": "someusername",
    "Password": "password123",
    "EmailAddress": "user@test.com",
    "DivisionID": 2,
    "UserType" : "machine",             // this could be internal, external or machine
    "RoleID": 2
}
``` 

2. `/clientservice/users?user_type=?&full_name=?&division_id=?&username=?`

This API also uses `user_type` as query param instead of `is_human`. Also you have better filters now for searching among users like: Fullname, UserType, Username and Division! See the GIF below: 

![UserFilter Platform GIF](https://dwassets.blob.core.windows.net/assets/release_notes_media/User%20Filters.gif)


## 2.  Chat Changes 

This is probably the most important part of the release note if you are using our APIs.  We have worked on a new chat design which makes it much more scalable in terms of storage and retrieval. The new design allows you to have life long chats using our APIs.  The new design doesnt affect your experience on the platform.

This also means that earlier sessions `would not be supported` in this release. For reference or compliance purposes we could provide you session chat history for your organisation on request basis!  The new release will not store any of the older chat sessions.  

On API basis chat changes are:

### a.  `/chatservice/chatbot-rag`
This API response body has changed to align with our future changes that will be coming in. 

The *older* response body was: 
```json
{
  "result": {
    "question": "string",
    "chat_history": [], 
    "metadata": [
      {
        "embedding_status": "string",
        "merchant_id": "string",
        "page": 0,
        "source": "string"
      }
    ],
    "query": "string",
    "contexts": "string",
    "text": "string"
  }
}
```

The `new` response body is : 

```json
    "status": "200",
    "result": {
        "question": "string",
        "content": "string",                      # This is the response of the chat
        "metadata": {
            "references": [
                {
                    "embedding_status": "string",
                    "file_id": "string",
                    "page": 0,
                    "source": "string"
                }
            ],
            "safeguard": {                      # This is the keywhich contains safeguard information
                "input_validation": [
                    {
                        "policy": "string",
                        "validation_passed": true
                    }
                ],
                "output_validation": [                                  
                    {
                        "policy": "string",
                        "validation_passed": true
                    }
                ]
            },
            "content": "string"
        },
        "channel": "string",
        "author": "string",
        "timestamp": "string"
    }
}

```

If you observe there are a couple of changes like there is no chathistory being returned on each call as well as the key in which response is returned has changed.  Also safeguard information is returned as well which shows which policies have been violated

### b.  `/sessionservice/session/{session_id}`   

This API returns the information for a session which also contained the chat history as well. Earlier chat history used to contain list of `interactions` where each interaction had `user` and `human` messages. Now each message whether be it from Human or AI is a seperate object and each message has a `message_id`. The responses are below: 

**Old Response:** 
```json
{
  "status": "200",
  "message": "Session retrieved successfully",
  "chat_history": [
    {
      "user": "string",
      "ai": "string",
      "metadata": [
        {
          "embedding_status": "string",
          "merchant_id": "string",
          "page": 0,  // Data type: number
          "source": "string"
        }
      ],
      "timestamp": "string"
    }
  ]
}

```
**New Response**

```json
{
  "status": "200",
  "message": "Session retrieved successfully",
  "chat_history": [
    {
      "Timestamp": "string",
      "author": "string",     # would be AI or human
      "content": "string",    # the actual content
      "channel": "string",
      "metadata": {
        "references": [
          {
            "embedding_status": "string",
            "file_id": "string",
            "page": 0,
            "source": "string"
          }
        ],
        "safeguard": {
          "input_validation": [
            {
              "policy": "string",
              "validation_passed": true
            }
          ],
          "output_validation": [
            {
              "policy": "string",
              "validation_passed": true
            }
          ]
        },
        "context": "string"
      },
      "etag": "string",
      "session_id": "string",
      "message_id": "string"
    }
  ]
}
```

In the new response you see that each object in chat history is now a `message` and not an `interaction`. These changes will be live with the release and the older API responses `won't be supported!` 

The same responses would be on all assistants/channels like analytics.

### c. **GET /chatservice/list-channels?page=1&size=10**

This list channels API now supports pagination! 

### d. **GET /vdsservice/vds/{vds_id}** and  **GET **/vdsservice/vds/list****

The response for vds info has their labels/keys changed: 

```
1.  `vds_id` → `id`
    
2.  `vds_name` → `title` 
```







