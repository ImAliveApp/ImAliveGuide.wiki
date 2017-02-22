
Every character, in addition to the image on the screen, can choose to have its own menu.
The character menu purpose is to allow you to display important information to the user and in addition to give the user a convenience way to communicate with your character.

![MenuGrid](https://github.com/hay12396/ImAliveGuide/blob/master/Images/MenuGrid.png)

The menu itself is a 4x6 grid where you can place certain views in.
The following views are available:

1. **MenuHeader**: Controlls the background and front color of the menu header (where the X and - buttons are).
2. **MenuButtonItem**: used as a normal button.
3. **PictureMenuItem**: a Picture view, used to display an image from your resources.
4. **CheckBoxMenuItem**: a CheckBox view, an on/off view.
5. **TextBoxMenuItem**: a TextBox view, used to display text.
6. **ProgressBarMenuItem**: a Progress bar view.

This views are defined in the "onConfigureMenuItems" method.
Each view have two types of properties:

1. **Static properties**: properties that can NOT be changed outside of the onConfigureMenuItems method, such as the initial x and y of the view in the grid, and its initial height and width.
2. **Dynamic properties**: properties that can be changed at anytime, such as background color, text color etc..

We configure the views using the [MenuBuilder object](https://github.com/hay12396/CharacterTemplate/blob/master/CharacterTemplate/AliveInterfaces/IMenuBuilder.ts) that is received during the "onConfigureMenuItems" method, and we can change dynamic properties of the views at any time using the [MenuManager](https://github.com/hay12396/CharacterTemplate/blob/master/CharacterTemplate/AliveInterfaces/IMenuManager.ts).

## Views explained:
### PictureMenuItem:
The PictureMenuItem view is used to display a picture in the character menu, this view is commonly used as it gives your menu a unique look among other character menus.
It is recommended to use this view as the top view in the menu, and to display your character cover (or any other nice image resource of your choice).
Here is an example of how to define a PictureMenuItem:
```
        let picture = new PictureMenuItem();
        picture.InitialX = 0;
        picture.InitialY = 0;
        picture.Height = 2;
        picture.Width = 4;
        picture.Name = "YourViewId"; //Must be a unique name among your views.
        picture.PictureResourceName = "YourImage.png";
```
![MenuGrid-WithCover](https://github.com/hay12396/ImAliveGuide/blob/master/Images/MenuGrid-WithCover.png)

In this example, we defined the PictureMenuItem to be the top view in the menu (InitialX and Y are set to 0), we defined its Height to be 2, and its width to be 4 (it take place on the top 8 spots of the menu grid).

**Properties**:

1. **Static**: InitialX, InitialY, Height, Width, Name.
2. **Dynamic**: PictureResourceName.

**Note**: We can set the PictureResourceName property to PictureMenuItem.UseCoverPicture or PictureMenuItem.UseProfilePicture in order to use the CoverPicture/ProfilePicture.
**Note2**: We can set a .Gif image in the PictureMenuItem to allow animations in the menu.

**Note**: All of the views in the menu are clickable by the user, and once a view is clicked "onMenuItemSelected" method (of the IAliveAgent interface) is called with the itemName parameter being the Unique name that you gave to your view during this initialization.