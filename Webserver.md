**Start a local webserver to automatically run your bundl pipeline as files change.**

```js
var bundl = require('bundl');

var myBundl = bundl('./src', { outputDir: './dist' });

myBundl.webserver({
    // see options below
});
```

# Options

## log
Controls how messages are logged into the console as urls are requested. See [morgan](https://github.com/expressjs/morgan) for more details.
```js
{
    log: false // diables logging
}
```
The default logging format is:
```js
{
    log: {
        format: ':method :url :status :response-time ms - :res[content-length]',
        options: {}
    }
}
```

## port
Specify the port where the server should listen. Default is `5555`.
```js
{
    port: 5678
}
```

## rebuild
Should bundled resources be rebuilt when requested? Default behavior is to rebuild only when dependencies have changed since the last build. Other options are `always` and `never`.
```js
{
    rebuild: 'never'
}
```

## root
Specify the root directory to serve files from. Default is `process.cwd()`.
```js
{
    root: '../dist'
}
```

## serveIndex
Should the server show a list of directory contents when browsing urls? Default is `true`.
```js
{
    serveIndex: false
}
```

## watch
Specify the path to watch for changes to dependencies. Default is [root](#root).
```js
{
    watch: './src/javascripts'
}
```
