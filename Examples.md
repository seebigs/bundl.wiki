- [Live Developing](#live-developing)
   - [Start a Bundl Webserver](#start-a-bundl-webserver)
- [Bundles for Browsers](#bundles-for-browsers)
   - [Entry files](#entry-files)
   - [Production-ready (shippable) code](#production-ready-shippable-code)
   - [Concat src files into one large library](#concat-src-files-into-one-large-library)
- [Server-Side Operations](#server-side-operations)
   - [Copy files over to another directory](#copy-files-over-to-another-directory)
   - [Lint your code](#lint-your-code)

---
# Live Developing

## Start a Bundl Webserver

Preview your new code in two simple steps. (1) Save a change to any source file in your editor. (2) Refresh your page in your browser. Each bundle automatically rebuilds (only if it has changed).

Create *server.js*
```js
var bundl = require('bundl');

bundl('./src', { outputDir: './dist' }).webserver({
    rootPath: './dist',
    watch: './src',
    port: '5555'
});
```
Run the following then visit http://localhost:5555/
```
$ node server.js
```
Learn more about how to [configure your webserver](https://github.com/seebigs/bundl/wiki/Webserver).

---
# Bundles for Browsers

## Entry files

The most powerful plugin for Bundl is [bundl-pack](https://github.com/seebigs/bundl-pack). Use it on entry files and simply require/import your module dependencies within `entry.js`.

```js
var bundl = require('bundl');
var pack = require('bundl-pack');
var write = require('bundl-write');

bundl('entry.js')
    .then(pack())
    .then(write())
    .all();
```

## Production-ready (shippable) code

Use the [bundl-minify](https://github.com/seebigs/bundl-minify) plugin to shrink your code and the `obscure` flag to reduce the size and readability of your module paths.

```js
var bundl = require('bundl');
var minify = require('bundl-minify');
var pack = require('bundl-pack');
var write = require('bundl-write');

var packOptions = {
    obscure: true
};

bundl('entry.js')
    .then(pack(packOptions))
    .then(minify())
    .then(write())
    .all();
```

## Concat src files into one large library

Pass src files as an array to concat all matched files into the same scope within your bundle.

```js
var bundl = require('bundl');
var write = require('bundl-write');

bundl({ 'entry.js': ['src/one.js', 'src/two.js', 'src/three.js'] })
    .then(write())
    .all();
```

---
# Server-Side Operations

## Copy files over to another directory

You can do this without Bundl, but if you want the convenience, use [bundl-copy](https://github.com/seebigs/bundl-copy)

```js
var bundl = require('bundl');
var copy = require('bundl-copy');

var copyOptions = {
    dest: 'dist/public',
    flatten: true
};

bundl(targets)
    .then(copy(copyOptions))
    .all();
```

## Lint your code

Let ESLint help you keep your code tidy. Use the [bundl-eslint](https://github.com/seebigs/bundl-eslint) plugin.

```js
var bundl = require('bundl');
var eslint = require('bundl-eslint');

bundl.task('lint', function () {
    var options = {
        rules: {
            "no-unused-vars": 0
        }
    };

    return bundl('src/javascripts/*')
        .then(eslint(options))
        .all();
});
```