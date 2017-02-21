# The Character Code:

There code of the character is written in Javascript, and its purpose is to communicate with the environment that the application provides.
Once the character code is initialized, it receives objects from the environment and he can use this objects to communicate back and forth with the environment.

## Interface System:
Every object in the environment is represented by an interface where the interface tells us what actions can we take with that object.
For example, 

## Managers:
The environment that the application provides is composed of many sub-domains, where each sub-domain has its own role, for example, we have a local databse sub-domain that its role is to allow characters to save information locally.
A manager is an object that controlls a sub-domain, through this object we can perform actions and obtain information that is related to that sub-domain.

`
interface IDatabaseManager {

    saveObject(key: string, value: string): boolean;

    isObjectExist(key: string): boolean;

    getObject(key: string): string;

};
`

For example, we have a Database Manager object that allow us to save and retrieve information from the local database.

 
