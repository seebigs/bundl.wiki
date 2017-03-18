- [Installing](#installing)
- [Root Methods](#root-methods)
  - [args](#args)
  - [load](#load)
  - [run](#run)
  - [task](#task)
  - [shell](#shell)
- [Adding Targets](#adding-targets)
  - [bundl(...)](#bundl)
  - [add](#add)
  - [merge](#merge)
- [Creating Pipelines](#creating-pipelines)
  - [then](#then)
  - [thenif](#thenif)
- [Running a Pipeline](#running-a-pipeline)
  - [go](#go)
  - [forEach](#foreach)
- [Bundl Options](#bundl-options)
  - [clean](#clean)
  - [concat](#concat)
  - [outputDir](#outputdir)
  - [quiet](#quiet)
  - [srcDir](#srcdir)
- [Working with Resources](#working-with-resources)
  - [getDependencyMap](#getdependencymap)
  - [getResources](#getresources)
  - [getSrcFiles](#getsrcfiles)
  - [mapDependency](#mapdependency)
- [Utils](#utils)
  - [log](#log)
    - [error](#error)
    - [warn](#warn)
    - [section](#section)
  - [webserver](#webserver)
    - [log](#log-1)
    - [port](#port)
    - [rebuild](#rebuild)
    - [root](#root)
    - [serveIndex](#serveIndex)
    - [watch](#watch)

---
# Installing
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
# Bundl Options
When creating a new bundl collection, you can pass some options...
```js
var bundl = require('bundl');

var options = {...};
bundl(targets, options);
```
## clean
Should the destination directories be emptied before running the bundl pipeline? Default is `false`.
```js
clean: true
```
## concat
Options for concatenating multiple files together. Default glue is `\n`.
```js
concat: {
    glue: ','
}
```
## outputDir
Specify the destination directory for your bundles. Default is `process.cwd() + '/bundled'`.
```js
outputDir: '../dist'
```
## quiet
Prevent some log messages from showing. Default is `false`.
```js
quiet: true
```
## srcDir
Specify the source directory for your targets. Default is `process.cwd()`.
```js
srcDir: './src/javascripts'
```

---
# Working with Resources

## getDependencyMap
Get a map of source files to a list of bundles that use them.
```js
b.getDependencyMap();
// { 'src_one.js': { 'bundle_one.js': true, 'bundle_two.js': true }, 'src_two.js': {'bundle_two.js': true } }
```
Or, get the map for a specific source file.
```js
b.getDependencyMap('src_one.js');
// { 'bundle_one.js': true, 'bundle_two.js': true }
```

## getResources
Get the full collection of matched resources.
```js
b.getResources();
// { 'bundle_one.js': { name, dest, options, src, chain, contents, sourcemaps, changed }, 'bundle_two.js': ... }
```

## getSrcFiles
Get an Array of all matched source files.
```js
b.getSrcFiles();
// [ 'src_one.js', 'src_two.js' ]
```

## mapDependency
Add a mapping to indicate that a bundle depends on a given source file.
```js
b.mapDependency('bundle_one.js', '/full/path/src_three.js');
```

---
# Utils

## log
Print formatted messages to the console.
```js
bundl.log('message');
```
### error
Print an error message.
```js
bundl.log.error('Oops, this is an error');
```
### warn
Print a warning message.
```js
bundl.log.warn('Not a good idea');
```
### section
Print a message that stands out as a new section.
```js
bundl.log.section('New Section');
```

## webserver
Start a local webserver to automatically run your bundl pipeline as files change. See [express](https://expressjs.com/) for more details.
```js
var bundl = require('bundl');

bundl(targets).webserver(serverOptions);
```

### log
Controls how messages are logged into the console as urls are requested. See [morgan](https://github.com/expressjs/morgan) for more details.
```js
var serverOptions = {
    log: false
};
// diables logging
```
```js
var serverOptions = {
    log: {
        format: ':method :url :status :response-time ms - :res[content-length]',
        options: {}
    }
};
// the default logging format
```

### port
Specify the port where the server should listen.
```js
var serverOptions = {
    port: 5555
};
// http://localhost:5555/
```

### rebuild
Should bundled resources be rebuilt when requested? Default behavior is to rebuild only when dependencies have changed since the last build. Other options are `always` and `never`.
```js
var serverOptions = {
    rebuild: 'never'
};
```

### root
Specify the root directory to serve files from.
```js
var serverOptions = {
    root: '../dist'
};
```

### serveIndex
Should the server show a list of directory contents when browsing urls?
```js
var serverOptions = {
    serveIndex: false
};
```

### watch
Specify the path to watch for changes to dependencies.
```js
var serverOptions = {
    watch: './src/javascripts'
};
```
