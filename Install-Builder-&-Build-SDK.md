##Installation

The [loopback-sdk-builder](http://npmjs.com/package/loopback-sdk-builder) should be installed using NPM as follows:

````sh
$ cd to/loopback/project
$ npm install --save-dev @mean-expert/loopback-sdk-builder
````

##SDK Builder CLI Tool

The [loopback-sdk-builder](http://npmjs.com/package/loopback-sdk-builder) provides you with a built-in command line tool that allows you to build *Software Development Kits* fully compatible with [Angular 2](http://angular.io) Applications written in [TypeScript](http://typescriptlang.org) Language.

Since [Angular 2](http://angular.io) is able to run in different environments, you will need to configure the [loopback-sdk-builder](http://npmjs.com/package/loopback-sdk-builder) according your environment and the following configuration options.

````text
$ cd to/loopback/project
$ ./node_modules/.bin/lb-sdk

******************************************* LoopBack SDK Builder 2.0 *******************************************

Generate Client SDK for your LoopBack Application.
Usage:
 ./node_modules/.bin/lb-sdk server/server path/to/sdk -d [ng4web | nativescript2] -i [enabled | disabled]

Options:
  -l, --library  Client's library (angular2, react <todo>, ...)                          [default: "angular2"]
  -d, --driver   Platform specific drivers (ng4web, nativescript2, ng2universal <todo>)  [default: "ng4web"]
  -i, --io       Enable PubSub functionality for loopback-component-pubsub               [default: "disabled"]
````

##Generate Angular 2 SDK for Web and Progressive Apps

The default options will create an Angular 2 SDK for Web.

```sh
$ ./node_modules/.bin/lb-sdk server/server.js /path/to/client/sdk
```

Is equivalent to

```sh
$ ./node_modules/.bin/lb-sdk server/server.js /path/to/client/sdk -l angular2 -d ng4web -i disabled
```

##Generate Angular 2 SDK for NativeScript

```sh
$ ./node_modules/.bin/lb-sdk server/server.js /path/to/client/sdk -d nativescript2
```

Is equivalent to

```sh
$ ./node_modules/.bin/lb-sdk server/server.js /path/to/client/sdk -l angular2 -d nativescript2 -i disabled
```

##Enable Real Time Communication

The Angular2 and NativeScript generators currently implement socket connectivity when using [loopback-component-pubsub](https://www.npmjs.com/package/loopback-component-pubsub).

**This version of the SDK Builder works with LoopBack Component PubSub Version 1.0.17 or above.**

#### Requirements
The following package needs to be installed in your client application.

- [nativescript-socket.io](npmjs.com/package/nativescript-socket.io) when using the NativeScript2 version
- [socket.io-client](https://www.npmjs.com/package/socket.io-client) when using the Angular 2 for Web version

To enable you will need to add the `--io enabled` or `-i enabled` flag.

#### Angular 2 for Web 

```sh
$ ./node_modules/.bin/lb-sdk server/server.js /path/to/client/sdk -d ng4web -i enabled
```

#### NativeScript 2

```sh
$ ./node_modules/.bin/lb-sdk server/server.js /path/to/client/sdk -d nativescript2 -i enabled
```

##Recomended Use

Add a script within package.json

```json
{
  "scripts": {
    "build:sdk": "./node_modules/.bin/lb-sdk server/server path/to/ng2-app/src/app/shared/sdk -d [ng4web | nativescript2] -i [enabled | disabled]"
  }
}
```

#### then:

```sh
$ cd to/loopback/project
$ npm run build:sdk
```
