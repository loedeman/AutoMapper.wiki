[![NPM version][npm-image]][npm-url] [![Build Status][travis-image]][travis-url] [![Coverage Status][coveralls-image]][coveralls-url]

Welcome to the AutoMapperTS wiki! AutoMapperTS is a convention-based object-object mapper in JavaScript, based on the syntax of the [AutoMapper .NET library](https://github.com/AutoMapper/AutoMapper). 

In line with the original implementation, AutoMapperTS uses a fluent configuration API to define an object-object mapping strategy. The pursuit of this implementation is to reach as comparable as possible usage and functionality to the original AutoMapper implementation. For type safety (both for writing and maintaining the AutoMapper source code), this library port has been implemented in TypeScript. All JavaScript files in the repository therefore are TypeScript generated files, mainly here for our Bower and NPM package's sake (resp. http://bower.io/search/?q=automapper-ts and https://www.npmjs.com/package/automapper-ts).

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
AutoMapperTS is registered as a Bower package, named [`automapper-ts`](http://bower.io/search/?q=automapper-ts). AutoMapperTS is also registered as an NPM package, named [`automapper-ts`](https://www.npmjs.com/package/automapper-ts).

[![automapper-ts @ npmjs.com](https://nodei.co/npm/automapper-ts.png?downloads=true&downloadRank=true&stars=true)](https://www.npmjs.com/package/automapper-ts)


Happy coding!

[npm-url]: https://npmjs.org/package/automapper-ts
[npm-image]: https://img.shields.io/npm/v/automapper-ts.svg?style=flat-square

[travis-url]: http://travis-ci.org/loedeman/AutoMapper
[travis-image]: https://img.shields.io/travis/loedeman/AutoMapper/master.svg?style=flat-square

[coveralls-url]: https://coveralls.io/r/loedeman/AutoMapper
[coveralls-image]: https://img.shields.io/coveralls/loedeman/AutoMapper/master.svg?style=flat-square