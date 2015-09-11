# convertToType
By default, the Arcady AutoMapper implementation creates an empty object literal when converting a source object to a destination. This somewhat looks like (pseudocode):

```typescript
var a = { prop: 'Value' };
automapper.map((src: string, dst: string, srcObj: any) => {
  var dstObj = {};
  for (var prop in srcObj) {
    dstObj[prop] = srcObj[prop];
  }
});
```

The [[createMap|create-map]].convertToType function specifies which destination object should be constructed (using the new() keyword) when mapping a certain source object to its destination counterpart. This makes it possible use inherited functions from base objects, verification if an object is an instance of a certain type (and even more sweetness, I assume). The functionality looks like (pseudocode):

```typescript
var a = { prop: 'Value' };
automapper.map((src: string, dst: string, srcObj: any) => {
  // create empty destination object.
  var destinationObject = destinationTypeClass ? new destinationTypeClass() : {};
  // ...
});
```