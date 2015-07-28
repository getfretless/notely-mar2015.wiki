Now that we can create *and* list notes, let's show more useful information in the sidebar.

Inside the `<nav>` element, let's display the `body_text` returned in the JSON...which is there because the API server helpfully transformed the `body_html` into a sanitized tag-free format, that won't mess up our layout when printed into the HTML of our document.

_app/index.html_

```html
<nav id="sidebar">
  <ul id="notes" ng-show="notes().length > 0">
    <li id="note_{{ note.id }}" ng-repeat="note in notes()">
      <div class="note-title">{{ note.title }}</div>
      <div class="note-body">{{ note.body_text }}</div>
    </li>
  </ul>
</nav>
```

Notice we are using a few tricks here. The `ng-show` directive actually has some javascript code, that if if evaluates to true, then it will show the `<ul>`. If there are no notes at all, the `<ul>` will not be shown. The reverse also works: `ng-hide`.

As you can see from `notes().length > 0`, we can actually do some javascript in the directives, but this feels a little like it shouldn't be in our HTML templates. It is view-related, so I am kind of on the fence about whether it belongs in the HTML, or in the controller, but to illustrate the point, I'm going to move this to the controller and see how it feels there.

_app/notes/notes.js_

```javascript
$scope.hasNotes = function() {
  return this.notes().length > 0;
};
```

_app/views/index.html_

```html
<ul ng-show="hasNotes()">
  <li id="note_{{ note.id }}" ng-repeat="note in notes()">
    <div class="note-title">{{ note.title }}</div>
    <div class="note-body">{{ note.body_text }}</div>
  </li>
</ul>
```

I do think that feels a little cleaner, so I'm going to leave it like this.

## Extracting the sidebar into a partial

Angular has another useful directive that we can use to extract some HTML into a whole other file, even if it has event handlers, scope variables, and directives called `ng-include`.

Create a new file named `app/sidebar.html`, and cut out all of `<nav id="sidebar">` and paste it in.

_app/sidebar.html_

```html
<nav id="sidebar">
  <div class="well">
    <h3 ng-show="hasNotes()">My Notes</h3>
    <ul ng-show="hasNotes()">
      <li id="note_{{ note.id }}"
        ng-click="loadNote(note.id)"
        ng-repeat="note in notes() | orderBy: '-id' | limitTo: 10">
        <div class="note-title">{{ note.title }}</div>
        <div class="note-body">{{ note.body_text }}</div>
      </li>
    </ul>
  </div>
</nav>
```

Then, where the sidebar used to be in `index.html`, add a `<div>` with the `ng-include` directive:

_app/index.html_

```html
<div ng-include="'sidebar.html'"></div>
```

Notce, that we actually added single quote marks inside of the double-quotes. This is because, without them, Angular would look for a scope item named `sidebar`, with a property named `html`, so we return the string itself, so it doesn't even look for one (because it doesn't exist).

## Loading notes from the sidebar back into the editor

When we click on a note in the sidebar, we want to load that note back into the form.

Let's bind an event to run when you click on a note `<li>` to a function to do just that.

```html
<li ng-repeat="note in notes()" ng-click="loadNote()">
```

```javascript
  $scope.loadNote = function() {
    console.log('I clicked');
  };
```

Reload your browser, and click a note. You should see the `console.log()` in the console.

What we really want to do is find the note (in `$scope.notes()`). We might be able to find it, if we can somehow get a hold of the note id (in the JSON) of the clicked note.

Luckily, we can pass a property of the note into `loadNote()`, so let's make it accept that.

_app/index.html_

```html
<li ng-repeat="note in notes()" ng-click="loadNote(note.id)">
```

_app/notes/notes.js_

```javascript
$scope.loadNote = function(noteID) {
```

Now we can either get the specific note JSON from the server, but since we already have it in `notes()`, let's search through that to find it.

Let's build a method to search our array of notes and return the one we want:

_app/notes/notes.js_

```javascript
$scope.findNote = function(noteID) {
  var notes = this.notes();
  for (var i=0, len=notes.length; i < len; i += 1) {
    if (notes[i].id === noteID) {
      return notes[i];
    }
  }
};
```

And call that in `loadNote()` to set the `$scope.note`.

_app/notes/notes.js_

```javascript
$scope.loadNote = function(noteID) {
  $scope.note = this.findNote(noteID);
};
```

Angular comes with a convenience method called [$filter](https://docs.angularjs.org/api/ng/filter/filter), let's use that to search for the matching element. I find the syntax a bit weird, but it is shorter and conceptually a bit simpler, so let's update `findNote()` to use that instead.

_app/notes/notes.js_

```javascript
$scope.findNote = function(noteID) {
  return $filter('filter')($scope.notes(), { id: noteID }, true)[0];
};
```

You probably won't see this kind of function construct very much in the wild, but it is kind of interesting.

The first argument to `$filter()` is just a string the name of the type of filtering we want to do.
The second set of parens contains three parts: The array of things to search through, an object with matching properties (since we are searching objects), and true to mean we want an exact match (otherwise we could put a comparison function here).

The syntax is possible because the `$filter()` function returns another function, and not the result of a value or expression like we are used to seeing.

This is conceptually the same as this, where the function result is saved to a variable, then called:

```javascript
var func = $filter('filter');
return func($scope.notes(), { id: noteID }, true)[0];
```

But I think I prefer a plain old for loop here.

_app/notes/notes.js_

```js
  $scope.findNote = function(noteId) {
    var notes = this.notes();
    for (var i=0; i < notes.length; i++) {
      if (notes[i].id === noteId) {
        return notes[i];
      }
    }
  };
```

If we refresh the page, and click one of the notes, we should now see the note content loaded into the form. Success!!

However, because we could pass the full note object in, we could also just do this instead:

_app/sidebar.html_

```html
ng-click="loadNote(note)">
```

_app/notes/notes.js_

```js
$scope.loadNote = function(note) {
  $scope.note = note;
};

We don't really even need `findNoteById` anymore, but this feels like it might be handy sometime, so I'll leave it for now.

A slight issue remains. The note loaded into the form (`$scope.note`) is not only identical to the note in the sidebar, it is actually _the exact same JavaScript object_. That means that the sidebar will be updated while we type changes in the form. We want the sidebar to reflect only changes that have actually been saved. Let's change `loadNote` to load a _copy_ of a note object, rather than actually pointing at the existing note object.

The simplest way to create a copy of a JavaScript object that contains simple key/value properties is to serialize the object as JSON, and then parse the JSON to turn it back into an object.

```javascript
$scope.loadNote = function(note) {
  $scope.note = JSON.parse(JSON.stringify(note));
};
```

That does the trick, but let's extract that object-copying behavior into its own function.

```javascript
$scope.cloneNote = function(note) {
  return JSON.parse(JSON.stringify(note));
};

$scope.loadNote = function(noteID) {
  $scope.note = this.cloneNote(this.findNote(noteID));
};
```

Things are kind of working, so let's commit.

### [[Next: Updating Notes, and Custom Directives|10 Updating notes & Custom directives]]
