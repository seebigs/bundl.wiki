- [Install](#install)
- [Root Methods](#root-methods)
  - [args](#args)
  - [load](#load)
  - [run](#run)
  - [task](#task)
  - [shell](#shell)
- [Adding Targets](#)
  - [bundl(...)](#)
  - [add](#)
  - [merge](#)
- [Iterating Resources](#)
  - [one](#)
  - [all](#)
  - [forEach](#)
- [Accessing Resources](#)
  - [getChangeMap](#)
  - [getResources](#)
  - [getSrcFiles](#)
  - [mapChanges](#)
  - [shouldRebuild](#)
- [Utils](#)
  - [log](#)
  - [webserver](#)

---
# Install
```
$ npm install bundl --save-dev
```

---
# Root Methods

## args
Get any of the arguments passed from command line.
```
$ node mybundl.js --flag --other=stuff
```
```js
var bundl = require('bundl');

bundl.args.flag // true
bundl.args.other // "stuff"
```

## load
Load all matched scripts.
```js
var bundl = require('bundl');

bundl.load('./build/*');
```

## run
Run named tasks. Create a sequence of tasks using `then`.
```js
var bundl = require('bundl');

bundl.run('build').then('test');
```

## task
Create tasks to be run. A task must return `true` or call `done` when it is complete.
```js
var bundl = require('bundl');

bundl.task('test:unit', function (done) {
    // do unit tests
    done();
});

bundl.run('test:unit');
```

## shell
Execute shell commands from within your scripts. See [execa](https://github.com/sindresorhus/execa) for advanced usage options.
```js
var bundl = require('bundl');

bundl.shell('ls', ['-l']);
```

---
# Adding Targets

## bundl(...)
Create a new collection of resources by passing targets. Learn more about how to match specific targets on our [Targets](https://github.com/seebigs/bundl/wiki/Targets) page.
```js
var bundl = require('bundl');

var b = bundl(targets);
```

## add
Add more targets to an existing collection.
```js
var bundl = require('bundl');

var b = bundl(targets);
b.add(moreTargets);
```

## merge
Combine two bundl collections.
```js
var bundl = require('bundl');

var one = bundl(firstTargets);
var two = bundl(secondTargets);
var all = one.merge(two);
```

---
# Iterating Resources

## one
## all
## forEach

---
# Accessing Resources

## getChangeMap
## getResources
## getSrcFiles
## mapChanges
## shouldRebuild

---
# Utils

## log
## webserver

---
# Options


