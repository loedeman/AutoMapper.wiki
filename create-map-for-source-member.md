# forSourceMember
The [[createMap|create-map]].forSourceMember function specifies what action has to be performed when mapping a certain source member.

### [[Ignore|create-map-for-source-member:-ignore]] a source property
[[createMap|create-map]].forSourceMember function sample to [[ignore|create-map-for-source-member:-ignore]] a source property. 
```typescript
automapper
	.createMap(fromKey, toKey)
	.forSourceMember('prop', (opts: AutoMapperJs.ISourceMemberConfigurationOptions) => { opts.ignore(); });
```

### Provide a custom value for a source property
[[createMap|create-map]].forSourceMember function sample to provide a custom value for a source property. Probably, this is not very useful; it should slow down the libray if we should try to prevent this functionality, so let's allow it for now - please inform us if you find business value in this functionality ;) ...
```typescript
automapper
    .createMap(fromKey, toKey)
    .forSourceMember('prop1', (opts: AutoMapperJs.ISourceMemberConfigurationOptions) => { return 'Yeah!'; });
```