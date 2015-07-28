# Bootstrap and Bower setup

Now that we've committed our basic, empty project, let's add [Bootstrap](http://getbootstrap.com/) to bring some basic structure and mobile-friendly features to our HTML and CSS.

We could download all the bootstrap components manually and include them our project, but let's use some [Bower](http://bower.io/) power to do it for us.

Let's get some info about boostrap:

```shell
node_modules/.bin/bower info boostrap
```

Add a dependency for bootstrap to `bower.json`:

_bower.json_

```javascript
    "bootstrap": "3.3.1"
```

Don't forget to add a comma to the end of the line above it so it is valid javascript syntax.

```shell
$ npm install
```

The tail end of this message should tell you this:

```shell
bootstrap#3.3.1 app/bower_components/bootstrap
└── jquery#2.1.1
```

Let's add it to our application. Open `app/index.html`, and add the Bootstrap stylesheets and javascripts:

_app/index.html_

```html
...
  <link rel="stylesheet" href="bower_components/bootstrap/dist/css/bootstrap.min.css">
  <link rel="stylesheet" href="app.css">
...
  <script src="bower_components/bootstrap/dist/js/bootstrap.min.js"></script>
</head>
```

If you ever need to update a dependency, all you should need to do is issue:

```shell
$ ./node_modules/.bin/bower update bootstrap
```

And it will update `bower.json` for you and install the new packages. Provided the paths to assets don't change, you shouldn't need to update your `index.html` file.

If all that typing (of ./node_modules/bin/) is making you mad, you can install bower globally to your shell like this:

```bash
npm install -g bower
```

Let's add a boostrappy button to make sure we installed boostrap correctly:

_app/view1/view1.html_

```html
<p>This is the partial for view 1.</p>
<button type="button" class="btn btn-primary">This is a Bootstrap button</button>
```

If you save and refresh the page, you should see a nice blue boostrap-styled button.

Let's add everything we've done so far to git and commit again:

```shell
$ git add .
$ git commit -m "Add Bootstrap"
$ git push
```