## Cookies

Now that we can log in, and have that login get our API key and load our notes, there's still one major issue. Any full-page reload is going to cause our app to re-run, and the `apiKey` is going to be forgotten, because we didn't store it anywhere but a temporary variable, and that won't persist for a new HTTP interaction.

So we want to save the API key somewhere so it isn't lost, and can be reloaded when everything starts up again. If you remember our last project, we stored some data in `localStorage`, but this kind of info is more commonly stored in a cookie.

Cookies aren't much more than a text file in your internet cache that is associated with the website it came from. This is one of the primary ways most websites keep track of who is logged in from one page request to the next.

Let's save the `apiKey` to a cookie whenever we load it over the API, and look for it whenever our app boots up.

To do this, we'll use Angular's [ngCookies $cookies](https://docs.angularjs.org/api/ngCookies).

This is an optional module to Angular itself, and wasn't included in the seed app we are using, so let's add it to `bower.json`.

_bower.json_

```js
    "angular-cookies": "1.3.x",
```

Run `npm install` and find it in `bower_components` to get the path to add into a `<script>` tag:

_app/index.html_

```html
<script src="bower_components/angular-cookies/angular-cookies.min.js"></script>
```

Now, let's add the hooks to save it in the `NotesBackend` service.

First, we need to add the dependency to `ngCookies` in the module declaration:

_app/app.js_

```js
var app = angular.module('myApp', [
  'ngRoute',
  'ngCookies',
```

Then dependency inject it into the `NotesBackend` service:

_app/app.js_

```js
app.service('NotesBackend', function NotesBackend($http, $cookies) {
```

Then save the API key to the cookie whenever someone logs in:

_app/app.js_

```js
this.fetchApiKey = function(user, callback) {
...
  }).success(function(sessionData) {
    ...
    $cookies.apiKey = apiKey;
```

Then make it so it tries to load from the cookie when the site is reloaded.

_app/app.js_

```js
  var notes = [];
  var apiKey = $cookies.apiKey || '';
```

Now if we login and refresh, our notes will get loaded again :)