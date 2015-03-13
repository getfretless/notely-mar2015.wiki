
What if we submit the form, what do you think is going to happen?

We will actually be posting to our API and creating a new, duplicate note.

That's not good, let's change the form to post to the update endpoint, when an already-saved note is loaded. We can tell if the note has been saved, because it has an ID.

Let's update the `$scope.submit()` function to check if there's an id, and if there is, do an update instead of a create.

_app/notes/notes.js_

```javascript
$scope.submit = function() {
  if ($scope.note.id) {
    NotesBackend.updateNote($scope.note);
  } else {
    NotesBackend.postNote($scope.note);
  }
};
```

We haven't implemented `NotesBackend.updateNote()`, so let's create that.

```javascript
this.updateNote = function(note) {
  var self = this;
  $http.put(elevennoteBasePath + 'notes/' + note.id, {
    api_key: apiKey,
    note: note
  }).success(function(newNoteData){
    self.fetchNotes();
  });
};
```

Calling `fetchNotes()` here is kind of a cop-out because it reloads data for all the notes at once, let's make a function that just finds the note we actually updated, and replace it with the new object that we got when we updated the server.

_app/notes/notes.js_

```js
  this.replaceNote = function(note) {
    for(var i=0; i < notes.length; i++) {
      if (notes[i].id === note.id) {
        notes[i] = note;
      }
    }
  };

  this.updateNote = function(note) {
    var self = this;
    $http.put(apiBasePath + 'notes/' + note.id, {
      api_key: apiKey,
      note: note
    }).success(function(newNoteData) {
      // self.fetchNotes(); // or just update the single note in `var notes`
      self.replaceNote(newNoteData);
    })
  };
```

## But the button!

Now, if we choose a note from the sidebar, and change it. When we click "Create Note", it will update the note on the server, and reload the notes, updating the sidebar.

However, there's still something a bit weird here, in that if a note that is already saved is loaded, that button should say something different, like "Update Note" instead. Let's make that happen.

_app/notes/index.html_

```html
<input type="submit" name="commit" value="{{ note.id ? 'Update' : 'Create' }}" class="btn btn-default">
```

Or we could do it like this:

```html
<input type="submit" name="commit" value="{{ buttonText(note) }}" class="btn btn-default">
```

_app/notes/notes.js_

```javascript
$scope.buttonText = function(note) {
  if (note && note.id) {
    return 'Update Note';
  } else {
    return 'Create Note';
  }
};
```

Or we could use a ternary statement here:

```js
$scope.buttonText = function(note) {
  return (note && note.id) ? 'Update Note' : 'Create Note';
};
```

Now, if you click one of the notes in the sidebar, the button text also changes.

## New note button.

If you load a note, but somehow decide you want to make a new note, the button has changed, so let's add a global "New Note" button so users can do that.

LAB:
Add a button (inside at the top of `<nav id="sidebar">`) and bind it to a function to clear the contents of the form, if there is anything there.
BONUS: Focus the title input when you click this "New Note" button.
HINT: use `ng-click`
HINT2: What if we set `$scope.note` to an empty object?

SOLUTION:
The little icon came from `FontAwesome`, if you don't remember we added it right after Bootstrap.

_app/index.html_

```html
<nav id="sidebar">
  <button class="new-note btn btn-default" ng-click="clearNote()">
    New Note
  </button>
  <ul id="notes" ng-show="notes().length > 0">
```

_app/notes/notes.js_

```javascript
$scope.clearNote = function() {
  $scope.note = {};
  document.getElementById('note_title').focus();
};
```

Now, when the note clears, the title field is focused, so we can start typing in a title right away.

Again, this is starting to feel a little strange, reaching into the guts of the HTML from our controller.
Angular has a way of dealing with this, by allowing you to create your own `ng-*` like directives. Let's add one to autofocus an element when we add a directive named `focus-on`.

Since this should be available across the whole application, let's add the directive definition to `app.js`.

First, we need to save the module return to a variable, so we can chain extra things to it, then add the directive (focusOn) shown here:

_app/app.js_

```js
'use strict';

// Declare app level module which depends on views, and components
var app = angular.module('myApp', [
  'ngRoute',
  'myApp.view1',
  'myApp.view2',
  'myApp.version',
  'myApp.notes'
]);


app.config(['$routeProvider', function($routeProvider) {
  $routeProvider.otherwise({redirectTo: '/notes'});
}]);

app.directive('focusOn', function() {
 return function(scope, elem, attr) {
  scope.$on(attr.focusOn, function(e) {
    elem[0].focus();
  });
 };
});
```

Now, in our views, we can add the `focus-on` directive with a custom event name, and in the controllers, we can broadcast out a message with that name that the `$on` handler will pickup, and perform the focus.

_app/notes/notes.html_

```html
<input type="text" name="title" id="note_title" placeholder="Title your note" ng-model="note.title" value="{{ note.title }}" focus-on="noteCleared">
```

_app/notes/notes.js_

```js
$scope.clearNote = function() {
  $scope.note = {};
  $scope.$broadcast('noteCleared');
};
```

This might seem like a lot of code to replace a one-liner with another one, but now that directive is available across our application on any element to respond to any broadcast.