Plugins are added to the Bundl pipeline using [.then( )](https://github.com/seebigs/bundl/wiki/API-Documentation#then).

Plugins are later executed in the order that they have been added when the pipeline is triggered by [.go( )](https://github.com/seebigs/bundl/wiki/API-Documentation#go).

```js
var bundl = require('bundl');

var targets = ['one.js', 'two.js'];

var b = bundl(targets)
    .then(firstPlugin)
    .then(secondPlugin)
    .then(thirdPlugin);

b.go();
// one.js -> firstPlugin
// two.js -> firstPlugin
// one.js -> secondPlugin
// two.js -> secondPlugin
// one.js -> thirdPlugin
// two.js -> thirdPlugin
```

A plugin is an Object that can have any of the following methods:
```js
{
    one: function () { ... }, // invoked once per resource
    all: function () { ... }  // invoked only one time and passed a collection of all targeted resources
}
```

Your plugin can use either or both of these methods to give it the flexibility that it needs to process resources.

---
## one

A method to be invoked once per resource.

Arguments:
- `contents` The current contents of the resource
- `resource` A reference to the resource Object itself
- `done` Optionally used to signal the end of async operations within the plugin

```js
{
    one: function (contents) {
        return contents + 'more';
    }
}
```
```js
{
    one: function (contents, resource, done) {
        doSomethingAsync(function () {
            done(contents.replace('FILENAME', resource.name));
        });
    }
}
```

**IMPORTANT: This method must either return the modified `contents` of the resource, or call `done(contents)`.**

---
## all

A method to be invoked one time only, but can operate on all resources at once.

Arguments:
- `resources` The full collection of all targeted resources
- `srcFiles` A list of all of the source files matched by the targeted resources
- `done` Used to signal the end of operations within the plugin

```js
{
    all: function (resources, srcFiles, done) {
        srcFiles.forEach(function (src) {
            console.log(src);
        });
        done();
    }
}
```

---

Putting it all together
```js
var bundl = require('bundl');

var targets = ['one.js', 'two.js'];

var b = bundl(targets)
    .then(firstPlugin)
    .then(secondPlugin)
    .then(thirdPlugin);

b.go();
// one.js -> firstPlugin
// two.js -> firstPlugin
// one.js -> secondPlugin
// two.js -> secondPlugin
// one.js -> thirdPlugin
// two.js -> thirdPlugin
```