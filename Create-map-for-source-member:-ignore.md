# Ignore source properties
It is possible to ignore source properties while mapping using the [[createMap|create-map]].[[forSourceMember|create-map-for-source-member]].ignore function.

```typescript
        // arrange
        var objA = { prop1: 'From A', prop2: 'From A too' };

        var fromKey = '{AD88481E-597B-4C1B-967B-3D700B8BAB0F}';
        var toKey = '{2A6714C4-784E-47D3-BBF4-6205834EC8D5}';

        automapper
            .createMap(fromKey, toKey)
            .forSourceMember('prop1', (opts: AutoMapperJs.ISourceMemberConfigurationOptions) => { opts.ignore(); });

        // act
        var objB = automapper.map(fromKey, toKey, objA);

        // assert
        expect(objB).toEqualData({ prop2: 'From A too' });
```

Tip: it is also possible to get ignorance to work based on a [[condition|create-map-condition]] (it's not a source member option, though).