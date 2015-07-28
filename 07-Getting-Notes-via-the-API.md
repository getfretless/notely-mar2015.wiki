## Getting Notes via the API

Notely has an API that we can use to retrieve notes data as JSON.

First off, let's open up `notes.js` and make `NotesController` do something useful:

_app/notes/notes.js_

```javascript
'use strict';

var notelyBasePath = 'https://elevennote-nov-2014.herokuapp.com/api/v1/';
var apiKey = '$2a$10$5GO4Gw5d9Snpy.KfhHDhJesJ4XKZ7iCTJaeUO0D0Z51T586TEbUTa';
/* ... */
.controller('NotesController', function NotesController($scope, $http) {
  $http.get(notelyBasePath+'notes?api_key='+apiKey)
    .success(function(notes_data) {
      $scope.notes = notes_data;
    });
});
```

And use this controller for the sidebar, by adding a `ng-controller` directive to the sidebar:

_app/index.html_

```html
<nav id="sidebar" ng-controller="NotesController">
  <div class="well">
    <ul>
      <li ng-repeat="note in notes">
        {{ note.title }}
      </li>
    </ul>
  </div>
</nav>
```

We've told this `<nav>` element that it is governed by the `NotesController` controller, and used `ng-repeat` to iterate over the note JSON data stored in `$scope.notes`, which is exposed as just `notes`.

If you refresh the page, you should hopefully see the notes populate (if there are any).

Let's commit.

### [[Next: Creating Notes|08 Creating Notes]]
