## Prerequisites:
* [ImAlive Application](http://www.google.com)
* [Visual Studio](https://www.visualstudio.com/)
* [Typescript](https://www.microsoft.com/en-us/download/details.aspx?id=48593)
* [Code template](https://github.com/hay12396/CharacterTemplate)
* An Android phone (for testing purposes)

### Installation:
1. Download and install any version of visual studio.
2. Download and install Typescript.
3. Download a code template.

The code template is just a normal Visual studio Typescript project, so once you have everything install, you can run the template using Visual studio.

### Architecture
The system is composed of two parts:

1. **The Frontend:** the frontend is responsible for creating your characters (using our website) and displaying all of the available characters in the system (both in the website and the app).
Once you choose a character that you like, the frontend also responsible of running the character and its environment.

For more information about the character environment [click here](http://www.google.com).

2. **Backend server:** the backend server is responsible of handling all of the requests from the frontend and keeping the characters fil
es.

A character is composed of two parts:

1. **The character code:** the character code is a code written in Javascript that communicate with the character virtual environment.

2. **Resources:** every character can (and should) have its own resources, that is images and sound files that he can use while running.

For example, while running, the character can choose to display an image to the user, or to play a sound from his resources.
