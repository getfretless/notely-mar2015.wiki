# Sign in and log out flow

Now that we have a proper login page, we should make it the default.

_app/app.js_
```js
app.config(['$routeProvider', function($routeProvider) {
  $routeProvider.otherwise({redirectTo: '/login'});
}]);
```

Now if you visit _http://localhost:8000/app/_ when you aren't logged in, you should see the login page.

Go ahead and login. As you may have already noticed, there's no way to logout.

Let's add a link to sign in or out, as appropriate. For an extra touch of usability, let's also display the name of the logged in user when applicable.

_app/index.html_

```html
        <header ng-controller="NotesController">
          <div class="well">
            Notely
            <div class="user-links">
              <div ng-show="user().id">
                Signed in as {{ user().name }}
                |
                <a ng-click="logout()">Logout</a>
              </div>
              <div ng-hide="user().id">
                <a ng-click="goToSignIn()">Sign in</a>
              </div>
            </div>
          </div>
        </header>
```

Notice that I added the `ng-controller` directive to the `<header>` element. Prior to that addition, this section of `index.html` wasn't associated with any controller.

I also used a couple of functions that don't yet exist. To wire up the actions for `logout` and `goToSignIn`, let's add scope functions to `NotesController`. Because we want to use Angular's `$location` helper to redirect the user from one page to another, we need to inject the dependency into `NotesController`.

_app/notes/notes.js_

```js
noteApp.controller('NotesController', function NotesController($scope, $rootScope, $filter, $location, NotesBackend) {
```

Now let's consider the `logout` function we need to write. How does the app know when we're logged in? It knows because the cookie exists, right? To log out, we just need to delete the cookie.

_app/notes/notes.js_
```js
$scope.logout = function() {
  NotesBackend.deleteCookie();
  $location.path('login');
};
```

Once again, I'm calling a function that doesn't yet exist: `deleteCookie`. I'm delegating that functionality to the `NotesBackend` service module, since that's where we deal with cookies.

In addition to removing the cookie, we need to clear out the `user` and `notes` variables.

Let's make it work. Implement `NotesBackend.deleteCookie` in `app.js`.

_app/app.js_
```js
  this.deleteCookie = function() {
    $cookies.remove('user');
    user = {};
    notes = [];
  };
```

We also need to implement `goToSignIn()` in _notes.js_. It's just a redirect to the login controller.

_app/notes/notes.js_
```js
  $scope.goToSignIn = function() {
    $location.path('login');
  };
```

Now there's a pretty decent flow for landing on the login page, logging in, and being taken to our notes. We can see who we are logged in as in the header, and if we click "logout", all data is cleared and we are taken back to the login page.

If we revisit _/app_ while logged in, however, we'll be taken to the login form with a populated sidebar. Let's add a little something to the bottom of `LoginController` to pass users on to the _notes_ page if they're logged in.

_login/login.js_
```js
  if (NotesBackend.getUser().id) {
    $location.path('notes');
  }
```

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

Restart your web server visit _http://localhost:8000_.

Much better!
