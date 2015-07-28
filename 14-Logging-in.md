# Logging In

Thus far, we've just been passing our API key around, but there isn't a way for a user to come to our app and use it (instead of the old and busted Rails app they are trying to replace). Each user will have their own notes, instead of just seeing yours.

Let's add a separate view and controller with a form to log someone in.

You'll notice that `angular-seed` gave us two sample views (`view1` and `view2`), so feel free to look at those for how these files should be structured.

Add a new directory at `app/login`, and create two files inside named `login.html` and `login.js`, and fill them with this stuff:

_app/login/login.html_

```html
<h3>Sign In</h3>
```

_app/login/login.js_

```javascript
'use strict';

angular.module('notely.login', ['ngRoute'])

.config(['$routeProvider', function($routeProvider) {
  $routeProvider.when('/login', {
    templateUrl: 'login/login.html',
    controller: 'LoginController'
  });
}])

.controller('LoginController', [function() {

}]);
```

Now, let's inform the main Angular module in `app/app.js` of our new controller.

_app/app.js_

```javascript
  'notely.notes',
  'notely.login'
```

_app/index.html_

```html
<script src="login/login.js"></script>
```

Now you should be able to go to [http://localhost:8080/#/login](http://localhost:8000/#/login), and see our `<h3>Sign In</h1>`, big and green.

Let's add a login form.

LAB: Add a form to `login.html` with a field for `login` and `password`.
Extra credit: add a `ng-submit` form handler and `$scope` function.
Extra credit hint: You need to change the controller function definition signature to dependency inject `$scope`.

SOLUTION:

_app/login/login.html

```html
<h3>Sign In</h3>
<form id="new_user" ng-submit="submit()">
  <p>
    <label for="username">Username</label><br>
    <input type="text" name="username" autofocus="autofocus">
  </p>
  <p>
    <label for="password">Password</label><br>
    <input type="password" name="password">
  </p>
  <input type="submit" name="commit" value="Sign In" class="btn btn-default">
</form>
```

_app/login/login.js_

```javascript
.controller('LoginController', [function() {
  $scope.submit = function() {
    // do something
  };
}]);
```

This will complain that "$scope is not defined". Let's add the dependency:

(explain array syntax for minification)

```js
.controller('LoginController', ['$scope', function($scope) {
```
## Moving the service to app.js

There's a lot of things in our NotesBackend Service now, and there really isn't anything coupling it to our NotesController, so let's move it into app.js

Move the NotesBackend service into app.js

Because the `NotesController` module tracks it's dependency back to `NotesBackend`, We can still call it from the inside of the controller.

Refresh the page, and everything should still work, notes loading in the side, adding, deleting, etc.

## Add function to get the API key

Elevennote provides a special way to login over the API, that will return our API key if we authenticate with a valid username and password, that we can use in subsequent requests. Let's add the ability to get at that, so we can present the users of our app with a login page, so that our app can be multi-user.

Let's set up a ng-submit on the login form, so that when a user puts in their login/password, we try to fetch the API key.

_app/login/login.html_

```html
<h3>Sign In</h3>
<form id="new_user" ng-submit="submit()">
```

_app/login/login.js_

```js
.controller('LoginController', function LoginController($scope, $location, NotesBackend) {
  $scope.user = {};
  $scope.submit = function() {
    NotesBackend.fetchApiKey($scope.user, function(){
      debugger;
    });
  };
});
```

_app/app.js_

```js
  var notes = [];
  var apiKey = '';

  this.getApiKey = function() {
    return apiKey;
  };

  this.fetchApiKey = function(user, callback) {
    var _this = this;
    $http.post(nevernoteBasePath+'session', {
      user: {
        username: user.username,
        password: user.password
      }
    }).success(function(data){
      console.log('got api key');
      apiKey = data.api_key;
      _this.fetchNotes();
      callback();
    });
  };
```

We're passing in a callback function that we want executed, so we can redirect back to `/notes` when done, but right now if we log in with valid credentials, the notes for that user are loaded using the API key returned.

Let's make it so after a login, we redirect back to `/notes`.

To do this, we need to use the angular `$location` module, so let's add it as a dependency to `LoginController` and replace the `debugger` with `$location.path('notes')`.

Now, if we reload the page from '/login', and provide correct credentials, we'll be taken to our notes, and we can click, add, edit and delete them, however a full refresh will require us to login again.

### [[Next: Cookies|15 Cookies]]
