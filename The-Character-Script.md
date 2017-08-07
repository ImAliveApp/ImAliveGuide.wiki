The script of the character is written in Javascript, and its purpose is to communicate with the environment that the application provides.
Once the character script is initialized, it receives objects from the environment and he can use these objects to communicate back and forth with the environment.

## Interface System:
Every object in the environment is represented by an interface where the interface tells us what actions we can take with that object.
For example:  

## Managers:
The environment that the application provides is composed of many sub-domains, where each sub-domain has its own role, for example, we have a local databse sub-domain which's role is to allow characters to save information locally.
A manager is an object that controls a sub-domain, through this object we can perform actions and obtain information related to that sub-domain.

```javascript
interface IDatabaseManager {
    saveObject(key: string, value: string): boolean;
    isObjectExist(key: string): boolean;
    getObject(key: string): string;
};
```

For example, we have a Database Manager object that allow's us to save and retrieve information from the local database.

There are 11 managers provided by the environment:

1. **[ActionManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Action-Manager)** Allow's you to control what the user see's/hear's/feel's, it give's you the options to display a message or an image to the user screen, play a sound from your sound resources, vibrate the phone etc..
2. **[AwarenessManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Awareness-Manager)**: Allow's your character to be aware of the real-world environment around the phone, it allow's you to get information about the current user activity (E.g: running, resting etc..), weather, the location of the user and the places (shops for example) that are near the user's current location.
3. **[CalendarManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Calendar-Manager)**: Allow's you to query for the upcoming events that the user has in this week from the default user calendar that is set in the phone.
4. **[CharacterManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Character-Manager)**: Allow's you to get information about the state of your character on the screen (get it's x,y coordinates, check if he is being dragged by the user, and get it's current drawing rotation).
5. **[ConfigurationManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Configuration-Manager)**: Allow's you to get information about the phone and the system that the character is running on, you can get information about the screen height, width, whether or not the screen is on, get the current system time, the current system language and more.
6. **[DatabaseManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Database-Manager)**: Allows you to save and retrieve information locally.
7. **[MenuManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Menu-Manager)**: Allow's you to set/change properties of views in your character menu dynamically.
8. **[ResourceManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Resource-Manager)**: Allow's you to query information about your character's resources.
9. **[RestManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Rest-Manager)**: Allow's you to perform GET/POST operations against your online backend server.
10. **[SpeechToTextManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Speech-To-Text-Manager)**: Allow's you to transform speech input from the user into text that the character can work with.
11. **[TextToSpeechManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Text-To-Speech-Manager)**: Allow's you to transform text output from the character into real sounds (using the default text to speech engine in the phone).
12. **[InformationManager](https://github.com/ImAliveApp/ImAliveGuide/wiki/Information-Manager)**: Allow's you to get information about the user (his full name and Id) and get global information such as which characters are downloaded on the device.

## Life Cycle:
Every character script implements the [IAliveAgent](https://github.com/ImAliveApp/SkeletonTemplate/blob/master/SkeletonTemplate/AliveInterfaces/IAliveAgent.ts) interface, the interface is used during the lifecycle of the environment, and when [certain events](https://github.com/ImAliveApp/ImAliveGuide/wiki/Phone-events) happen on the phone.

The methods in the interface are called in this order by the environment:
![Lifecycle](https://github.com/ImAliveApp/ImAliveGuide/blob/master/Images/methods-lifecycle.png)

### IAliveAgent methods:
1. `onTick`: Called every 250ms, this method get's called only if the phone screen is on, and you receive the current time on the system in milliseconds (currentTime).
2. `onBackgroundTick`: Called every 75 minutes, this method gets called only if the phone screen is off, and you receive the current time on the system in milliseconds (currentTime).
3. `onStart`: Called once the user activate's your character, you will receive a manager's handler object (where you can get references to the managers) and a list of disabled permissions (permissions which the user disabled).
4. `onPhoneEventOccurred`: Called once a [phone event occurres](https://github.com/ImAliveApp/ImAliveGuide/wiki/Phone-events) on the phone (i.e the user connected the phone to a power supply), note that you must register to a phone event in order to be notified when that event happens, you will receive the name of the event that occurred.
5. `onMove`: Called when the user move's (drag's) your character across the screen, you will receive the new (newX, newY) and the old (oldX, oldY) coordinates of the character (can be used to infer the direction of the dragging).
6. `onRelease`: Called when the user stop's moving your character, you will receive the current coordinates (currentX, currentY) of the character on the screen.
7. `onPick`: Called when the user touch's your character (at the beginning of every drag too), you will receive the current position (currentX, currentY) of the character on the screen. 
8. `onMenuItemSelected`: Called when the user clicked a view in your character menu, you will receive the viewName (Unique) of the view that was clicked.
9. `onConfigureMenuItems`: Called once the user activate's your character, you will receive a MenuBuilder object that you can configure your menu from (set views in the menu), note that this object can only be used in this method, and it is disabled once the method ends.
10. `onResponseReceived`: Called as a result of a GET/POST request that was initiated by your character (via the RestManager), once the request was processed by your backend and a result is sent back, you will receive the response object in this method (You should JSON the object in your backend and read it once this method is called).
11. `onLocationReceived`: Called as a result of a Location Request that was initiated by your character (via the AwarenessManager), once the request was processed by the phone, this method will be called with the results.
12. `onUserActivityStateReceived`: Called as a result of a UserActivityState request that was initiated by your character (via the AwarenessManager), once the request was processed by the phone, this method will be called with the results.
13. `onHeadPhoneStateReceived`: Called as a result of a HeadPhoneState request that was initiated by your character (via the AwarenessManager), once the request was processed by the phone, this method will be called with the results.
14. `onWeatherReceived`: Called as a result of a Weather request that was initiated by your character (via the AwarenessManager), once the request was processed by the phone, this method will be called with the results.
15. `onPlacesReceived`: Called as a result of a Places request that was initiated by your character (via the AwarenessManager), once the request was processed by the phone, this method will be called with the results.
16. `onSpeechRecognitionResults`: Called as a result of a SpeechRecognition request that was initiated by your character (via the SpeechToTextManager), once the request was processed by the phone, this method will be called with the results.
17. `onUserEventOccurred`: Called when the user doe's some in-app action such as downloading/liking a character.

## Important Notes:
* `AwarenessManager`, `TextToSpeechManager`, `SpeechToTextManager`, `CalendarManager` and `MenuManager` are disabled during `onStart` and `onConfigureMenuItems` methods, any attempt to use these managers in this methods will have no effect.

* To prevent spam, `ActionManager.showMessage` method can only be used once every 5 seconds, and `ActionManager.showSystemMessage` method can only be used once every 2 seconds.

* `ActionManager.vibrate` method can only be used once a minute.

## Script Examples:
Take a look at our [script examples](https://github.com/ImAliveApp/ImAliveGuide/wiki/script-Examples) if you wish to see how everything works in practice.