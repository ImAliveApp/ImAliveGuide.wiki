```javascript
interface IDatabaseManager {
    saveObject(key: string, value: string): boolean;
    isObjectExist(key: string): boolean;
    getObject(key: string): string;
};
```

## Responsibility
The [Database Manager](https://github.com/ImAliveApp/SkeletonTemplate/blob/master/SkeletonTemplate/AliveInterfaces/IDatabaseManager.ts)  responsibility is to allow you to save and retrieve information locally.

## Methods:
1. `saveObject`: Allows you to save an object to the local database.
2. `isObjectExist`: Allows you to check if an object exists in the local database.
3. `getObject`: Allows you to get an object from the local database.

## Going deeper:
### saveObject:
`saveObject("myKey", "myValue")` will save an object in the local database, the object key will be "myKey" and the object value will be "myValue".

### isObjectExist:
`isObjectExist("myKey")` will return true if there is an object that its key is "myKey" in the local database.

### getObject:
`getObject("myKey")` will return the object that its key is "myKey" from the local database, if the object does not exist, the method returns a null.

## Use cases (ideas):
* You can use this manager to keep track of the user progress through your character, i.e if you implemented some kind of levels, you can keep the user level in the local database.

* You can use this manager to locally save information about the user (his country, system language etc..) for further use.

## Important Notes:
* The local database is a key-value database, every save to the database will require you to supply a key and a value and any get request will require you to supply the key that is associate with the object.

* The maximum amount of objects that you can save is 100.

* The maximum length of an object that you can save is 1000 characters.

* The keys in the database are unique, if you will try to save two objects with the same key, an override will occur.

* If you wish to save more complicated objects, please use the built it method `JSON.stringify` to create a JSON representation of you object and than save it, you can use the built it `JSON.parse` method to transform him to a normal object later.