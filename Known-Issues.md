![LoopBack SDK Builder](https://storage.googleapis.com/mean-expert-images/sdk-builder.jpg)

This section will list known issues that are not possible to solve in the immediate.

####1.- Real-time Applications Support for IOS in NativeScript
The [@mean-expert/loopback-sdk-builder](https://www.npmjs.com/package/@mean-expert/loopback-sdk-builder) currently use as dependency the open source library: [nativescript-socket.io](https://github.com/naderio/nativescript-socket.io) in which the IOS Support is currently WIP.

More info about this issue [here](https://github.com/mean-expert-official/loopback-sdk-builder/issues/31)

####2.- Deep Barrels won't load when using WebPack
When running Angular 2 in WebPack you may find issues due deeply nested barrels, this issue is not present when using SystemJS. If you face that issue you may not be able to load everything from './shared'.

Example
````js
import { Account, Room } from './shared/sdk/models' // instead of from './shared'
import { AccountApi, RoomApi } from './shared/sdk/services' // instead of from './shared'
````

####3.- Max EventListener Issue when using SQL Databases
This issue comes from the DataSource Juggler when using SQL Databases, since it creates 1 database connection per each model when the SDK Builder explores the system. This issue is out of the SDK Builder Scope and won't affect your client application or generated SDK.

````sh
(node) warning: possible EventEmitter memory leak detected. 11 authentication listeners added. Use emitter.setMaxListeners() to increase limit.
````