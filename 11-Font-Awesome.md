## Fonts

It would be nice if we had a nice little icon to complement the text on our "New Note" button.

Let's add another dependency to our project: [Font-Awesome](http://fortawesome.github.io/Font-Awesome/), a popular icon webfont.

First, let's see if bower can find it:
```shell
$ bower info font-awesome
```

Looks like we are in business. Let's install it! Add it to `bower.json`

_bower.json_

```javascript
    "font-awesome": "4.4.x"
```

Again, don't forget to add a comma to the line above.

Now run:

```shell
npm install
```

Then, you should be able to add this to `index.html`:

_app/index.html_

```html
  <link rel="stylesheet" href="bower_components/font-awesome/css/font-awesome.min.css">
```

And verify that it's working by adding this `<i>` tag to `sidebar.html`:

_app/sidebar.html_
```html
<nav id="sidebar">
  <button class="new-note btn btn-default" ng-click="clearNote()">
    <i class="fa fa-plus-circle"></i>
    New Note
  </button>
```

If you refresh the page, you should see a nice little icon.

Let's commit:

```shell
$ git add .
$ git commit -m "Add font-awesome."
$ git push
```

### [[Next: Deleting Notes|12 Deleting Notes]]
