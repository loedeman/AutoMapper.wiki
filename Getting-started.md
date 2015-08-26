# Getting started
## What is Arcady AutoMapper?
This is an JavaScript functionality port of the original [AutoMapper implementation for .NET](https://github.com/AutoMapper/AutoMapper). In line with the original implementation, Arcady AutoMapper uses a fluent configuration API to define an object-object mapping strategy. The basic idea of the fluent configuration syntax implementation are based on the [jsAutoMapper implementation](http://johnkalberer.com/2011/08/24/automapper-in-javascript/). 

The pursuit of this implementation is to reach a look-and-feel which is as comparable as possible to the original AutoMapper implementation. For type safety (both for writing and maintaining the AutoMapper source code), Arcady have been implementing this port in TypeScript. All JavaScript files in the repository therefore are TypeScript generated files, mainly here for sake of the [`arcady-automapper` Bower package](http://bower.io/search/?q=arcady-automapper).

A lot of functionality is implemented in JavaScript. Feel free to suggest additional features and/or priority. Should there be an issue with the current implementation, please let us know!

## Why use Arcady AutoMapper?
Well, an excellent explanation on using AutoMapper can be found on the [original project's wiki](https://github.com/AutoMapper/AutoMapper/wiki/Getting-started). The Arcady AutoMapper port brings as much as possible of the fine stuff to JavaScript - that's probably why you would want to use this library ;) .

## How do I use Arcady AutoMapper?
You can clone the GitHub library or use the [`arcady-automapper` Bower package](http://bower.io/search/?q=arcady-automapper) to start using this library.

The AutoMapper implementation is created as a Singleton. AutoMapper registers itself on the global scope with the `automapper` variable. The `automapper` instance offers three public functions:

```typescript
automapper
    .initialize(configFunction: (config: IConfiguration) => void): void;`
automapper
    .createMap(sourceKey: string, destinationKey: string);
automapper
    .map(sourceKey: string, destinationKey: string, sourceObject: any);
```

### [[automapper.initialize|initialize]]
The [[initialize]] function initializes the mapper with the supplied configuration. The function takes a single configuration function as parameter. This configuration function is called by the library, providing an IConfiguration object. This object discloses the following main functionality:

```typescript
addProfile(profile: IProfile): void;
createMap(sourceKey: string, destinationKey: string): IAutoMapperCreateMapChainingFunctions;
```

Find out more about each function by following its link:
* [[addProfile|advanced-profiles]]
* [[createMap|create-map]]

### [[automapper.createMap|create-map]]
The [[createMap|create-map]] function registers a mapping profile. AutoMapper by default maps all properties which are equally named and typed in the source and destination object types. Since JavaScript typing is very limited, this implementation by default creates a destination object with identical property names and values as the source object. However, this behaviour can be changed using custom mapping configuration.

The return type of the [[createMap|create-map]] function is the IAutoMapperCreateMapChainingFunctions interface, offering the following public functions:

```typescript
forMember: (sourceProperty: string, valueOrFunction: any);
forSourceMember: (sourceProperty: string, sourceMemberConfigurationFunction: (opts: ISourceMemberConfigurationOptions) => void);
forAllMembers: (func: (destinationObject: any, destinationPropertyName: string, value: any) => void);
convertUsing: (typeConverterClassOrFunction: any);
convertToType: (typeClass: new () => any);
```

Find out more about each function by following its link:
* [[forMember|create-map-for-member]]
* [[forSourceMember|create-map-for-source-member]]
* [[forAllMembers|create-map-for-all-members]]
* [[convertUsing|create-map-convert-using]]
* [[convertToType|create-map-convert-to-type]]

All functionality is tested using Jasmine unit tests. In case you are wondering about an undocumented piece of functionality, you could of course have a look at the Jasmine test files, covering all functionality. Also, you can have a look at the samples section at the bottom of this page.

### [[automapper.map|map]]
After creating the necessary mappings, all there is left to do is actually mapping an object (or array of objects) to its destination. Here, the map function plays its part.

## Arcady AutoMapper basic sample
Should you want to see all functionality offered by the Arcady AutoMapper implementation, please head over to the Jasmine unit tests covering (almost) every bit of functionality. A basic AutoMapper sample is displayed below:

```typescript
var objA = { prop1: 'From A', prop2: 'From A too', prop3: 'Also from A (really)' };

automapper
    .createMap('sourceType', 'destinationType')
    .forMember('prop1', function (opts) { opts.mapFrom('prop2'); })
    .forMember('prop2', function (opts) { opts.ignore(); })
    .forSourceMember('prop3', function (opts) { opts.ignore(); })
    .forMember('prop4', function () { return 12; })

var objB = automapper.map('sourceType', 'destinationType', objA);
```
`objB` will look as follows (represented using JSON):
```json
{
  "prop1": "From A too", 
  "prop4": 12 
}
```

Happy coding!

The Arcady devs