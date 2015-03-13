# Login error handling

You may have noticed that if we try to log in with bad credentials, it doesn't really tell us what's going on. Let's add some error handling and notify the person trying to log in when something doesn't do right.

Inside `app.js` in the `fetchUser` function, if the `userData` returned isn't a user (and doesn't have an `id` property, it should have an `errors` property instead.

(log in with an invalid user and look at the response in the dev console)

Let's move the callback outside of the `if (userData.id)` block, since we want to access that data, even if the user isn't valid, and inject the `userData` into the callback:
```js
.success(function(userData) {
  user = userData;
  if (userData.id) {
    // '{"username":"djones", ..}'
    $cookies.user = JSON.stringify(user);
    self.fetchNotes();
  }
  callback(userData);
});
```

And check for the `id` property here before redirecting to `/notes`:
```js
NotesBackend.fetchUser($scope.user, function(userData) { // added userData here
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
<p class="error">{{ error }}</p>
<form id="new_user" ng-submit="submit()">
```

This could look a little better, so let's add some CSS for it:
```css
.error {
  color: red;
  font-weight: bold; }
```

Also, when there's an error, you'll notice, because of the `$scope.user` binding to the form elements, our username and password are still filled in. It isn't cool to leave the password there, so let's clear that, too.
```js
$user.password = ''; // blank password field
```

Wicked!