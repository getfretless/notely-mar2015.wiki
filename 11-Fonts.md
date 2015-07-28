## Fonts

When we added that "New Note" button, I noticed that it would be awfully nice if we had a nice little icon to complement the text, maybe something with a little plus sign?

Let's add another dependency to our project, [Font-Awesome](http://fortawesome.github.io/Font-Awesome/), to get some fancy font-based icons.

First, let's see if bower can find it:

```shell
$ bower info font-awesome
```

Looks like we are in business. Let's install it! Add it to `bower.json`

_bower.json_

```javascript
    "font-awesome": "4.2.x"
```

Again, don't forget to add a comma to the line above, and run:

```shell
npm install
```

Then, you should be able to add this to `index.html`:

_app/index.html_

```html
  <link rel="stylesheet" href="bower_components/font-awesome/css/font-awesome.min.css">
```

And verify its working by adding this to `sidebar.html` (the `<i>` tag):

_app/sidebar.html_

```html
<nav id="sidebar">
  <button class="new-note btn btn-default" ng-click="clearNote()">
    <i class="fa fa-plus-circle"></i>
    New Note
  </button>
```

If you refresh the page, you should see a nice little icon.

## Google fonts
Let's also add a custom Google font we like, but this time, we'll just hotlink it, since Google so graciously provides a CDN.

_app/index.html_

```html
  <link rel="stylesheet" href="http://fonts.googleapis.com/css?family=Merriweather:400,300,300italic|Oxygen:400,300,700">
```

_app/app.css_

```css
/* other stuff */
body {
  font-family: 'Merriweather';
  font-size: 1.5em;
}
```

If you refresh, the body text should be different (notice the serifs that weren't there before).

Let's commit:

```shell
$ git add .
$ git commit -m "Add font-awesome and Google fonts"
$ git push
```

### [[Next: Deleting Notes|12 Deleting Notes]]
