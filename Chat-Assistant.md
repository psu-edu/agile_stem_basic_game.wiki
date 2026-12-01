The chat assistant is designed as an in-game tool to provide guidance to the player. The chat assistant sends the message and request to a web hosted server which passes the prompt and request to Microsoft Azure OpenAI for a response. 

## Setup

In order to use the chat assistant feature, you must implement the game API key and web link. These can be given to you if authorized. To do this, go to game folder, and outside of assets you will see a file called APIConfig.json.example. Rename that file to APIConfig.json and within the file replace PUT WEB HOST LINK and PUT API KEY with the values you were given. DO NOT PUT THESE VALUES IN OR PUSH ANY CHANGES TO GITHUB WITHOUT RENAMING THE FILE TO APIConfig.json. THIS WILL LEAK THE PRIVATE KEY.

## Improvements

The chat assistant is currently struggling with too much context and not knowing what to focus on. It is often providing generic advice instead of knowing what they could actually improve on.

- The mini model could be struggling to read the JSON data as a whole, we could precompute information to feed to the model on what its response should contain.
- It could be that we need a more complex reasoning model in the first place.
- We could use a two-step system where the model first writes its observations and then returns a message, adding a "thinking step"
- Remove generic examples from the prompt as that pushes it towards generic messages, instead focus on what certain variable values means.