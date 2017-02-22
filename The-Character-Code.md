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
![Lifecycle](https://github.com/hay12396/ImAliveGuide/blob/master/Images/IAliveAgent-LifeCycle.png)

### IAliveAgent methods:
1. **onTick**: Called every 250ms, this method gets called only if the phone screen is on, and you recieve the current time on the system in milliseconds (currentTime).
2. **onBackgroundTick**: Called every 75 minutes, this method gets called only if the phone screen is off, and you recieve the current time on the system in milliseconds (currentTime).
3. **onStart**: Called once the user activates your character, you will receive a managers handler object (where you can get references to the managers) and a list of disabled permissions (permissions which the user disabled).
4. **onActionReceived**: Called once a certain action happened on the phone (i.e the user connected the phone to a power supply), note that you must register to an action in order to be notified when that action happens, you will receive the action name of the action that occured.
5. **onMove**: Called when the user moved(dragged) your character across the screen, you will receive the new (newX, newY) and the old (oldX, oldY) position of the character (can be used to infer the direction of the dragging).
6. **onRelease**: Called when the user stop moving your character, you will receive the current position (currentX, currentY) of the character on the screen.
7. **onPick**: Called when the user touch your character (also at the begining of every drag), you will receive the current position (currentX, currentY) of the character on the screen. 
8. **onMenuItemSelected**: Called when the user clicked a view in your character menu, you will receive the viewName (Unique) of the view that was clicked.
9. **onConfigureMenuItems**: Called once the user activates your character, you will receive a MenuBuilder object that you can configure your menu from (set views in the menu), note that this object can only be used in this method, and it is disabled once the method ends.
10. **onResponseReceived**: Called as a result of a GET/POST request that was initiated by your character (via the RestManager), once the request was processed by your backend and a result is sent back, you will receive the response object in this method (You should JSON the object in your backend and read it once this method is called).
11. **onLocationReceived**: Called as a result of a Location request that was initiated by your character (via the AwarenessManager), once the request was processed by the phone, this method will be called with the results.
12. **onUserActivityStateReceived**: Called as a result of a UserActivityState request that was initiated by your character (via the AwarenessManager), once the request was processed by the phone, this method will be called with the results.
13. **onHeadPhoneStateReceived**: Called as a result of a HeadPhoneState request that was initiated by your character (via the AwarenessManager), once the request was processed by the phone, this method will be called with the results.
14. **onWeatherReceived**: Called as a result of a Weather request that was initiated by your character (via the AwarenessManager), once the request was processed by the phone, this method will be called with the results.
15. **onPlacesReceived**: Called as a result of a Places request that was initiated by your character (via the AwarenessManager), once the request was processed by the phone, this method will be called with the results.
16. **onSpeechRecognitionResults**: Called as a result of a SpeechRecognition request that was initiated by your character (via the SpeechToTextManager), once the request was processed by the phone, this method will be called with the results.

## The Character Menu:
Every character, in addition to the image on the screen, can choose to have its own menu.
The character menu purpose is to allow you to display important information to the user and in addition to give the user a convenience way to communicate with your character.

The menu itself is a 4x6 grid where you can place certain views in.
The following views are available:

1. **MenuButtonItem**: used as a normal button.
2. **PictureMenuItem**: a Picture view, used to display an image from your resources.
3. **CheckBoxMenuItem**: a CheckBox view, an on/off view.
4. **TextBoxMenuItem**: a TextBox view, used to display text.
5. **ProgressBarMenuItem**: a Progress bar view.

This views are defined in the "onConfigureMenuItems" method.
Each view have two types of properties:

1. **Static properties**: properties that can NOT be changed outside of the onConfigureMenuItems method, such as the initial x and y of the view in the grid, and its initial height and width.
2. **Dynamic properties**: properties that can be changed at anytime, such as background color, text color etc..

We configure the views using the [MenuBuilder object](https://github.com/hay12396/CharacterTemplate/blob/master/CharacterTemplate/AliveInterfaces/IMenuBuilder.ts) that is received during the "onConfigureMenuItems" method, and we can change dynamic properties of the views at any time using the [MenuManager](https://github.com/hay12396/CharacterTemplate/blob/master/CharacterTemplate/AliveInterfaces/IMenuManager.ts).

For example, this code shows how to define a PictureMenuItem:
```
        let picture = new PictureMenuItem();
        picture.InitialX = 0;
        picture.InitialY = 2;
        picture.Height = 1;
        picture.Width = 2;
        picture.Name = "YourViewId"; //Must be a unique name among your views.
        picture.PictureResourceName = "YourImage.png";
```

**Note**: All of the views in the menu are clickable by the user, and once a view is clicked "onMenuItemSelected" method (of the IAliveAgent interface) is called with the itemName parameter being the Unique name that you gave to your view during this initialization.