# automapper.initialize
The initialize function initializes the mapper with the supplied configuration. The function takes a single configuration function as parameter. This configuration function is called by the library, providing an IConfiguration object. This object discloses the following main functionality:

```typescript
addProfile(profile: IProfile): void;
createMap(sourceKey: string, destinationKey: string): IAutoMapperCreateMapChainingFunctions;
```

Find out more about each function by following its link:
* [[addProfile|advanced-profiles]]
* [[createMap|create-map]]