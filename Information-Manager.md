```javascript
interface IInformationManager {
    getUserInformation(): IUserInformation;
    getDownloadedCharacters(): Array<ICharacter>;
}
```

## Responsibility
The [Information manager](https://github.com/ImAliveApp/SkeletonTemplate/blob/master/SkeletonTemplate/AliveInterfaces/IInformationManager.ts)  responsibility is to allow your character to get information about the user (Full name, Id) and global information such as what characters are downloaded on the user device.

## Methods:
1. `getUserInformation`: Get information about the [user](https://github.com/ImAliveApp/SMSReaderCharacter/blob/master/SMSReaderCharacter/AliveEnvironmentObjects/IUserInformation.ts).
2. `getDownloadedCharacters`: Get the list of [characters](https://github.com/ImAliveApp/SMSReaderCharacter/blob/master/SMSReaderCharacter/AliveEnvironmentObjects/ICharacter.ts) that the user downloaded to his device.


## Going deeper:
### getUserInformation:
`getUserInformation` will return an [object](https://github.com/ImAliveApp/SMSReaderCharacter/blob/master/SMSReaderCharacter/AliveEnvironmentObjects/IUserInformation.ts) holding information about the user.

### getDownloadedCharacters:
`getDownloadedCharacters` will return the list of downloaded characters.


## Use cases (ideas):
* You should use this manager to create personal messages to the user (approach the user by his Full name).