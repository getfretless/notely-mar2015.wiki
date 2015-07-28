# Deleting Notes

It would be nice if we could delete notes, so let's implement that.

Let's add a little trash can icon next to the "Update Note" button to delete it.

_app/notes/notes.html_

```html
<a>
  <i class="fa fa-trash-o"></i>
</a>
```

LAB:
Wire up the `<a>` tag to something in the controller.
Extra credit: Make something that actually deletes a note.
Hint: The API uses the DELETE method to the url: `elevennoteBasePath + 'notes/' + note.id`
Hint2: Add the api key to the URL, like `$http.get()`.
Bonus: Put or move it into the `NotesBackend` module.

SOLUTION:

_app/notes/notes.html_

```html
<a ng-click="deleteNote()">
  <i class="fa fa-trash-o"></i>
</a>
```

_app/notes/notes.js_

```javascript
  // in NotesBackend
  this.deleteNote = function(note) {
    var _this = this;
    $http.delete(elevennoteBasePath + 'notes/' + note.id + '?api_key=' + apiKey)
    .success(function(newNoteData){
      _this.fetchNotes();
    });
  };
  // in NotesController
  $scope.deleteNote = function() {
    NotesBackend.deleteNote($scope.note);
  };
```

Note that when we delete the currently-loaded note, it disappears from the sidebar, but it is still in the form. Hmmm, I wonder how we can clear that away?

```javascript
  $scope.deleteNote = function() {
    NotesBackend.deleteNote($scope.note);
    this.clearNote();
  };
```

That trash can is still there, even when there isn't any note to delete. How can we show or hide that?

LAB:
Show or hide the trash can based on whether a saved note is loaded into the form.
HINT:
Look at the sidebar HTML.

SOLUTION:

```html
<a ng-click="deleteNote()" ng-show="note.id">
```

### [[Next: Rich Text Editing|13 Rich text editing]]
