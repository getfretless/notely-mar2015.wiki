## Angular-seed setup

[Angular-seed](https://github.com/angular/angular-seed) is a bootstrapping project preconfigured to give you Angular, as well as a suite of tools to make it easy to manage dependencies and give you a directory structure that works well for Angular apps. All of this is optional, but is the recommended way to start fresh with Angular.

Let's take a look at the generated application structure, and what all the pieces are for:

```
app/                    --> all of the source files for the application
  app.css               --> default stylesheet
  app.js                --> main application module
  index.html            --> app layout file (the main html template file of the app)
  index-async.html      --> just like index.html, but loads js files asynchronously
  components/           --> all app specific modules should go here
    version/              --> version related components
  view1/                --> the view1 view template and logic
    view1.html            --> the partial template
    view1.js              --> the controller logic
    view1_test.js         --> tests for the controller
  view2/                --> the view2 view template and logic
    view2.html            --> the partial template
    view2.js              --> the controller logic
    view2_test.js         --> tests for the controller
e2e-tests/            --> end-to-end tests
karma.conf.js         --> config file for running unit tests with Karma
bower.json            --> dependency information for `bower install` (which is run during `npm install`)
package.json          --> dependency management and configuration for `npm install`
```

`package.json` and `bower.json` are probably my favorite things about using the angular-seed. They work kind of like the `Gemfile` of a Ruby project, as well as the `Rakefile`.

Let's install those dependencies. Run this:
```shell
$ npm install
```

And you'll see the `node_modules` and `bower_components` directories are added to your project with all the files angular-seed needs.
Don't worry about it adding bloat to your project, this directory is in `.gitignore`.

You can see there are versioned dependencies, so if you were to change the version number, and run `npm install` again, bower will get the correct version of whatever dependency we need.

Let's update to Angular 1.3, since angular-seed ships with a dependency on Angular 1.2:

_bower.json_
```javascript
{
  "name": "angular-seed",
  "description": "A starter project for AngularJS",
  "version": "0.0.0",
  "homepage": "https://github.com/angular/angular-seed",
  "license": "MIT",
  "private": true,
  "dependencies": {
    "angular": "1.3.x",
    "angular-route": "1.3.x",
    "angular-loader": "1.3.x",
    "angular-mocks": "~1.3.x",
    "html5-boilerplate": "~4.3.0"
  }
}
```

```shell
$ npm install
```

You should see a lot of text scroll past while it does dependency management to find the right version of everything. It should prompt you to choose a resolution if it can't find one automatically.

```shell
Unable to find a suitable version for angular, please choose one:
    1) angular#1.2.27 which resolved to 1.2.27 and is required by angular-route#1.2.27 
    2) angular#1.3.6 which resolved to 1.3.6 and is required by angular-loader#1.3.6, angular-mocks#1.3.6, angular-route#1.3.6 
    3) angular#1.3.x which resolved to 1.3.6 and is required by angular-seedPrefix the choice with ! to persist it to bower.json

? Answer:: 
```

Enter `3` and hit enter.

You should be able to start the built-in web server to see the application itself with:

```shell
$ npm start
```

And visit [http://localhost:8000/app](http://localhost:8000/app) in your web browser.

Let's commit our work this far.
```shell
$ git add .
$ git commit -m "Update to Angular 1.3"
```