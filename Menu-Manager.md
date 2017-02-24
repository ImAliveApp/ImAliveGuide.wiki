***
> **For the video guide, please [click here](www.google.com)**

***
```
interface IMenuManager {
    setProperty(viewName: string, property: string, value: string): void;
};
```

## Responsibility
The [Menu Manager](https://github.com/hay12396/SkeletonTemplate/blob/master/SkeletonTemplate/AliveInterfaces/IMenuManager.ts)  responsibility is to change the `dynamic properties` of the views in the [character menu](https://github.com/hay12396/ImAliveGuide/wiki/The-Character-Menu).

## Methods:
1. `setProperty`: Allows you to set the value of a dynamic property.

## Going deeper:
### setProperty:
`setProperty("myViewName", "TextColor", "#FF0000")` will change the text color (a dynamic property) of a view named `myViewName` to `#FF0000`

## Use cases (ideas):
* You can use this manager to change the text that certain views in the character menu are displaying in order to communicate with the user.

* You can use this manager to change the look (colors/progress) of the character menu to adapt to a different goal in your logic.

## Important Notes:
* Attempting to access a view with an incorrect viewName will not do anything.

* Attempting to set a value of a dynamic property of a view to an incorrent value will not do anything.