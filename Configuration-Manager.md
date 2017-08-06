```javascript
interface IConfigurationManager {
    getScreenHeight(): number;
    getScreenWidth(): number;
    getScreenOrientation(): number;
    getCurrentSurfaceAngle(): number;
    getIsScreenOff(): boolean;
    getIsSoundPlaying(): boolean;
    getIsInternetConnected(): boolean;
    getIsAirplaneModeOn(): boolean;
    getCurrentTime(): ICurrentTime;
    getMaximalResizeRatio(): number;
    getSystemLanguage(): string;
    getSystemISO3Language(): string;
    getSystemCountry(): string;
    getSystemISO3Country(): string;
    getRingerMode(): string;
};
```

## Responsibility
The [Configuration Manager](https://github.com/hay12396/SkeletonTemplate/blob/master/SkeletonTemplate/AliveInterfaces/IConfigurationManager.ts)  responsibility is to allow you to get important information about the system, such as the screen width and height, if the phone is connected to the internet, the system language etc..

## Methods:
1. `getScreenHeight`: Allows you to get the screen height.
2. `getScreenWidth`: Allows you to get the screen width.
3. `getScreenOrientation`: Allows you to get the current screen orientation (can be LANDSCAPE or PORTRAIT)
4. `getCurrentSurfaceAngle`: Allows you to get the current angle of the surface (how straight is the user holding the device)
5. `isScreenOff`: Allows you to check whether or not the screen is off.
6. `isSoundPlaying`: Allows you to check if one of your sound resources is currently being played.
7. `isInternetConnected`: Allows you to check whether or not the phone is connected to the internet.
8. `isAirplaneModeOn`: Allows you to check whether or not the phone is in airplane mode.
9. `getCurrentTime`: Allows you to get the current time on the device, this method will return an object that implements the [ICurrentTime interface](https://github.com/hay12396/SkeletonTemplate/blob/master/SkeletonTemplate/AliveClasses/ICurrentTime.ts).
10. `getMaximalResizeRatio`: Allows you to get the maximum resizeRatio (of the draw method) that you can use.
11. `getSystemLanguage`: Allows you to get main language of the system.
12. `getSystemISO3Language`: Allows you to get the main language of the system in the [ISO 639-2](https://www.loc.gov/standards/iso639-2/php/code_list.php) form.
13. `getSystemCountry`: Allows you to get the country of the user.
14. `getSystemISO3Country`: Allows you to get the country of the user in the [ISO3](https://unstats.un.org/unsd/tradekb/Knowledgebase/Country-Code) form.
15. `getRingerMode`: Allows you to get the current Ringer Mode of the phone (Normal/Vibrate/Silent).

## Use cases (ideas):
* You can use the `getSystemLanguage` or `getSystemISO3Language` to get the system language in order to know which language pack should you use when you speak to the character (using the showMessage method or the Text-To-Speech engine).

* You can use the `getSystemCountry` or `getSystemISO3Country` methods to know where the user is from and then direct your character to speak aout topics that are related to the user country.

* You can use the `getCurrentSurfaceAngle` method to simulate gravity for your character, this method returns a value between 0-360 like in the following way: ![Directions](https://github.com/ImAliveApp/ImAliveGuide/blob/master/Images/directions.png)

## Important Notes:
* The screen orientation can be PORTRAIT (integer value of 1) or LANDSCAPE (integer value of 2).

* The maximal resize ratio is varying depending on the device that runs the app, attempting to draw an image resource with a resize ratio that is greater than the maximal resize ratio will result with the system drawing the image using the maximal resize ratio.
