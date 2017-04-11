```javascript
interface ITextToSpeechManager {
    setLanguage(language: string): void;
    say(textToSay: string): void;
    setPitch(pitch: number): void;
    setSpeechRate(speechRate: number): void;
    setVoice(index: number): void;
    stopSpeaking(): void;
    getMaxSpeechInputLength(): number;
    getVoices(): IVoice[];
    getCurrentVoice(): IVoice;
    isSpeaking(): boolean;
    isAvailable(): boolean;
};
```

## Responsibility
The [Text To Speech manager](https://github.com/hay12396/SkeletonTemplate/blob/master/SkeletonTemplate/AliveInterfaces/ITextToSpeechManager.ts)  responsibility is to allow your character to literally speak to the user, by transforming premade text of your character to voice.

## Methods:
1. `setLanguage`: Set the language of the TTS engine, this method accepts languages in the [ISO 639-2](https://www.loc.gov/standards/iso639-2/php/code_list.php) format, once a language is set, the system will do it's best to set a voice of that language aswell.
2. `say`: Starting the TTS engine, this method accepts a string message to say.
3. `setPitch`: Sets the pitch level of the TTS, 1.0 is the normal pitch, lower values lower the tone of the synthesized voice, greater values increase it.
4. `setSpeechRate`: Sets the speech rate of the TTS, 1.0 is the normal speech rate, lower values slow down the speech (0.5 is half the normal speech rate), greater values accelerate it (2.0 is twice the normal speech rate).
5. `setVoice`: Sets the voice of the TTS (from pre-defined voices on the user phone).
6. `stopSpeaking`: Stops the TTS current speaking session.
7. `getMaxSpeechInputLength`: Get the maximum message length that the TTS engine can say.
8. `getVoices`: Get the voices that are installed on the user phone.
9. `getCurrentVoice`: Get the current voice that the TTS uses.
10. `isSpeaking`: Checks whether or not the TTS engine is saying something right now.
11. `isAvailable`: Checks whether or not the TTS engine is available on the user phone.

## Going deeper:
### getVoices:
`getVoices` will return the list of available voices on the phone.

### setVoice:
`setVoice(voiceIndex)` will set the TTS voice to the voice with that index in the available voice list.

### getMaxSpeechInputLength:
`getMaxSpeechInputLength` will returns an integer number indicating how long the message that we set in the `say` method can be.

## Use cases (ideas):
* You should use this manager to literally speak to the user.

* You should manipulate the TTS voice (using the `setPitch` and `setSpeechRate` methods) to create a more unique experience to the user.

## Important Notes:
* Attempting to set a language in an incorrect format will result with the system denying the request.

* Attempting to use `say` with a message that its length is greater than the `getMaxSpeechInputLength` will result with the system denying the request.

* Attempting to use the TTS engine in a phone that doesn't have TTS available will result with the system denying the request, so make sure that the TTS engine is available (using the `isAvailable` method) before using it.

## References:
Click [here](https://developer.android.com/reference/android/speech/tts/TextToSpeech.html) for more information.