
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