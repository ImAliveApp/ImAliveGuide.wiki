## Prerequisites:
* [ImAlive Application](http://www.google.com)
* [Visual Studio](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community&rel=15)
* [Script template](https://github.com/ImAliveApp/SkeletonTemplate)

### Installation:
1. Download and install visual studio 2017 ([Community Edition](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community&rel=15)).
2. Select Typescript in the installation process:
![select typescript](https://github.com/ImAliveApp/ImAliveGuide/blob/master/Images/typescript_install_option.gif)
3. Download a [Script template](https://github.com/ImAliveApp/ImAliveGuide/wiki/Script-Examples).

The script template is just a normal Visual studio Typescript project, so once you have everything install, you can run the template using Visual studio.

### Architecture
The system is composed of two parts:

1. **The Frontend:** the frontend is responsible for creating your characters (using our website) and displaying all of the available characters in the system (both in the website and the app).
Once you choose a character that you like, the frontend also responsible of running the character and its environment, for more information about the character environment [click here](http://www.google.com).

2. **Backend server:** the backend server is responsible of handling all of the requests from the frontend and keeping the characters files.

A character is composed of two parts:

1. **The character script:** the character script is a script written in Javascript that communicates with the character virtual environment.

2. **Resources:** every character can (and should) have its own resources, that is image and sound files that he can use while he is active.

For example, the character can choose to display an image to the user, or to play a sound from his resources.
