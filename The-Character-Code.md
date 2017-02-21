There code of the character is written in Javascript, and its purpose is to communicate with the environment that the application provides.
Once the character code is initialized, it receives objects from the environment and he can use this objects to communicate back and forth with the environment.

## Interface System:
Every object in the environment is represented by an interface where the interface tells us what actions can we take with that object.
For example, 

## Managers:
The environment that the application provides is composed of many sub-domains, where each sub-domain has its own role, for example, we have a local databse sub-domain that its role is to allow characters to save information locally.
A manager is an object that controlls a sub-domain, through this object we can perform actions and obtain information that is related to that sub-domain.

```
interface IDatabaseManager {
    saveObject(key: string, value: string): boolean;
    isObjectExist(key: string): boolean;
    getObject(key: string): string;
};
```

For example, we have a Database Manager object that allow us to save and retrieve information from the local database.

There are 11 managers provided by the environment:

1. **[ActionManager](https://github.com/hay12396/CharacterTemplate/blob/master/CharacterTemplate/AliveInterfaces/IActionManager.ts)** Allows you to controls what the user see/hear/feel, it allows you to display a message or an image to the user screen, play a sound from your sound resources, vibrate the phone etc..
2. **[AwarenessManager](https://github.com/hay12396/CharacterTemplate/blob/master/CharacterTemplate/AliveInterfaces/IAwarenessManager.ts)**: Allows your character to be aware of the real environment around the phone, it allows you to get information about the current user activity (running, resting etc..), weather, the location of the user and the places (i.e shops) that are near the current user location.
3. **[CalendarManager](https://github.com/hay12396/CharacterTemplate/blob/master/CharacterTemplate/AliveInterfaces/ICalendarManager.ts)**: Allows you to query for the upcoming events that the user have in this week from the default user calendar that is set in the phone.
4. **[CharacterManager](https://github.com/hay12396/CharacterTemplate/blob/master/CharacterTemplate/AliveInterfaces/ICharacterManager.ts)**: Allows you to get information about the state of your character on the screen (get its x,y coordinates, check if he is being dragged by the user, and get its current drawing rotation).
5. **[ConfigurationManager](https://github.com/hay12396/CharacterTemplate/blob/master/CharacterTemplate/AliveInterfaces/IConfigurationManager.ts)**: Allows you to get information about the phone and the system that the character is running on, you can get information about the screen height, width, whether or not the screen is off, get the current system time, the current system language and more.
6. **[DatabaseManager](https://github.com/hay12396/CharacterTemplate/blob/master/CharacterTemplate/AliveInterfaces/IDatabaseManager.ts)**: Allows you to save and retrieve information locally.
7. [MenuManager](https://github.com/hay12396/CharacterTemplate/blob/master/CharacterTemplate/AliveInterfaces/IMenuManager.ts): Allows you to set/change properties of views in your character menu dynamically.
8. **[ResourceManager](https://github.com/hay12396/CharacterTemplate/blob/master/CharacterTemplate/AliveInterfaces/IResourceManager.ts)**: Allows you to query information about your character resources.
9. **[RestManager](https://github.com/hay12396/CharacterTemplate/blob/master/CharacterTemplate/AliveInterfaces/IRestManager.ts)**: Allows you to perform GET/POST operations against your online backend.
10. **[SpeechToTextManager](https://github.com/hay12396/CharacterTemplate/blob/master/CharacterTemplate/AliveInterfaces/ISpeechToTextManager.ts)**: Allows you to transform speech input from the user into text that you can work with.
11. **[TextToSpeechManager](https://github.com/hay12396/CharacterTemplate/blob/master/CharacterTemplate/AliveInterfaces/ITextToSpeechManager.ts)**: Allows you to trasform text output into real sound (using the default text to speech engine in the phone).

## Life Cycle:
Every character code implements the [IAliveAgent](https://github.com/hay12396/CharacterTemplate/blob/master/CharacterTemplate/AliveInterfaces/IAliveAgent.ts) interface, that interface is used during the lifecycle of the environment, and when certain events happens on the phone.

The methods in this interface are called in this order by the environment:

