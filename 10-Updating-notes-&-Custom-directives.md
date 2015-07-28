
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
  $http.put(nevernoteBasePath + 'notes/' + note.id, {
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

## Fixing a bug

When we create a new note, our text remains in the form, but if we change it and submit again, instead of updating the existing note, it is creating a new one, because the object bound to `$scope.note` doesn't have an `id` value. Let's set `$scope.note` to be the note object returned from the server when we call `postNote`.

Let's try to capture the new note data when it comes back and return that so we can use it in the controller. Here's a first pass at what this might look like:

_app/notes/notes.js_

```js
  $scope.note = NotesBackend.postNote($scope.note);
...
  this.postNote = function(noteData) {
    var note;
    $http.post(nevernoteBasePath + 'notes', {
      api_key: apiKey,
      note: noteData
    }).success(function(newNoteData) {
      note = newNoteData;
      notes.push(newNoteData);
    });
    return note;
  };
```

For some reason, this isn't working, so let's break out the `debugger` and take a closer look.

```js
  this.postNote = function(noteData) {
    var note;
    $http.post(nevernoteBasePath + 'notes', {
      api_key: apiKey,
      note: noteData
    }).success(function(newNoteData) {
      note = newNoteData;
      debugger;
      notes.push(newNoteData);
    });
    debugger;
    return note;
  };
```

When we trigger this by creating a note, the code halts at the bottom debugger! What gives?
This is because Javascript, though it executes sequentially, it also doesn't wait for one line to finish executing before moving to the next one at the same level.

Click the "step over" icon to make the debugger execute the next line, and you'll see that `note` is still just an undefined var, and never got set inside our `.success` callback.

The call out to the API service with `$http` is going to be slow and not return right away, so we'll never get the return value we want without changing this to use a callback.

We've been using callbacks all week, but we haven't really written any of our own, so let's fix that, and make `postNote` take a callback as a second argument to run when it is really finished.

_app/notes/notes.js_

```js
  this.postNote = function(noteData, callback) {
    $http.post(nevernoteBasePath + 'notes', {
      api_key: apiKey,
      note: noteData
    }).success(function(newNoteData) {
      notes.push(newNoteData);
      callback(newNoteData);
    });
  };
```

Then we can call it like this in the controller:

_app/notes/notes.js_

```js
NotesBackend.postNote($scope.note, function(newNoteData){
  $scope.note = newNoteData;
});
```

This will wait until the HTTP request returns, then call your callback, and that callback's return value is now available to our calling function. Face-melting stuff, here.

Now, when you edit a note after creating one, it will update the correct note, however you'll see that typing over the title is updating our sidebar again. We can use the object cloning hack here, too:

```js
NotesBackend.postNote($scope.note, function(newNoteData){
  $scope.note = JSON.parse(JSON.stringify(newNoteData));
});
```

## New note button.

If you load a note, but somehow decide you want to make a new note, the button has changed, so let's add a global "New Note" button so users can do that.

LAB:
Add a button (inside at the top of `<nav id="sidebar">`) and bind it to a function to clear the contents of the form, if there is anything there.
BONUS: Focus the title input when you click this "New Note" button.
HINT: use `ng-click`
HINT2: What if we set `$scope.note` to an empty object?

SOLUTION:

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
var app = angular.module('notely', [
  'ngRoute',
  'notely.view1',
  'notely.view2',
  'notely.version',
  'notely.notes'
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

### [[Next: Font-Awesome|11 Fonts]]
