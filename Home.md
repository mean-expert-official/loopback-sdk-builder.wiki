![LoopBack SDK Builder](https://storage.googleapis.com/mean-expert-images/sdk-builder.jpg)

##LoopBack SDK Builder 2.0 Wiki

Welcome to the [@mean-expert/loopback-sdk-builder](https://www.npmjs.com/package/@mean-expert/loopback-sdk-builder) Wiki!!!

Here you will be able to find any information related to the sdk builder, from the very first steps like installing it and generating client SDKs to making an advanced use of it.

The LoopBack SDK Builder and its documentation are both maintained by [@johncasarrubias](http://twitter.com/johncasarrubias).

*Follow if you are interested in new modules, updates and tutorials about apis, web, mobile, IoT and more.*

##Why LoopBack SDK Builder

I'm pretty sure that anyone coming from JavaScript to [Angular 2] and [TypeScript] should think at least for one moment something like:

*Oh geez!!! Now I need to spend more development time creating interfaces and all that [TypeScript] crap, instead of being coding cool amazing things as I'm used to using only JavaScript.*

**Well, I feel you!!!** And that is why the [@mean-expert/loopback-sdk-builder](https://www.npmjs.com/package/@mean-expert/loopback-sdk-builder) is the right option, because lets face it; JavaScript is full of bugs that are found during execution time.

*Maybe in production?....
[Cough Cough]*

[TypeScript] is the answer for that huge problem but the [@mean-expert/loopback-sdk-builder](https://www.npmjs.com/package/@mean-expert/loopback-sdk-builder) is the solution for building the annoying part of TypeScript that lets you focus in what really matters.

*Hey wait, but... That is all?* Of course not!!! That's only the very beginning, now that you can forget about wasting time replicating all your models in your client application, there are a bunch of features that you can take advantage of.

##Features

- Support for Angular 2 (Final API w/ NgModules & Backwards compatibility < RC5).
- Support for TypeScript (Fully Typed).
- Built in Interfaces and Models.
- Extendable Models for [custom logic](https://github.com/mean-expert-official/loopback-sdk-builder/wiki/6.-Extending-Client-Models).
- Enables Publish Subscribe (PubSub) Support for Real-Time Applications
[loopback-component-realtime](https://www.npmjs.com/package/@mean-expert/loopback-component-realtime)
- Enables Server Sent Events (SSE) for Real-Time Applications
- **NEW!!!** [FireLoop Implementation](https://github.com/mean-expert-official/loopback-sdk-builder/wiki/8.-(NEW)-FireLoop-API)
- **NEW!!!** [Real-Time IO Module](https://github.com/mean-expert-official/loopback-sdk-builder/wiki/9.-(NEW)-IO-Module)
- Built in LoopBack Authentication.
- Built in Support for LoopBack Query Language [Querying Data](https://docs.strongloop.com/display/public/LB/Querying+data)
- Built in API Servics.
- Built in Platform Specific Drivers (Angular2 for Web & Progressive Apps, NativeScript2, [~~Angular Universal~~](https://github.com/mean-expert-official/loopback-sdk-builder/issues/36)).
- Built in CLI Tool for builder.
- Built in Logger Service.
- Blacklist mechanism to select which models or methods generate.
- Ability to point models to different url domains (not global baseUrl)
- IO Heartbeating to avoid disconnections.
- Small foot print 100k per generated SDK (Will increase depending on number of models).

##Current Scope

The [LoopBack SDK Builder v2.0](https://www.npmjs.com/package/loopback-sdk-builder) is currently able to build advanced *Software Development Kits* fully compatibility with [Angular 2] in its [TypeScript] version and able to run in multiple environments like in web, progressive or native mobile applications using either The [Angular CLI](https://cli.angular.io/), [Angular Mobile Toolkit](https://mobile.angular.io/), [Ionic 2](http://ionic.io) or [NativeScript 2](http://nativescript.org).

[Angular Universal](http://universal.angular.io) compatibility is under development and it's planned to be supported by the sdk builder in version **2.1.0**.

Support for other JavaScript frameworks like [ReactJS](https://facebook.github.io/react/) may be implemented after the builder is 100% compatible with any of the [Angular 2](http://angular.io) possible environments, including [Angular Universal](http://universal.angular.io) & [Angular IoT](https://github.com/urish/angular2-iot).


[Angular 2]: http://angular.io
[TypeScript]: http://typescriptlang.org
