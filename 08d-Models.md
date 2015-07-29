## Getting form data into the POST

Let's add an object to our scope to hold the data for a new note.

_app/notes/notes.js_
```javascript
noteApp.controller('NotesController', function NotesController($scope, NotesBackend) {
  var _this = this;
  $scope.notes = [];
  $scope.note = {};
  // ...
```

Now let's add some `ng-model` directives to our inputs in _notes.html_:

_app/notes/notes.html_

```html
  <p>
    <input type="text" name="title" id="note_title" placeholder="Title your note" ng-model="note.title">
  </p>
  <p>
    <textarea name="body_html" placeholder="Just start typing..." ng-model="note.body_html"></textarea>
  </p>
```

Now our `$scope.note` object will stay in sync with these form fields. Now we need to use that data when committing:

_app/notes/notes.js_
```javascript
  $scope.commit = function() {
    NotesBackend.postNote($scope.note, _this.refreshNotes);
  };
```

Now, when we click "Create Note", the note should be created from our input, and it should show up in both our sidebar and Nevernote.

I love it. Let's commit.

### [[Next: A Better Sidebar|09 A Better Sidebar]]
