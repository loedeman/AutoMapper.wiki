# forMember
Documentation yet to come.

[[createMap|create-map]].forMember function sample to always return a constant value.
```typescript
var constantResult = 2;
automapper
	.createMap(fromKey, toKey)
	.forMember('prop', constantResult);
```

[[createMap|create-map]].forMember function sample to always return a constant value using a function.
```typescript
var constantResult = 3;
automapper
	.createMap(fromKey, toKey)
	.forMember('prop', () => { return constantResult });
```

[[createMap|create-map]].forMember function sample to return a value calculated using the source object and property name. 
```typescript
automapper
	.createMap(fromKey, toKey)
	.forMember('prop', (opts: AutoMapperJs.IMemberConfigurationOptions) => { return opts.sourceObject[opts.sourcePropertyName].subProp.value * 2; });
```

[[createMap|create-map]].forMember function sample to [[ignore|create-map-for-member:-ignore]] a property. 
```typescript
automapper
	.createMap(fromKey, toKey)
	.forMember('prop', (opts: AutoMapperJs.IMemberConfigurationOptions) => { opts.ignore(); });
```
[[createMap|create-map]].forMember function sample to [[map a property from another property|create-map-for-member:-map-from]]. 
```typescript
automapper
	.createMap(fromKey, toKey)
	.forMember('prop', (opts: AutoMapperJs.IMemberConfigurationOptions) => { opts.mapFrom('propDiff'); });
```
[[createMap|create-map]].forMember [[chained functions|advanced:-chaining]] sample to map a property using a multi-step missile approach. 
```typescript
automapper
	.createMap(fromKey, toKey)
	.forMember('birthday', (opts: AutoMapperJs.IMemberConfigurationOptions) => { opts.mapFrom('birthdayString'); })
	.forMember('birthday', (opts: AutoMapperJs.IMemberConfigurationOptions) => { return new Date(opts.destinationPropertyValue); });
```