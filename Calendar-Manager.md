***
> **For the video guide, please [click here](www.google.com)**

***
```
interface ICalendarManager {
    getWeeklyEvents(): ICalendarEvent[];
}
```

## Responsibility
The [Calendar Manager](https://github.com/hay12396/SkeletonTemplate/blob/master/CharacterTemplate/AliveInterfaces/ICalendarManager.ts)  responsibility is to allow your character to query for the events that the user have in its calendar in the current week.

## Methods:
1. `getWeeklyEvents`: Allows you to get the list of events that the user has on its calendar for the current week.


## Going deeper:
### getWeeklyEvents:
`getWeeklyEvents` returns an array of objects that implements the [ICalendarEvent interface](https://github.com/hay12396/SkeletonTemplate/blob/master/CharacterTemplate/AliveClasses/Calendar/ICalendarEvent.ts).

## Use cases (ideas):
* You can use the `getWeeklyEvents` to see if there is any event that might be important for the user (such as a birthday) and remind the user about that event at the appropriate time.

* You can use the `getWeeklyEvents` to understand the type of the user so you can improve your communication with him.

## Important Notes:
* This manager only works when the phone is connected to the internet, so please make sure that it is before you query for the events (or else you will recieve an empty array).

* The user can choose to disable the permission of characters to access its calendar, you can check whether or not it disabled by going through the disabled permissions in the onStart method (of the IAliveAgent interface) looking for the `"CALENDAR"` string.