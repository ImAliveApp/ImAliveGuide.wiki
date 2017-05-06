
***
> **For the video guide of how to build the character script, please [click here](https://youtu.be/PUvFkFpDUiQ)**

> **For the video guide of how to upload the character script, please [click here](https://youtu.be/M-h4qE4alcU)**
***

Once you are done writing the script, you need to build the project and link the new script to your character, to do that, please follow this steps:

1. **Build the project**: in your character project (in visual studio), click "Build" button at the top of the page, and select the "Build solution" option.

2. **Locate your script**: Go to the project directory, and look for the "minified" sub-directory, inside you will find a file called "bundled" (might also be "bundled.js")

3. **Upload your script**: Go to the page of your character in the website, click the "Change script" button at the left-top of the page, select your script and click "Save".

Thats it! your script  is now linked to your character, users that will download/update your character will have the new script now.

## Important Notes:
* Because of a bug in the Typescript environment, all inheritance classes must be written in the same file, where if class **A** is a subclass of class **B**, it **MUST** be written below class **B** in the file.