# forMember
The [[createMap|create-map]].forMember function specifies what action has to be performed when mapping a certain destination member. 

Multiple forMember function calls can be [[chained together|advanced:-chaining]]. In most cases, there will be one forMember function call for each destination member; however, it is possible to [[chain|advanced:-chaining]] multiple forMember function calls for one destination member. The actions specified will be performed in a top-to-bottom manner, while the intermediate result is stored and passed through in the options object. unless you specify [[opts.ignore()|create-map-for-member:-ignore]] or [[opts.mapFrom()|create-map-for-member:-map-from]], which will already be executed at configuration time.

## Usage samples
### Constant value
[[createMap|create-map]].forMember function sample to always return a constant value.
```typescript
var constantResult = 2;
automapper
	.createMap(fromKey, toKey)
	.forMember('prop', constantResult);
```

### Function returning a constant value
[[createMap|create-map]].forMember function sample to always return a constant value using a function.
```typescript
var constantResult = 3;
automapper
	.createMap(fromKey, toKey)
	.forMember('prop', () => { return constantResult });
```

### Custom coding using sourceObject and sourcePropertyName
[[createMap|create-map]].forMember function sample to return a value calculated using the source object and property name. 
```typescript
automapper
	.createMap(fromKey, toKey)
	.forMember('prop', (opts: AutoMapperJs.IMemberConfigurationOptions) => { return opts.sourceObject[opts.sourcePropertyName].subProp.value * 2; });
```

### [[Ignore|create-map-for-member:-ignore]] a destination property
[[createMap|create-map]].forMember function sample to [[ignore|create-map-for-member:-ignore]] a property. 
```typescript
automapper
	.createMap(fromKey, toKey)
	.forMember('prop', (opts: AutoMapperJs.IMemberConfigurationOptions) => { opts.ignore(); });
```

### [[Map destination property from another property|create-map-for-member:-map-from]]
[[createMap|create-map]].forMember function sample to [[map a property from another property|create-map-for-member:-map-from]]. 
```typescript
automapper
	.createMap(fromKey, toKey)
	.forMember('prop', (opts: AutoMapperJs.IMemberConfigurationOptions) => { opts.mapFrom('propDiff'); });
```

### [[Chained functions|advanced:-chaining]]
[[createMap|create-map]].forMember [[chained functions|advanced:-chaining]] sample to map a property using a multi-step missile approach. 
```typescript
automapper
	.createMap(fromKey, toKey)
	.forMember('birthday', (opts: AutoMapperJs.IMemberConfigurationOptions) => { opts.mapFrom('birthdayString'); })
	.forMember('birthday', (opts: AutoMapperJs.IMemberConfigurationOptions) => { return new Date(opts.destinationPropertyValue); });
```