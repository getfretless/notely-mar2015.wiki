A simple `<textarea>` is a little limiting for the kind of semi-rich notes we want to create.

Let's add a JavaScript richtext editor!

After a little Googling, I found this one that looks nice, and also works with Angular, which can be important, because rich text editors usually replace the contents of a textarea with a new element with certain behaviors, so it's important to check for compatibility. I tried this first with `wysihtml5-bootstrap`, but the binding would show up as the literal text string `{{ note.body_html }}`, and the bindings didn't work. I probably could have made it work, but this let's us look at custom html elements with Angular.

_bower.json_

```javascript
    "font-awesome": "4.2.x",
    "textAngular": "1.3.x"
```

We specified version `1.3.x` since that's what's newest, according to the [README on GitHub](https://github.com/fraywing/textAngular). Run `npm install` and you should see something like this:

```shell
textAngular#1.3.0-pre9 app/bower_components/textAngular
```

That means it installed version `1.3.0-pre9` into `app/bower_components/textAngular`.

This also installed some dependencies to [textAngular](https://github.com/fraywing/textAngular), but we don't need to specify those, although we do need to find their paths under `app/bower_components` and include them in our HTML document.

To find out what exactly we need to specify, and in what order, let's [look at the documentation here on GitHub](https://github.com/fraywing/textAngular).

We'll need to remove the leading slash, since we are using a relative path to `bower_components`, but otherwise this should work.

_app/index.html_

```html
...
  <link rel='stylesheet' href='/bower_components/textAngular/src/textAngular.css'>
  <script src='/bower_components/textAngular/dist/textAngular-rangy.min.js'></script>
  <script src='/bower_components/textAngular/dist/textAngular-sanitize.min.js'></script>
  <script src='/bower_components/textAngular/dist/textAngular.min.js'></script>
</body>
```

We also need to replace the `<textarea>` tag with the special `<text-angular>` tag as also shown on the README.

_app/views/notes.html_

```html
<text-angular name="body_html" ng-model="note.body_html" placeholder="Just start typing..."></text-angular>
```

We also need to provide the the dependency to `textAngular` to our module, this mixes in the behavior to transform the non-standard HTML `<text-angular>` tag. Angular will replace this with a `<textarea>` that works the way the textAngular javascript library sets it up, and also with the 2-way data binding we love.

_app/notes/notes.js_

```javascript
var noteApp = angular.module('notely.notes', ['ngRoute', 'textAngular']);
```

If we reload the page, hopefully we'll see a nice row of buttons to make things bold or underlined or change font sizes, etc. If you click notes in the sidebar, you'll see our bindings are still intact.

The gray well is starting to look a little strange to me, so let's remove it.

_app/index.html_

```html
<main>
  <!-- BEGIN main content -->
  <div ng-view></div>
  <!-- END main content -->
</main>
```

That looks a lot nicer now. The *flat* look is so hot right now.

Let's customize the toolbar, since we don't want or need all those things. If you check out [the Wiki](https://github.com/fraywing/textAngular/wiki/Customising-The-Toolbar), we can see that the buttons are customizable. So, lets cut them down to just a few key ones.

_app/notes/index.html

```html
    <text-angular
      name="body_html"
      ng-model="note.body_html"
      ta-toolbar="[
        ['bold', 'italics', 'underline'],
        ['ul', 'ol', 'indent', 'outdent'],
        ['html'],
        ['insertLink']]"
      placeholder="Just start typing..."></text-angular>
```

Now we have a much nicer toolbar, but could use a little bit of space between the toolbar and the textarea. Let's add a little bit of css to our stylesheet.

(show how to inspect the dom, to play with the styles)

_app/app.css_

```css
.ta-editor {
  margin-top: 0.5em; }
```

Much better.

There's a way we can display the note body_html, if we wanted to, by adding the `ta-bind` directive, and then binding to `note.body_html` instead of `note.body_text`. Here's what that would look like:

```html
<div class="note-body" ta-bind ng-model="note.body_html"></div>
```

I like it better as just a text version, but do whatever you like best.

Let's commit.

### [[Next: Logging In|14 Logging in]]
