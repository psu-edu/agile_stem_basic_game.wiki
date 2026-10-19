The chat assistant is designed as an in-game tool to provide guidance to the player. The chat assistant sends the message and request to a web hosted server which passes the prompt and request to Microsoft Azure OpenAI for a response. 

## Setup

In order to use the chat assistant feature, you must implement the game API key and web link. These can be given to you if authorized. To do this, go to game folder, and outside of assets you will see a file called APIConfig.json.example. Rename that file to APIConfig.json and within the file replace PUT WEB HOST LINK and PUT API KEY with the values you were given. DO NOT PUT THESE VALUES IN OR PUSH ANY CHANGES TO GITHUB WITHOUT RENAMING THE FILE TO APIConfig.json. THIS WILL LEAK THE PRIVATE KEY.