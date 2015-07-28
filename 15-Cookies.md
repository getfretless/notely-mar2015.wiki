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
var app = angular.module('notely', [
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

Since we get a more fully-featured user object back from the API when we authenticate (login), let's save that to a cookie, too, and rename the `fetchApiKey` method to `fetchUser` to better describe what we are doing here.

_app/login/login.js_

```js
  $scope.submit = function() {
    NotesBackend.fetchUser($scope.user, function(user) { // instead of fetchApiKey
      $location.path('notes');
      $scope.user = user;
    });
  };
```

_app/app.js_

```js
  this.fetchUser = function(user, callback) { // instead of fetchApiKey
    $http.post(nevernoteBasePath + 'session', {
      user: user
    }).success(function(userData) {
      apiKey = userData.api_key;
      $cookies.apiKey = apiKey;
      $cookies.user = JSON.stringify(userData); // serialize object to string for cookie storage
      self.fetchNotes();
      callback(userData);
    });
  };
```

Now that we are doing this, it seems silly to hang onto the `apiKey` as a separate thing, since it is already on the user object, so let's refactor a bit and change all calls to `apiKey` to `user.api_key`.

We can remove the top-level `apiKey` variable and `getApiKey` function, too (since we can just chain off of `user`, or `getUser` if necessary outside of `NotesBackend`).

_app/app.js_

```js
  var notes = [];
  var nevernoteBasePath = 'https://nevernote-1150.herokuapp.com/api/v1/';
  var user = $cookies.user ? JSON.parse($cookies.user) : {};
  var self = this;
...
    $http.get(nevernoteBasePath + 'notes.json?api_key=' + user.api_key)
...
    $http.post(nevernoteBasePath + 'notes', {
      api_key: user.api_key,
...
  this.deleteCookie = function() {
    delete $cookies.user;
    user = {};
    notes = [];
  };
...
  this.fetchUser = function(user, callback) {
    $http.post(nevernoteBasePath + 'session', {
      user: user
    }).success(function(userData) {
      user = userData; // setting user var
      $cookies.user = JSON.stringify(user);
      self.fetchNotes();
      callback(user);
    });
  };
```

You might notice now, that if you are not logged in, and you load the page, it still tries to load notes with an undefined api_key. Let's make a small adjustment to `fetchNotes` to only load if there is a user and the user has an api_key.

_app/app.js_

```js
    if (user.api_key) { // only run if user is logged in and has api_key
      $http.get(nevernoteBasePath + 'notes.json?api_key=' + user.api_key)
      .success(function(notes_data) {
        notes = notes_data;
      });
    }
  };
```

While we are at it, let's hide the sidebar (including the new note button) when a user is logged in.

We can call the `$scope.user()` function in `NotesController` in an `ng-show` directive:

_app/sidebar.html_

```html
<nav id="sidebar" ng-show="user().id">
```

Now, there's no button on `/login`, and when we log in...there's no button there either! What gives?
If we refresh the page it comes back.

Let's add a reload to `$scope.submit` and see if that fixes it. We could use `window.location.reload` here, but good Angular style is to use what Angular provides, and it provides a `$window` object, so let's use that. First we need to add it to our dependency list:

_app/login/login.js_

```js
.controller('LoginController', ['$scope', '$location', '$window', 'NotesBackend', function($scope, $location, $window, NotesBackend) {

  $scope.user = {};

  $scope.submit = function() {
    NotesBackend.fetchUser($scope.user, function(user) {
      $location.path('notes');
      $window.location.reload();
      $scope.user = user;
    });
  };

}]);
```

### [[Next: Login Error Handling|16 Login error handling]]
