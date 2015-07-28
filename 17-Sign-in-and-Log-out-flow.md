Now that we have a proper login page, we should make it the default.

_app/app.js_

```js
app.config(['$routeProvider', function($routeProvider) {
  $routeProvider.otherwise({redirectTo: '/login'});
}]);
```

And if we aren't logged in, we shouldn't see the sidebar (including the "New Note" button).

Add an `ng-show` directive, to only show the sidebar if `user()` has an "id" property (which means it was loaded from either the `NotesBackend` service, or the cookie).

_app/sidebar.html_

```html
<nav id="sidebar" ng-show="user().id">
```

For an extra usability touch, let's add the name of the currently-logged in user to the header, and links to sign in or out (depending on if we are logged in or not).

_app/index.html_

```html
        <header>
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

To wire up the actions for `logout` and `goToSignIn`, let's add scope functions with those names to our `NotesController`. Because we want to use Angular's `$location` helper to redirect the user from one page to another, we need to inject the dependency into our `NotesController`.

_app/notes/notes.js_

```js
noteApp.controller('NotesController', function($scope, $location, NotesBackend) {
```

Then implement `logout()` function to delete the cookie that causes the page to remember who we are whenever we revisit the page.

_app/notes/notes.js_

```js
$scope.logout = function() {
  NotesBackend.deleteCookie();
  $location.path('login');
};
```

I'm using wishful thinking here in how I want this to work again. Because the cookie stuff is also being handled in `NotesBackend` right now, I'm going to delegate the actual code for deleting the cookie and resetting user and notes, and just call it here.

This means I'll also have to implement `NotesBackend.delete_cookie()` in `app.js`.

_app/app.js_

```js
this.deleteCookie = function() {
  delete $cookies.user;
  user = {};
  notes = [];
};
```

We'll also need to implement `goToSignIn()`. This is pretty simple, just a redirect and loading of the login controller (which $location.path() does for us automatically).

_app/notes/notes.js_

```js
$scope.goToSignIn = function() {
  $location.path('login');
};
```

Now there's a pretty decent flow for landing on the login page, logging in, and being taken to our notes. We can see who we are logged in as in the header, and if we click "logout", all data is cleared and we are taken back to the login page.
