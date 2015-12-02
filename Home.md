Welcome to the AutoMapperTS wiki! AutoMapperTS is a convention-based object-object mapper in JavaScript, based on the syntax of the [AutoMapper .NET library](https://github.com/AutoMapper/AutoMapper). 

In line with the original implementation, AutoMapperTS uses a fluent configuration API to define an object-object mapping strategy. The pursuit of this implementation is to reach as comparable as possible usage and functionality to the original AutoMapper implementation. For type safety (both for writing and maintaining the AutoMapper source code), this library port has been implemented in TypeScript. All JavaScript files in the repository therefore are TypeScript generated files, mainly here for our Bower and NPM package's sake (resp. http://bower.io/search/?q=arcady-automapper and https://www.npmjs.com/package/arcady-automapper).

Feel free to suggest additional features and/or priority for resolving issues. You are more than welcome to file a pull request ;) ...

AutoMapperTS supports the following platforms:

* TypeScript
* JavaScript

Are you new to AutoMapper? Please check out the [[Getting started]] page or the rest of this Wiki.

## Samples
The source code contains nearly 100% unit tests for all of the features listed above. To view the unit tests, browse the [source code](https://github.com/loedeman/AutoMapper/tree/master/test/tests).

You can also run the configuration samples:
* locally, after cloning this repository;
* directly from GitHub, using the [configuration samples page url](https://rawgit.com/loedeman/AutoMapper/master/samples/index.html).

## Housekeeping
AutoMapperTS is registered as a Bower package, named [`arcady-automapper`](http://bower.io/search/?q=arcady-automapper). AutoMapperTS is also registered as an NPM package, named [`arcady-automapper`](https://www.npmjs.com/package/arcady-automapper).

Happy coding!
