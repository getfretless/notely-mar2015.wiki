## Notes

If we want to create any notes from within our own app, we'll need a form.

Let's replace the welcome text in _notes.html_ with a form for creating a note.

__app/notes/notes.html__

```html
<form>
  <p>
    <input type="text" name="title" id="note_title" placeholder="Title your note">
  </p>
  <p>
    <textarea name="body_html" id="note_body_html"></textarea>
  </p>
  <div class="form-actions">
    <input type="submit" name="commit" value="Create Note" class="btn btn-default">
  </div>
</form>
```

We can fill out this form and click the button all day, but nothing is going to happen until we Angular-ify it.

Let's add a binding to the `<form>` tag that we can use to post to the Nevernote API.

_app/notes/index.html_

```html
<form ng-submit="commit()">
```

We've just wired it up to invoke a `commit` function on the current scope. Although we set the controller on our `<nav>` element, we haven't specified it here. We don't want to instantiate the same controller again though, so let's move the `ng-controller` controller to the `.container` div.

```html
<div class="container" ng-controller="NotesController">
```

It will still instantiate the controller twice, because it's referenced in the route and again in this directive.

```javascript
.config(['$routeProvider', function($routeProvider) {
  $routeProvider.when('/notes', {
    templateUrl: 'notes/notes.html',
    controller: 'NotesController'
  });
}])
```

We don't need to do it both places, so let's remove it from the route.

```javascript
.config(['$routeProvider', function($routeProvider) {
  $routeProvider.when('/notes', {
    templateUrl: 'notes/notes.html'
  });
}])
```

_app/notes/notes.js_

```javascript
$scope.commit = function() {
  console.log('I am submitting the form');
}
```

If that's wired up, correctly, let's set it up to post some JSON to our API.

Angular's `$http` service includes a method for making an HTTP POST request, predictably: `$http.post()`.

Have a look at the [official documentation for $http](https://docs.angularjs.org/api/ng/service/$http).

LAB: Look through this page, and make the `commit()` function post a new note to the API. Don't worry about actually getting the data from the form just yet. We'll use some fake data to start.
Hint: The API endpoint is once again `apiBasePath + notes`
Hint2: The post data (the second argument to `$http.post`) should look something like this:

```javascript
var noteData = {
  api_key: apiKey,
  note: {
    title: 'COOL TITLE',
    body_html: 'LESS COOL BODY'
  }
}
```

SOLUTION:

```javascript
$scope.commit = function() {
  console.log('I am submitting the form');
  $http.post(nevernoteBasePath + 'notes', {
    api_key: apiKey,
    note: {
      title: 'COOL TITLE',
      body_html: 'LESS COOL BODY'
    }
  }).success(function(newNoteData){
    console.log('New note posted');
    console.log(newNoteData);
  });
}
```

If you submit the form, you should see in the console that it has posted, and hopefully returned a JSON object for the new note we just made. However, The list of notes on the sidebar didn't update. That's because the sidebar is bound to loop over `$scope.notes()`, but we didn't update it. Let's update the full list of notes in the `.success()` callback:

```javascript
$scope.notes.push(newNoteData);
```

Let's reload the page, and post a new note, to see what happens.

(Note: It took me a long time to figure out why this didn't work, but it seems the data binding doesn't work for data that comes from an AJAX call...Maybe I'm just doing it wrong, but this worked for me).

There sure is a lot of service related stuff going on in this controller now, and I think it deserves to have its own module, so let's extract this to an Angular `service` module.

Before, we had the controller and routeProvider declarations chained to the module declaration, but with a second controller, we cannot just chain it on any longer.

LAB: Assign the result of `angular.module` to a variable, and make all `.controller` calls on that.

_app/notes/notes.js_

```javascript
var noteApp = angular.module('notely.notes', ['ngRoute']);

noteApp.config(['$routeProvider', function($routeProvider) {
  $routeProvider.when('/notes', {
    templateUrl: 'notes/index.html',
    controller: 'NotesController'
  });
}]);

noteApp.controller('NotesController', function NotesController($scope, $http) {
  // controller stuff
});
```

Now that that is separated out, let's add the module, and move all our AJAX code into it.

```javascript
noteApp.service('NotesBackend', function NotesBackend($http) {
  var notes = [];

  this.getNotes = function() {
    return notes;
  };

  this.fetchNotes = function() {
    $http.get(nevernoteBasePath+'notes?api_key='+apiKey)
    .success(function(notesData) {
      notes = notesData;
    });
  };

  this.postNote = function(noteData) {
    var _this = this;
    $http.post(nevernoteBasePath + 'notes', {
      api_key: apiKey,
      note: noteData
    })
    .success(function(newNoteData){
      console.log(newNoteData);
      _this.fetchNotes();
    });
  };
});
```

If we read through this, when the `NotesBackend()` function is loaded, it sets up an empty array for notes. Then we add a function to fetch the notes from the API, and save them to the notes array.
Then we add another function to get the notes stored in that array when we call `NotesBackend.getNotes()`, and a method to post note data from the form up to the API, then refetch the list of notes from the API when finished.

You'll notice that I assigned `this` to a function local variable `_this`, because I can't call `this.fetchNotes()` inside the `.success()` callback, because the scope of `this` has changed to that of the callback function.

For reference, our `NotesController` is now this svelte module now:

```javascript
noteApp.controller('NotesController', function NotesController($scope, $http, NotesBackend) {
  NotesBackend.fetchNotes();

  $scope.notes = function() {
    return NotesBackend.getNotes();
  };

  $scope.commit = function() {
    var note = {
      title: 'SuperCool Note',
      body_html: 'THIS IS AWESOME'
    };
    NotesBackend.postNote(note);
  };
});
```

When it is loaded, it fetches the notes from the `NotesBackend` service module we just made, and has a convenience *delegate* method that gets the notes, and assigns it to the `$scope` local to the `NotesController` for binding. The `submit()` function gathers data from our form (fake data right now), and passes that to the backend for processing.

It feels like things are really starting to come together now (if I do say so myself).

## Getting form data into the POST

We had some fake data for our posted form data, but all really need to do is bind those form elements to our `$scope` with `ng-model`, so let's do that now.

_app/notes/notes.js_

```javascript
// Somewhere at the top of NotesController:
$scope.note = {};
```

Then go to the HTML and add some `ng-model` directives to our inputs:

_app/notes/index.html_

```html
  <p>
    <input type="text" name="title" id="note_title" placeholder="Title your note" ng-model="note.title">
  </p>
  <p>
    <textarea name="body_html" placeholder="Just start typing..." ng-model="note.body_html"></textarea>
  </p>
```

_app/notes/notes.js_

```javascript
  $scope.submit = function() {
    NotesBackend.postNote($scope.note);
  };
```

Now, when we click "Create Note", the note we actually created should be shown in the sidebar.

I love it. Let's commit again.

### [[Next: A Better Sidebar|09 A better sidebar]]
