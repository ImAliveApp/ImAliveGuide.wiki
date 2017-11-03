Every character, in addition to their image on the screen, can choose to have its own menu.
The character menu purpose is to allow you to display important information to the user and in addition to give the user a convenience way to communicate with your character.

![MenuGridExample](https://github.com/ImAliveApp/ImAliveGuide/blob/master/Images/Character%20Menu/Grid-Samples.png)

The menu itself is a 4x6 grid where you can place certain views in.
The following views are available:

1. **MenuHeader**: Controlls the background and front color of the menu header (where the X and - buttons are).
2. **ButtonMenuItem**: used as a normal button.
3. **PictureMenuItem**: a Picture view, used to display an image from your resources.
4. **CheckBoxMenuItem**: a CheckBox view, an on/off view.
5. **SwitchMenuItem**: a CheckBox view, an on/off view.
6. **TextBoxMenuItem**: a TextBox view, used to display text.
7. **ProgressBarMenuItem**: a Progress bar view.
8. **HyperLinkMenuItem***: a HyperLink view (opens a webpage in the browser when clicked).


This views are defined in the `onConfigureMenuItems` method.
Each view have two types of properties:

1. **Static properties**: properties that can NOT be changed outside of the onConfigureMenuItems method, such as the initial x and y of the view in the grid, and its initial height and width.
2. **Dynamic properties**: properties that can be changed at anytime, such as background color, text color etc..

We configure the views using the [Menu Builder object](https://github.com/ImAliveApp/SkeletonTemplate/blob/master/SkeletonTemplate/AliveEnvironmentObjects/IMenuBuilder.ts) that is received during the "onConfigureMenuItems" method, and we can change dynamic properties of the views at any time using the [Menu Manager](https://github.com/ImAliveApp/SkeletonTemplate/blob/master/SkeletonTemplate/AliveInterfaces/IMenuManager.ts).

For example, in order to add a predefined ButtonMenuItem object, we use:
```javascript
        menuBuilder.createButton(button);
```

## Views explained:
### PictureMenuItem:
The PictureMenuItem view is used to display a picture in the character menu, this view is commonly used as it gives your menu a unique look among other character menus.
It is recommended to use this view as the top view in the menu, and to display your character cover (or any other nice image resource of your choice).
Here is an example of how to define a PictureMenuItem:

![MenuGrid-WithCover](https://github.com/ImAliveApp/ImAliveGuide/blob/master/Images/Character%20Menu/MenuGrid-WithCover.png)
```javascript
        let picture = new PictureMenuItem();
        picture.InitialX = 0;
        picture.InitialY = 0;
        picture.Height = 2;
        picture.Width = 4;
        picture.Name = "YourViewId"; //Must be a unique name among your views.
        picture.PictureResourceName = "YourImage.png";
```

In this example, we defined the PictureMenuItem to be the top view in the menu (InitialX and Y are set to 0), we defined its Height to be 2, and its width to be 4 (it take place on the top 8 spots of the menu grid).

**Properties**:

1. **Static**: InitialX, InitialY, Height, Width, Name.
2. **Dynamic**: PictureResourceName.

**Notes**:

1. We can set the PictureResourceName property to `PictureMenuItem.UseCoverPicture` or `PictureMenuItem.UseProfilePicture` in order to use the CoverPicture/ProfilePicture.
2. We can set a .Gif image in the PictureMenuItem to allow animations in the menu.

### ButtonMenuItem:
The ButtonMenuItem view is used as a usual button, it is recommended to use this view when you want to allow the user to communicate with your character.
Here is an example of how to define a ButtonMenuItem:

![MenuGrid-WithButton](https://github.com/ImAliveApp/ImAliveGuide/blob/master/Images/Character%20Menu/MenuGrid-WithButton.png)
```javascript
        let button = new ButtonMenuItem();
        button.InitialX = 0;
        button.InitialY = 0;
        button.Height = 1;
        button.Width = 2;
        button.Name = "button";
        button.Text = "Example";
        button.TextColor = "#FFFFFF";
        button.BackgroundColor = "#F56CA4";
```

In this example, we placed the ButtonMenuItem at (0,0) up to (2,1).

**Properties**:

1. **Static**: InitialX, InitialY, Height, Width, Name.
2. **Dynamic**: Text, TextColor, BackgroundColor.

### ProgressBarMenuItem:
The ProgressBarMenuItem view is used to display progress (x out of y).
This view can be used to show things like Health bar, Mana/Stamina bar, progress bar (of a level or a mission) etc..

Here is an example of how to define a ProgressBarMenuItem:

![MenuGrid-WithProgressBar](https://github.com/ImAliveApp/ImAliveGuide/blob/master/Images/Character%20Menu/MenuGrid-WithProgressBar.png)
```javascript
        let progress = new ProgressBarMenuItem();
        progress.InitialX = 0;
        progress.InitialY = 0;
        progress.Height = 1;
        progress.Width = menuBuilder.getMaxColumns();
        progress.TextColor = "#FFFFFF";
        progress.FrontColor = "#F56CA4";
        progress.BackgroundColor = "#000000";
        progress.Name = "healthProgress";
        progress.Progress = 0;
        progress.MaxProgress = 100;
```

**Properties**:

1. **Static**: InitialX, InitialY, Height, Width, Name.
2. **Dynamic**: TextColor, FrontColor (of the filled part), Background color (unfilled part), Progress (current progress), MaxProgress.

### SwitchMenuItem:
The Switch view is used to display an On/Off property.
This view can be used to allow the user to switch between binary states of your logic.

Here is an example of how to define a SwitchMenuItem:

![MenuGrid-WithCheckBox](https://github.com/ImAliveApp/ImAliveGuide/blob/master/Images/Character%20Menu/MenuGrid-WithCheckBox.png)
```javascript
        let switch= new SwitchMenuItem();
        switch.InitialX = 0;
        switch.InitialY = 0;
        switch.Height = 1;
        switch.Width = 2;
        switch.Name = "checkBox";
        switch.Text = "Checked";
        switch.TextColor = "#FFFFFF";
        switch.FrontColor = "#F56CA4";
        switch.BackgroundColor = "#000000";
        switch.Checked = true;
        switch.UncheckedText = "Unchecked";
```

**Properties**:

1. **Static**: InitialX, InitialY, Height, Width, Name.
2. **Dynamic**: Text (showed when the switch is Checked), UncheckedText, TextColor, FrontColor (color of the switch), BackgroundColor, Checked.

### TextBoxMenuItem:
The TextBoxMenuItem view is used to display text in your menu.

Here is an example of how to define a TextBoxMenuItem:

![MenuGrid-WithTextBox](https://github.com/ImAliveApp/ImAliveGuide/blob/master/Images/Character%20Menu/MenuGrid-WithTextBox.png)
```javascript
        let textBox = new TextBoxMenuItem();
        textBox.InitialX = 0;
        textBox.InitialY = 0;
        textBox.Height = 1;
        textBox.Width = 2;
        textBox.Name = "textBox";
        textBox.Text = "Example";
        textBox.TextColor = "#F56CA4";
        textBox.BackgroundColor = "#000000";
```

In this example, we placed the TextBoxMenuItem at (0,0) up to (2,1).

**Properties**:

1. **Static**: InitialX, InitialY, Height, Width, Name.
2. **Dynamic**: Text, TextColor, BackgroundColor.

### HyperLinkMenuItem:
A HyperLink view that opens a webpage in the browser when clicked.
This view can be used to open a link of your choice.

Here is an example of how to define a HyperLinkMenuItem:

![MenuGrid-WithHyperLink](https://github.com/ImAliveApp/ImAliveGuide/blob/master/Images/Character%20Menu/MenuGrid-WithHyperLink.png)
```javascript
        let hyperLink = new HyperLinkMenuItem();
        hyperLink.InitialX = 0;
        hyperLink.InitialY = 0;
        hyperLink.Height = 1;
        hyperLink.Width = 2;
        hyperLink.TextColor = "#FFFFFF";
        hyperLink.BackgroundColor = "#000000";
        hyperLink.Name = "healthProgress";
        hyperLink.Text = "Example";
        hyperLink.Link = "https://youtu.be/5jXX2M0c_2M"
```

**Properties**:

1. **Static**: InitialX, InitialY, Height, Width, Name.
2. **Dynamic**: TextColor (of the filled part), Background color, Text, Link.

### MenuHeader:
This view is available in every character menu, it holds a cancel button (which turns off the character) and a minimize button (which minimizes the character menu).

Here is an example of how to define the MenuHeader:
```javascript
        let menuHeader = new MenuHeader();
        menuHeader.TextColor = "#ffffff";
        menuHeader.BackgroundColor = "#000000";
```

## Changing dynamic properties:
In order to change dynamic properties outside of the `onConfigureMenuItems` method, we will need to use the MenuManager "setProperty" method.
Here is an example of how to change the TextColor of a predefined TextBoxMenuItem view with its Name property set to "textBox1":
```javascript
        menuManager.setProperty("textBox1", "TextColor", "#555555");
```
The `setProperty` method parameters are:
`(viewName, propertyName, newValue)`.

## Important Notes:
* All of the views in the menu are clickable by the user, once a view is clicked, the `onMenuItemSelected` method (of the IAliveAgent interface) is called with the itemName parameter being the Unique name that you have set to your view during the initialization (in the `onConfigureMenuItems` method).

* All of the values set to the different color properties of the views must be in the 6-HEX-RGB pattern: `#RRGGBB`, failing to provide a color in the correct pattern will result that property to be set to a default color provided by the system.

* Setting incorrect static values to a view will result in that the view will not be added to the Character Menu, i.e setting overlapping views, setting two or more views with the same Name property etc..

* View name property can NOT be set to `menuheader`, as this name is reserved to the MenuHeader.

* `menuBuilder.getMaxColumns()` and `menuBuilder.getMaxRows()` can be used to get the MaxColums and MaxRows count of the character menu grid.