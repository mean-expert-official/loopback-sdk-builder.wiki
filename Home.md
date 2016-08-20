![LoopBack SDK Builder](https://storage.googleapis.com/mean-expert-images/sdk-builder.jpg)

##LoopBack SDK Builder 2.0 Wiki

Welcome to the [loopback-sdk-builder](https://www.npmjs.com/package/loopback-sdk-builder) Wiki!!!

Here you will be able to find any information related to the sdk builder, from the very first steps like installing it and generating client SDKs to making an advanced use of it.

The LoopBack SDK Builder and its documentation are both maintained by [@johncasarrubias](http://twitter.com/johncasarrubias).

*Follow if you are interested in new modules, updates and tutorials about apis, web, mobile, IoT and more.*

##Current Scope

The [LoopBack SDK Builder v2.0](https://www.npmjs.com/package/loopback-sdk-builder) is currently able to build advanced *Software Development Kits* fully compatibility with [Angular 2](http://angular.io) in its [TypeScript](http://typescriptlang.org) version and able to run in multiple environments like in web, progressive or native mobile applications using either The [Angular CLI](https://cli.angular.io/), [Angular Mobile Toolkit](https://mobile.angular.io/), [Ionic 2](http://ionic.io) or [NativeScript 2](http://nativescript.org).

[Angular Universal](http://universal.angular.io) compatibility is under development and it's planned to be supported by the sdk builder in version **2.1.0**.

Support for other JavaScript frameworks like [ReactJS](https://facebook.github.io/react/) may be implemented after the builder is 100% compatible with any of the [Angular 2](http://angular.io) possible environments, including [Angular Universal](http://universal.angular.io) & [Angular IoT](https://github.com/urish/angular2-iot).

##Features

- Compatible with Angular 2 RC >= 5 and NgModules.
- Backward compatibility with Angular 2 RC < 5.
- Built in LoopBack Authentication.
- Built in Support for LoopBack Query Language [Querying Data](https://docs.strongloop.com/display/public/LB/Querying+data)
- Built in Interfaces and Models.
- Built in API Calls.
- Built in PubSub support for the [loopback-component-pubsub](https://www.npmjs.com/package/loopback-component-pubsub).
- Built in Platform Specific Drivers (Angular2 for web, NativeScript2, ~~Angular Universal~~).
- Built in CLI Tool for builder.
- Built in Logger Service.
- Ability to select which models or methods to generate.
- Ability to point models to different url domains (not global baseUrl)
- IO Heartbeating to avoid disconnections.
- Fully Typed (TypeScript).
- Extendable Models for custom logic.
- Small foot print 100k per generated SDK (Will increase depending on number of models).
