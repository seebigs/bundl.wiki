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
- [Creating Pipelines](#)
  - [then](#)
  - [thenif](#)
- [Running a Pipeline](#)
  - [go](#)
  - [forEach](#)
- [Working with Resources](#)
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
Learn more about how to match specific targets on our [Targets](https://github.com/seebigs/bundl/wiki/Targets) page.

## bundl(...)
Pass targets directly when creating a new bundl pipeline.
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
# Creating Pipelines

Create a new pipeline by passing targets and specifying a chain of operations to be performed on the matched resources.
```js
var bundl = require('bundl');

var b = bundl(targets)
    .then(stepOne)
    .then(stepTwo)
    .thenif(isDev, stepThree)
    .then(done);
```

## then
Add an operation into your bundl chain. Takes a Plugin Object. Use our [Easy to use Plugins](https://github.com/seebigs/bundl/wiki/Popular-Plugins) or if you feel ambitious you can always [write your own](https://github.com/seebigs/bundl/wiki/Writing-Your-Own-Plugin)! For convenience, `then` is chainable.
```js
b.then(somePlugin()).then(nextPlugin());
```

## thenif
Add a conditional operation into your bundl chain. Works just like [then](#then) but with a condition check.
```js
b.thenif(isDev, someDevPlugin()).thenif(isTrue, truthyPlugin(), falseyPlugin());
```

---
# Running a Pipeline

## go
```js
var bundl = require('bundl');

var b = bundl(['one.js', 'two.js'])
    .then(printFileName)
    .then(printValue)
    .then(done);
```
By default, `go` runs the full pipeline for ALL of the matched targets. Callbacks are optional.
```js
b.go(afterAll, afterEach);
// one.js
// 1
// afterEach()
// two.js
// 2
// afterEach()
// afterAll()
```
When the first argument is the name of a specific bundle, `go` runs the full pipeline for just ONE of the matched targets. Callbacks are optional.
```js
b.go('two.js', callback);
// two.js
// 2
// callback()
```

## forEach
A convenient way to iterate over each source file in [getSrcFiles](#getsrcfiles)
```js
b.forEach(function (filename) {
    console.log(filename);
});
// one.js
// two.js
```

---
# Working with Resources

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


