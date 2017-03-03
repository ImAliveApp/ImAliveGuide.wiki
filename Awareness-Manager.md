***
> **For the video guide, please [click here](www.google.com)**

***
```
interface IAwarenessManager {
    getHeadsetState(): void;
    getLocation(): void;
    getPlaces(): void;
    getUserActivity(): void;
    getWeather(): void;
};
```

## Responsibility
The [Awareness Manager](https://github.com/hay12396/SkeletonTemplate/blob/master/CharacterTemplate/AliveInterfaces/IAwarenessManager.ts)  responsibility is to letting your character to be aware of the state of the phone, its location and its surrounding, it allows your character to know what is the user doing, where is the user right now and what is around the user.

## Methods:
1. `getHeadsetState`: Allows you to check whether or not the headphones are connected to the phone.
2. `getLocation`: Allows you to check what is the current location of the user.
3. `getPlaces`: Allows you to check what is around the user (business, special places etc..)
4. `getUserActivity`: Allows you to get the current activity of the user (i.e if he is standing still, running, driving etc..)
5. `getWeather`: Allows you to get information about the current weather at the location of the user.

## Going deeper:
### getHeadsetState:
`getHeadsetState` will result with the `onHeadphoneStateReceived` method (of the IAliveAgent interface) being called, with its state value being 1 if the headset are plugged in the 2 if they are not.

### getLocation:
`getLocation` will result with the `onLocationReceived` method (of the IAliveAgent interface) being called, the location of the user will be received as an object that implements the [IAliveLocation interface](https://github.com/hay12396/SkeletonTemplate/blob/master/CharacterTemplate/AliveClasses/IAliveLocation.ts).

### getPlaces:
`getPlaces` will result with the `onPlacesReceived` method (of the IAliveAgent interface) being called, the places will be received as an array of objects that implements the [IAlivePlaceLikelihood interface](https://github.com/hay12396/SkeletonTemplate/blob/master/CharacterTemplate/AliveClasses/Places/IAlivePlaceLikelihood.ts).

### getUserActivity:
`getUserActivity` will result with the `onUserActivityStateReceived` method (of the IAliveAgent interface) being called, the user activity will be recieved as an object that implements the [IAliveUserActivity interface](https://github.com/hay12396/SkeletonTemplate/blob/master/CharacterTemplate/AliveClasses/IAliveUserActivity.ts).

The state of the user activity can be `IN_VEHICLE, ON_BICYCLE, ON_FOOT, STILL, TILTING, WALKING, RUNNING, UNKNOWN.`
You will also receive what are the chances that this activity is true (by the getChance method of the IAliveUserActivity interface) 

### getWeather:
`getWeather` will result with the `onWeatherReceived` method (of the IAliveAgent interface) being called, the weather will be recieved as an object that implements the [IAliveWeather interace](https://github.com/hay12396/SkeletonTemplate/blob/master/CharacterTemplate/AliveClasses/IAliveWeather.ts).

The weather description can be `CLEAR, CLOUDY, FOGGY, HAZY, ICY, RAINY, SNOWY, STORMY, WINDY, UNKNOWN`.

## Use cases (ideas);
* You can use the `getHeadsetState` method to create a secret like feeling in the user (You can decide to tell secrets to the user only if the headset are on).

* You can use the `getPlaces` method to see what is around the user, if there is a shop nearby you can ask the user to go shopping (while displaying a specific image resource to the user).

* You can use the `getUserActivity` method to know how to act, if there user is driving you may want to stay out of his way, if he is running you may want to play some nice sound for him.

* You can use the `getWeather` method to decide which image resource pack to use, if it is a sunny day, you can display a sunny image resource, if it is a snowy day, you can choose image pack where your character is wearing warm clothes.

## Important Notes:
* `getLocation` ,`getPlaces` and `getWeather` only works when the phone is connected to the internet and the location services is on, so before you use this methods make sure that this conditions are met (you can use the configuration manager to check that).

* Even if the location services are on, the user can choose to disable the permission of characters to use the location services, you can check whether or not it disabled by going through the disabled permissions in the onStart method (of the IAliveAgent interface) looking for the `"LOCATION"` string.