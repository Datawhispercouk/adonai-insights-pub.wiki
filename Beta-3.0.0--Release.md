
# Smart Insights- API Release Beta-3.0.0

# What's new? 🔥  
We’ve been all ears to your feedback, and we’re not stopping there! We’re on a mission to make our product not just better, but unstoppable. 🚀 Our latest release is packed with power moves, amping up the platform’s muscle in both performance and data storage. But wait, there’s more—we’ve added some shiny new toys to keep you coming back for more! 🎊 

# Features
1. Guardianshield  :rotating_light: : 
This is our flagship feature through which you can keep your chats compliant with your business policies, state laws,etc. It works in real time to make sure the conversations by both `user` and the `chatbot` don't violate certain rules. We have implemented it in  form of `input_pipelines` and `output_pipelines`. Each pipeline is a customisable set of policies that you implement over chat.  `input_pipelines`  are policies that check the human input for any kind of violation and `output_pipelines` check if the AI chatbot violates any of the policies attached on `output_pipelines`. 

Upon Violation, the guardian shield responds in a few different ways.  

For `input_pipelines` the responses are :  
a. `Block`    : Completely block the input from the user to the chatbot without giving the user any explaination of how to improve the input. These could be used in case of forbidden topics that are strictly no-no.
b. `Block and Suggest` : This response blocks the input from going into the chatbot but also suggests the user what can be changed in the response in order for the validation to pass.  


For `ouput_pipelines` the responses are :  
a.  `Override and Inform`  : The response for the AI is overriden with the response that is compliant with your policies.  

This can go overhead but we will have examples up ahead!  Or better just test it out! 

The policies that we support are: 

1. Forbidden Topic : You can specify what topics and phrases you dont want in the conversations.
2. Regulatory: These are documents that you can add and the guardianshield will automatically detect whether any of the policies were ciolated.
3. Business Rule : These are internal policies that your business has in place. For eg: if a user asks for a specific data 
4. Competitor Rule : The 
