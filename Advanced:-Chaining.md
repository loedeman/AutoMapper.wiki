# Advanced topic: Chaining
Chaining, also often referred to as 'Fluent API functionality', is a technique where each function returns (a flavor) itself to enable method chaining using only dots between chained statements. Arcady AutoMapper provides chaining support in a couple of situations.

## Mapping configuration (createMap)
The return type of the createMap function is the [[IAutoMapperCreateMapChainingFunctions interface|advanced:-chaining]], offering public functions displayed below. Key fact in this scenario is that each function returns the same interface to enable chaining.

```typescript
forMember: (sourceProperty: string, valueOrFunction: any) => IAutoMapperCreateMapChainingFunctions;
forSourceMember: (sourceProperty: string, sourceMemberConfigurationFunction: (opts: ISourceMemberConfigurationOptions) => void) => IAutoMapperCreateMapChainingFunctions;
forAllMembers: (func: (destinationObject: any, destinationPropertyName: string, value: any) => void) => IAutoMapperCreateMapChainingFunctions;
convertToType: (typeClass: new () => any) => IAutoMapperCreateMapChainingFunctions;
convertUsing: (typeConverterClassOrFunction: any) => void;
withProfile: (profileName: string) => void;
```

Please notice that the [[convertUsing|create-map-convert-using]] and [[withProfile|advanced:-profiles]] functions do not return the IAutoMapperCreateMapChainingFunctions interface (they are void, instead) and as a result of that will stop the chain (by purpose).

Find out more about each function by following its link:
* [[forMember|create-map-for-member]]
* [[forSourceMember|create-map-for-source-member]]
* [[forAllMembers|create-map-for-all-members]]
* [[convertToType|create-map-convert-to-type]]
* [[convertUsing|create-map-convert-using]]
* [[withProfile|advanced:-profiles]]

```typescript
automapper
    .createMap(sourceKey, destinationKey)
    .forMember('ageOnId', (opts: AutoMapperJs.IMemberConfigurationOptions) =>opts.ignore())
    .forMember('age', (opts: AutoMapperJs.IMemberConfigurationOptions) =>opts.mapFrom('proclaimedAge'))
    .convertToType(BeerBuyingYoungster)
    .withProfile('ValidatedAgeMappingProfile');
```