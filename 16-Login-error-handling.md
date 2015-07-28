# Login error handling

You may have noticed that if we try to log in with bad credentials, it doesn't really tell us what's going on. Let's add some error handling and notify the person trying to log in when something doesn't do right.

Inside `app.js` in the `fetchUser` function, if the `userData` returned isn't a user (and doesn't have an `id` property, it should have an `errors` property instead.

(log in with an invalid user and look at the response in the dev console)

Let's first check if `userData` has an `id` (meaning the login was successful) before assigning `user`, and move the callback outside of the `if (userData.id)` block, since we want to access that data, even if the user isn't valid, and inject the `userData` into the callback of `fetchUser`:
```js
.success(function(userData) {
  user = userData;
  if (userData.id) {
    // '{"username":"djones", ..}'
    $cookies.user = JSON.stringify(user);
    self.fetchNotes();
  }
  callback(user);
});
```

And check for the `id` property in `login.js` before redirecting to `/notes`:
```js
NotesBackend.fetchUser($scope.user, function(user) { // added user data here
  if (userData.id) {
    $location.path('notes'); // sends to /#/notes
    $window.location.reload();  // reload to invoke NotesController
  }
  else {
    // set errors...
  }
});
```

If there isn't an `id`, then there should be an `error` property, let's set this to a `$scope` variable.
First, let's set it to an empty string in the `LoginController`:
```js
$scope.error = '';
```

And set it when there is no `userData.id`:
```js
else {
  $scope.error = userData.error;
}
```

Then, to display it to the user, let's add a spot for it in `login.html`:
```html
<h3>Sign In</h3>
<p class="error" ng-show="error">{{ error }}</p>
<form id="new_user" ng-submit="submit()">
```

Also, when there's an error, you'll notice, because of the `$scope.user` binding to the form elements, our username and password are still filled in. It isn't cool to leave the password there, so let's clear that, too.
```js
$scope.error = user.error;
$scope.user.password = ''; // blank password field
```

Wicked!

### [[Next: Sign In and Log Out Flow|17 Sign in and Log out flow]]
