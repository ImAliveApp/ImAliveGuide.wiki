```javascript
interface ICharacterManager {
    getCurrentCharacterXPosition(): number;
    getCurrentCharacterYPosition(): number;
    isCharacterBeingDragged(): boolean;
    getCurrentDrawingRotation(): number;
    getBoundingBox(): IRectangle;
};
```

## Responsibility
The [Character Manager](https://github.com/hay12396/SkeletonTemplate/blob/master/SkeletonTemplate/AliveInterfaces/ICharacterManager.ts)  responsibility is to allow your character to get its current location on the screen, its current drawing rotation (degree) and to check whether or not it is being dragged by the user.

## Methods:
1. `getCurrentCharacterXPosition`: Allows you to get the x coordinate of your character on the screen.
2. `getCurrentCharacterYPosition`: Allows you to get the Y coordinate of your character on the screen.
3. `isCharacterBeingDragged`: Allows you to check whether or not the user is currently dragging your character.
4. `getCurrentDrawingRotation`: Allows you to get the current rotation degree of your character.
5. `getBoundingBox`: Allows you to get the current top,left,right,bottom on-screen positions of your character.

## Use cases (ideas):
* `getCurrentCharacterXPosition` and `getCurrentCharacterYPosition` methods can be used to check where are you on the screen, this information can be used for alot of things, such as implementing a gravity for your character (check if the character Y position is not at the bottom on the screen).

* `isCharacterBeingDragged` can be used to change the currently image resource of your character to an animated image of your character being dragged.

## Important Notes:
* Note that The `TOP-LEFT` corner of the phone is the `(0,0)` coordinate of the screen, going right will increment the x coordinate, going down will increment the y coordinate.

* Both `getCurrentCharacterXPosition` and `getCurrentCharacterYPosition` methods returns the coordinates in pixels, you can use the configurationManagers `getScreenHeight` and `getScreenWidth` methods to know how near you to the screen borders.

* isCharacterBeingDragged returns true or false depending on whether or not your character (currently displayed image resource) is being dragged by the user, because the character image may get in the way of the user, it is impossible to deny the user from moving your character.