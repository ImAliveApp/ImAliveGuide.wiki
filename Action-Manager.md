```javascript
interface IActionManager {
    showMessage(message: string, hexTextColor: string, hexBackgroundColor: string, duration: number): void;
    showSystemMessage(message: string);
    playSound(resourceName: string, loop: boolean): void;
    stopSound(): void;
    move(x: number, y: number, duration: number): void;
    animateAlpha(toAlpha: number, duration: number): void;
    draw(resourceName: string, resizeRatio: number, mirrored: boolean): void;
    vibrate(milliseconds: number): void;
    rotateImage(degree: number, duration: number): void;
    resetDrawingState(): void;
    terminate(): void;
};
```

## Responsibility
The [Action Manager](https://github.com/hay12396/SkeletonTemplate/blob/master/SkeletonTemplate/AliveInterfaces/IActionManager.ts) responsibility is to work with your resources, through this manager you can play sound resources on the phone, draw image resources on the user screen and manipulate the image resources to your wish (rotate, change alpha, mirror etc..)

## Methods:
1. `showMessage`: Allows your character to display a bubble message, it accepts the message that you wish to display, the color of the text and the bubble background and the duration to display.
2. `showSystemMessage`: Allows you to display a system toast message on the screen, it accepts the message that you wish to display.
3. `playSound`: Allows you to activate a sound resource, it accepts the name of the sound that you wish to activate and a boolean that indicates if to play that sound in a loop.
4. `stopSound`: Allows you to stop playing the sound that you had just activated.
5. `move`: Allows you to move the image resource that you draw on the screen to a new position, it accepts X,Y that indicates how much you wish to move in the X and Y axis and the duration (how long would you like the animation it to take).
6. `animateAlpha`: Allows you to change the alpha (A.K.A opacity) of the image resource that you draw to the screen, it accepts a float value (0-1) of your goal alpha and the duration (how long would you like the animation it to take).
7. `draw`: Allows you to draw an image resource to the screen, it accepts the name of the image resource that you wish to draw, the resize ratio that you wish the system to use and whether or not to draw the image mirrored.
8. `vibrate`: Allows you to vibrate the phone, it accepts the duration that you wish the vibration to take.
9. `rotateImage`: Allows you to rotate the image resource that you draw on the screen, it accepts the degree of the rotation and the duration of the rotation, it will set the rotation to the degree value.
10. `resetDrawingState`: Allows you to reset the state of the image resource on the screen to its original state (with its normal rotation and alpha).
11 `terminate`: Allows you to terminate your current character session (this will result in your character being stopped by the system).

## Going deeper:
### showMessage:

`showMessage("Message to show", "#000000", "#EEEEEE", 2000)` will show that bubble message for 2 seconds on the screen.

The text color of the message will be black ( #000000 ) and the background color of the message will be grey ( #EEEEEE ).

### showSystemMessage:

`showSystemMessage("Message to show")` will show that system message for 2 seconds on the screen.

### playSound:

`playSound("mySound.mp3", true)` will play the sound resource "mySound.mp3" in an infinite loop.

### move:

`move(5, 5, 250)` will move your image 5px right and 5px up within 250ms.

`move(-5, 0, 250)` will move your image 5px left within 250ms.

### animateAlpha:

`animateAlpha(0.0, 250)` will change the alpha of your image to be changed from its current alpha to 0 within 250ms.

### draw:

`draw("myImageResource.png", 2.0, false)` will draw that image resource with its width and height will be doubled, the system will not draw it mirrored.

### vibrate:

`vibrate(250)` will vibrate the phone for 250ms.

### rotateImage:

`rotateImage(40, 250)` will rotate the degree of your image by 40 degree from its current rotation degree within 250ms.

`rotateImage(720, 250)` will do a full circle rotation twice within 250ms.

## Use cases (ideas):
* It is **highly** recommended to use the `draw` method in order to draw an image resource of your character to the screen, this allows an excellent experience to the user.

* You can use the `vibrate` method to prompt a certain feel in the user, such as if your character is angry you can vibrate the device to represent that better.

## Important Notes:
* To prevent spam, `showMessage` method can be used once every 5 seconds and vibrate method can be used once every 3 seconds.

* Trying to play a sound when there is already a sound playing will result in the system denying the request, so in order to play a new sound, you must stop the old one (using the `stopSound`) method.

* The resizeRatio value (on the draw method) is a float value in the range of (0, `configurationManager.getMaximalResizeRatio`), the system multiply the size (width, height) of your image resource by this value, so this value can be used to make your image smaller or bigger.

* Only one image resource can be draw on the screen at any given time, attempting to draw another image resource will override the old one.

* `resetDrawingState` method is really usefull when you have to animate the alpha and the rotation of your image alot, instead of keeping this values for later reset you can just use this method to reset them to their original values.