***
> **For the video guide, please [click here](www.google.com)**

***
```
interface ISpeechToTextManager {
    isSpeechRecognitionAvailable(): boolean;
    startSpeechRecognition(): void;
    stopSpeechRecognition(): void;
    setSpeechLanguage(language: string): void;
};
```

## Responsibility
The [Speech To Text Manager](https://github.com/hay12396/SkeletonTemplate/blob/master/SkeletonTemplate/AliveInterfaces/ISpeechToTextManager.ts)  responsibility is to transform a speech made by the user to text that you can process.

## Methods:
1. `isSpeechRecognitionAvailable`: Checks if there is a speech recognition engine available on the phone.
2. `startSpeechRecognition`: Starts the speech recognition process.
3. `stopSpeechRecognition`: Ends the speech recognition process.
4. `setSpeechLanguage`: Sets the speech recognition language.

## Going deeper:
### startSpeechRecognition:
`startSpeechRecognition` will start the speech recognition process, this will create a short window (up to 10 seconds) in which the microphone will be turned on and the recognition engine will capture and try to trasnform the speech to text.

### stopSpeechRecognition:
`stopSpeechRecognition` will stop the speech recognition process, even if the speech window is not closed yet.

### setSpeechLanguage:
`setSpeechLanguage("en-us") will configure the speech engine to try and undestand the spoken language as English, this method accepts languages in the [ISO](https://msdn.microsoft.com/en-us/library/ee825488(v=cs.20).aspx) form.

## Use cases (ideas):
* You can use this manager to allow the user to literally speak to your character.

## Important Notes:
* The speech recognition engine is not available in every phone, if you use the `startSpeechRecognition` method in a phone that doesn't have this feature available, the system will deny the request.

* Attempting to set the speech language using a language in an incorrect form will result with the system denying the request.