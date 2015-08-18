# Getting started
## What is Arcady AutoMapper?
This is an JavaScript port of the original AutoMapper implementation for .NET (<https://github.com/AutoMapper/AutoMapper>). In line with the original implementation, Arcady AutoMapper uses a fluent configuration API to define an object-object mapping strategy. The ideas for the fluent configuration syntax are based on the [jsAutoMapper implementation](http://johnkalberer.com/2011/08/24/automapper-in-javascript/). 

The pursuit of this implementation is to reach as comparable as possible usage and functionality to the original AutoMapper implementation. For type safety (both for writing and maintaining the AutoMapper source code), Arcady has been implementing this port in TypeScript. All JavaScript files in the repository therefore are TypeScript generated files, mainly here for the [`arcady-automapper` Bower package's](http://bower.io/search/?q=arcady-automapper) sake.

Currently, not all functionality is ported to JavaScript, but more is to come. Feel free to suggest additional features and/or priority.

## Why use Arcady AutoMapper?
Well, an excellent explanation on using AutoMapper can be found on the original project's wiki: <https://github.com/AutoMapper/AutoMapper/wiki/Getting-started>. The Arcady AutoMapper port brings as much as possible of the fine stuff to JavaScript - that's probably why you would want to use this library ;) .

## How do I use Arcady AutoMapper?
You can clone the GitHub library or use the [`arcady-automapper` Bower package](http://bower.io/search/?q=arcady-automapper) to start using this library.

The AutoMapper implementation is created as a Singleton. AutoMapper registers itself on the global scope with the `automapper` variable. Basically, the `automapper` instance offers two public functions:

`automapper.createMap(sourceKey: string, destinationKey: string)`

`automapper.map(sourceKey: string, destinationKey: string, sourceObject: any)`

### automapper.createMap(sourceKey: string, destinationKey: string)
The createMap function registers a mapping profile. AutoMapper by default maps all properties which are equally named and typed in the source and destination object types. Since JavaScript typing is very limited, this implementation by default creates a destination object with identical property names and values as the source object. However, this behaviour can be changed using custom mapping functions. The return type of the createMap function is the IAutoMapperCreateMapChainingFunctions interface, offering the following public functions:

`forMember: (sourceProperty: string, valueOrFunction: any)`

Customize configuration for an individual destination member.

`forSourceMember: (sourceProperty: string, sourceMemberConfigurationFunction: (opts: ISourceMemberConfigurationOptions) => void)`

Customize configuration for an individual source member.

`forAllMembers: (func: (destinationObject: any, destinationPropertyName: string, value: any) => void)`

Customize configuration for all destination members.

`convertUsing: (typeConverterClassOrFunction: any)`

Skip normal member mapping and convert using a custom type converter (instantiated during mapping).

`convertToType: (typeClass: new () => any)`

Specify to which class type AutoMapper should convert. When specified, AutoMapper will create an instance of the given type, instead of returning a new object literal.

More detail about each function will be documented shortly. In the mean time, you could of course have a look at the Jasmine test file, covering all functionality. Also, you can have a look at the samples section at the bottom off this page.

### automapper.map(sourceKey: string, destinationKey: string, sourceObject: any)
After creating the necessary mappings, all there is left to do is actually mapping an object (or array of objects!) to its destination. Here, the map function plays its part.

## Arcady AutoMapper basic sample
Should you want to see all functionality offered by the Arcady AutoMapper implementation, please head over to the Jasmine unit tests covering (almost) every bit of functionality. A basic AutoMapper sample is displayed below:

`var objA = { prop1: 'From A', prop2: 'From A too', prop3: 'Also from A (really)' };`

`automapper`
    `.createMap('sourceType', 'destinationType')`
    `.forMember('prop1', function (opts) { opts.mapFrom("prop2"); })`
    `.forMember('prop2', function (opts) { opts.ignore(); })`
    `.forSourceMember('prop3', function (opts) { opts.ignore(); })`
    `.forMember('prop4', function () { return 12; })`

`var objB = automapper.map('sourceType', 'destinationType', objA);`

`objB` will look as follows:`{ prop1: 'From A too', prop4: 12 }`

Happy coding!

The Arcady devs