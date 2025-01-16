Quests will be based on two script objects - QuestInterface and an abstract Quests class.

## QuestInterface
Quest interfaces consists of an game object that shows the missions on an UI and a finishing screen to allow users to go onto the next level (optional). The game object for mission UI can be found in the Tutorial Scenes and can be directly used or modified into the level scenes. 

User are also required to fill up the QuestInterface's array containing childrens of Quest classes. By having these objects in the array, the QuestInterface will automatically write onto the UI to display all mission descriptions. There might need to be modifications to the UI if the mission string is too long.

## Quests