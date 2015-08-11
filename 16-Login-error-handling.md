# Login error handling

You may have noticed that if we try to log in with bad credentials, the app doesn't let us know. It just silently fails. Let's add some error handling and notify the person trying to log in when something doesn't do right.

## Handling errors responses from the remote API

Inside `app.js` in the `fetchUser` function, if the `userData` returned isn't a user (and doesn't have an `id` property, it should have an `errors` property instead.

Log in with an invalid user and look at the response in the dev console. It should look something like this:

```json
{"error":"There was a problem logging in with those credentials."}
```

The server also responds with `422 Unprocessable Entity`, an HTTP error code. If that's the response we receive, then we want to invoke the callback with just the error message (`userData`) passed in.

In addition to the `success` callback, we can provide an `error` callback to handle this scenario.

```js
    }).success(function(userData){
      $cookies.put('user', JSON.stringify(userData));
      user = userData;
      _this.fetchNotes(function() {
        typeof callback === 'function' && callback(user, notes);
      });
    }).error(function(userData) {
      typeof callback === 'function' && callback(userData);
    });
  };
```

Now we need to update the callback in _login.js_ to only perform the redirect if a user was successfully loaded.

```js
    NotesBackend.fetchUser($scope.user, function(user, notes) {
      if (user.id) {
        $location.path('notes');
        $scope.user = user;
        $rootScope.$broadcast('notesLoaded', notes);
      }
      else {
        // deal with the error message
      }
    });
```

If there isn't an `id`, then the object should contain an `error` property. Let's set it to a `$scope` variable for use in our view.

First, let's set it to an empty string near the top of `LoginController`:
```js
  $scope.error = '';
```

And set it when there is no `user.id`:
```js
  else {
    $scope.error = user.error;
  }
```

Now we need to display the error message to the user. Let's add a spot for it in _login.html_, just after the submit button:

_login/login.html_
```html
  <input type="submit" name="commit" value="Sign In" class="btn btn-default">
  <span class="error" ng-show="error">{{ error }}</span>
```

You'll notice that because of the `$scope.user` binding to the form elements, our username and password are still filled in, even when there's an error. It isn't cool to leave the password there, so let's clear that, too.
```js
$scope.error = user.error;
$scope.user.password = ''; // blank password field
```

Wicked!

## Other error conditions

This works great when Nevernote sends us an error message. If we get some other error, however—a 404, a failure to even reach the remote server—our object will not have an `error` property. Let's deal with that possibility.

_app/app.js_
```js
    }).error(function(userData) {
      userData = userData || { error: 'Oops! Something went wrong when logging in.' };
      typeof callback === 'function' && callback(userData);
    });
```

Now we can certain that userData contains an `error` property before we pass it to the callback. Temporarily change the value of `nevernoteBasePath` in _notes.js_ to something invalid, and try it out.

### [[Next: Sign In and Log Out Flow|17 Sign in and Log out flow]]
