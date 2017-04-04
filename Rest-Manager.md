```javascript
interface IRestManager {
    verifyUserIdentity(): void;
    postObject(path: string, json: string): void;
    getObject(path: string): void;
}
```

## Responsibility
The [Rest Manager](https://github.com/hay12396/SkeletonTemplate/blob/master/SkeletonTemplate/AliveInterfaces/IRestManager.ts)  responsibility is to perform GET/POST operations against your server.

## Methods:
1. `verifyUserIdentity`: Starts the user verification process in our servers.
2. `getObject`: Performs a GET operation against your server.
3. `postObject`: Performs a POST operation against your server.


## Going deeper:

### verifyUserIdentity:

`verifyUserIdentity()` this is an async method, it will start the user verification process in our servers, this will allow character creators to verify the identity of the user that is running their character and sync him to the correct data in their servers.

Once this method is called, you will receive a token via the `onResponseReceive` method of the [IAliveAgent interface](https://github.com/ImAliveApp/SkeletonTemplate/blob/master/SkeletonTemplate/AliveInterfaces/IAliveAgent.ts).

You will than need to:
1. Send this token to your server (using `postObject()`).

2. Send this token and the id of your character from your server to the `VerifyUserIdentityToken` endpoint in our servers.

**Example:** 

`https://link.com/api/VerifyUserIdentityToken/[CHARACTER ID HERE]` + the token in the body of the message.

**Note:** 

Please verify that the phone is connected to the internet before calling this method, you can do so by calling the`configurationManager.isInternetConnected()` method.

### getObject:

`getObject("http://PathToGet.com/value")` will perform a GET operation against that path.

### postObject:

`postObject("http://PathToPost.com/value", "JsonedValue")` will perform a POST operation against that path, the JsonedValue will be available through the request body.

**Note**:

As both GET/POST operations are async, once your server will finish processing the request and the application will recieve its reply, the `onResponseReceived` method (of the IAliveAgent interface) will be called with the results.

## Use cases (ideas):
* You can use this manager to sync settings information between your character and your server, i.e you can return certain value from your end-point that will indicate that the character needs to act in a certain way.

* You can use this manager to implement a non-local database, save the progress of the user in your server.

## Important Notes:
* The `postObject` method allows you to send only one object in the request body, if you wish to send complicated objects, please use the built it `JSON.stringify` to make a JSON out of it first.

* Objects returned by the rest manager will most likely be in a JSON form, to parse them in the script use the `JSON.parse` method.

* Both operations are possible only if the user is connected to the internet, so before you perform any operation please ensure that first (using the [Configuration manager](https://github.com/hay12396/ImAliveGuide/wiki/Configuration-Manager)).

* The user can choose to disable the permission of characters to access the internet, you can check whether or not it disabled by going through the disabled permissions in the onStart method (of the IAliveAgent interface) looking for the `"INTERNET"` string.