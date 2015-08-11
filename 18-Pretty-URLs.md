# Pretty URLs

The app is working pretty well now, but I'm not fond of the URL scheme.

## Serving the _app_ directory

Getting to our app via _http://localhost:8000/app/_ is kind of foul. Let's update our configuration to serve the app from http://localhost:8000_.

Look at _package.json_.

_package.json_
```json
  "scripts": {
    "postinstall": "bower install",

    "prestart": "npm install",
    "start": "http-server -a localhost -p 8000 -c-1",
```

That start script is what we're interested in. All we need to do is add `app` after `http-server`, and it will serve the contents of the _app_ directory, instead of our main project directory.

_package.json_
```json
  "scripts": {
    "postinstall": "bower install",

    "prestart": "npm install",
    "start": "http-server app -a localhost -p 8000 -c-1",
```

Restart your web server and visit _http://localhost:8000_.

Much better!

## Getting rid of all the `#` characters

To reach each page of the app, we have to browse to _http://localhost:8000/#/login_ or _http://localhost:8000/#/notes_. AngularJS is taking advantage of the fact that browsers will treat those as the same page, because of the `#` character, which generally indicates a section of the page to scroll to.

In browsers with HTML5 support, AngularJS no longer has to depend entirely on this hack. Instead, we can use the [HTML5 History API](http://diveintohtml5.info/history.html)

We'll use the `$locationProvider` module to turn on `html5mode`.

_app.js_
```js
app.config(['$routeProvider', '$locationProvider', function($routeProvider, $locationProvider) {
  $routeProvider.otherwise({redirectTo: '/login'});
  $locationProvider.html5Mode(true);
}]);
```

For this to work, we need to set a base path in _index.html_.

_index.html_
```html
<head>
  <meta charset="utf-8">
  <base href="/">
```

Now try out your app. Don't those URLs look much better?

There's always more we could do to make this app even more awesome, but this is a pretty good first AngularJS app.

Code on, friends!
