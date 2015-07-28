## Google Fonts
Let's add a pair of Google fonts to our project. Rather than actually add the font files directly to our project, we'll just hotlink it from a CDN (Content Delivery Network) since Google so graciously provides one.

Add the stylesheet link just above `app.js` in the header of the index page.
_app/index.html_

```html
  <link rel="stylesheet" href="http://fonts.googleapis.com/css?family=Merriweather:400,300,300italic|Oxygen:400,300,700">
```

Next, add the following rule to the top of `app.css` itself.

_app/app.css_

```css
/* other stuff */
body {
  font-family: 'Merriweather';
  font-size: 1.5em;
}
```

If you refresh, the body text should appear in a lovely serif font.

Let's commit:

```shell
$ git add .
$ git commit -m "Add Merriweather and Oxygen fonts from Google."
$ git push
```

### [[Next: Layout and Style|05 Layout and Style]]
