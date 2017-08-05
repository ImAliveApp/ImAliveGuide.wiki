## Prerequisites:
* [ImAlive Application](http://www.google.com)
* [Visual Studio](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community&rel=15)
* [Script template](https://github.com/ImAliveApp/SkeletonTemplate)

### Installation:
1. Download and install Visual Studio 2017 ([Community Edition](https://www.visualstudio.com/thank-you-downloading-visual-studio/?sku=Community&rel=15)).
2. Select a Typescript in the installation process:
![select typescript](https://github.com/ImAliveApp/ImAliveGuide/blob/master/Images/typescript_install_option.gif)
3. Download a [Script template](https://github.com/ImAliveApp/ImAliveGuide/wiki/Script-Examples).

The script template is just a normal Visual Studio Typescript project, so once you have everything installed, you can run the template using Visual Studio.

### Architecture
The system is composed of two parts:

1. **The Frontend:** the frontend is responsible for creating your characters (using our website) and displaying all of the available characters in the system (both in the website and the app).
Once you choose a character that you like, the frontend is also responsible for running the character and it's environment. For more information about the character environment [click here](http://www.google.com).

2. **Backend server:** the backend server is responsible for handling all of the requests from the frontend, keeping the character's files.

A character is composed of two parts:

1. **The character script:** the character script is a script written in Javascript that communicates with the character's virtual environment.

2. **Resources:** every character can (and should) have it's own resources, those are the image and sound files that the character can use while he is active, for example, the character can choose to display an image or play a sound to the user from his resources.
