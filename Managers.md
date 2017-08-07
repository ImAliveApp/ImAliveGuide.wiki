The environment that the application provides is composed of many sub-domains, where each sub-domain has it's own role, for example, we have a local database sub-domain whose role is to allow characters to save information locally.
A manager is an object that control's a sub-domain, through this object we can perform actions and obtain information that is related to that sub-domain.

```javascript
interface IDatabaseManager {
    saveObject(key: string, value: string): boolean;
    isObjectExist(key: string): boolean;
    getObject(key: string): string;
};
```

For example, we have a Database Manager object that allow's us to save and retrieve information from the local database.

There are 11 managers provided by the environment:

1. **[ActionManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Action-Manager)** Allow's you to control what the user see's/hear's/feel's, it allow's you to display a message or an image to the user's screen, play a sound from your sound resources, vibrate the phone etc..
2. **[AwarenessManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Awareness-Manager)**: Allow's your character to be aware of the real-world environment around the phone, it allow's you to get information about the current user activity (running, resting etc..), weather, the location of the user and the places (i.e shops) that are near the user's current location.
3. **[CalendarManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Calendar-Manager)**: Allow's you to query for the upcoming events that the user has in this week from the default user calendar that is set in the phone.
4. **[CharacterManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Character-Manager)**: Allow's you to get information about the state of your character on the screen (get it's x,y coordinates, check if it is being dragged by the user, and get it's current drawing rotation).
5. **[ConfigurationManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Configuration-Manager)**: Allow's you to get information about the phone and the system that the character is running on, you can get information about the screen height, width, whether or not the screen is on, get the current system time, the current system language and more.
6. **[DatabaseManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Database-Manager)**: Allow's you to save and retrieve information locally.
7. **[MenuManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Menu-Manager)**: Allow's you to set/change properties of views in your character menu dynamically.
8. **[ResourceManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Resource-Manager)**: Allow's you to query information about your character's resources.
9. **[RestManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Rest-Manager)**: Allow's you to perform GET/POST operations against your online backend server, and to verify the identity of the user.
10. **[SpeechToTextManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Speech-To-Text-Manager)**: Allow's you to transform speech input from the user into text that you can work with.
11. **[TextToSpeechManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Text-To-Speech-Manager)**: Allow's you to trasform text output into real sounds (using the default text to speech engine in the phone).
12. **[InformationManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Information-Manager)**: Allow's you to get information about the user (his Full name and Id) and get global information such as which characters are downloaded on the device.