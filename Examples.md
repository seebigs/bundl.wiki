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

Use the [bundl-minify]() plugin to shrink your code and the `obscure` flag to reduce the size and readability of your module paths.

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

# Server-Side Operations

...