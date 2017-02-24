***
> **For the video guide, please [click here](www.google.com)**

***
```
interface IResourceManager {
    getResourceByName(resourceName: string): IAliveResource;
    getAllResources(): IAliveResource[];
};
```

## Responsibility
The [Resource Manager](https://github.com/hay12396/SkeletonTemplate/blob/master/SkeletonTemplate/AliveInterfaces/IResourceManager.ts)  responsibility is to get reference to all of your resources.

## Methods:
1. `getResourceByName`: Allows you to get a reference to a resource by its name.
2. `getAllResources`: Allows you to get a reference to all of your resources.

## Going deeper:
### getResourceByName:
`getResourceByName("myResourceName.mp3")` will return a reference to a resource named `myResourceName.mp3`.

### getAllResources:
`getAllResources()` will return an array that contains references to all of your resources.

**Note**: Both methods return objects that implements the [IAliveResource interface](https://github.com/hay12396/SkeletonTemplate/blob/master/SkeletonTemplate/AliveClasses/IAliveResource.ts).

## Use cases (ideas):
* You can use the `getResourceByName` method to get a reference to a specific resource that you want, and check his properties to see if it fits your need.

* You can use the `getAllResources` method to get references to all of your resources and arrange them by their categories, you will than can randomly activate a resource for a given category (widely used by characters when activating resources that are related to phone events).

## Important Notes:
* Attempting to get an access to a resource using the method `getResourceByName` with an incorrect name, will return a null value.

* When calling a resource by its name, make sure to supply the file extension as well.