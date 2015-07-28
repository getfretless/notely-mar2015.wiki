## Notes

Wow. How have we gone this far without looking at `app.js`?

_app/app.js_
```javascript
'use strict';

// Declare app level module which depends on views, and components
angular.module('myApp', [
  'ngRoute',
  'myApp.view1',
  'myApp.view2',
  'myApp.version'
]).
config(['$routeProvider', function($routeProvider) {
  $routeProvider.otherwise({redirectTo: '/view1'});
}]);
```

This is the main Angular module and route provider.
The first argument is the name of the app, and everything inside the array for the second argument, are strings of the *names* of dependencies to this module. This is referred to as "dependency injection" in the Angular world.

So this module is already setup to "depend" on the `ngRoute` module, as well as `myApp.viewX` modules that are loaded in separate javascript files (you can see they are sourced with `<script>` tags in the HTML Layout).

Below that, is a method named `config` that is chained to the `module` call. This injects the Angular `$routeProvider` into a custom function that says to redirect to one of our routes/paths, if no other routes (from other modules) match it first. This is a "catch-all" route, to send visitors to the default page of the app. You can see that by default, it redirects to `/view1` if a route isn't given. Let's point this to a form for entering a new note instead:

Let's add another dependency for the `Notes` module/controller and implement that:

_app/app.js_
```javascript
angular.module('myApp', [
...
  'myApp.version',
  'myApp.notes'
...
  $routeProvider.otherwise({redirectTo: '/notes'});
...
```

Make a new directory, `app/notes`, and add a file named `notes.js` under it:

_app/notes/notes.js_
```javascript
'use strict';

angular.module('myApp.notes', ['ngRoute'])

.config(['$routeProvider', function($routeProvider) {
  $routeProvider.when('/notes', {
    templateUrl: 'notes/notes.html',
    controller: 'NotesController'
  });
}])

.controller('NotesController', [function() {

}]);
```

Add a file `app/notes/notes.html`:

_app/notes/notes.html_
```html
Welcome to Notely.
```

And require the notes controller in `index.html`

_app/index.html_
```html
  <script src="notes/notes.js"></script>
```

Now, if you visit the root url, you should be taken to `/notes` and see the welcome message from `app/notes/notes.html`.

Commit.

### [[Next: Loading Notes via an existing API|07 Getting Notes via the API]]
