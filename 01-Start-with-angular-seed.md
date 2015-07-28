## Clone the [angular-seed](https://github.com/angular/angular-seed) project

```shell
$ git clone --depth=1 https://github.com/angular/angular-seed.git notely
$ cd notely
```

## Remove its `.git` history, and initialize your own git repository

```shell
$ rm -rf .git
$ git init
$ git add .
$ git commit -m "Initial commit using angular-seed"
```

## Create a GitHub repo

Create a new repository in your GitHub account. Follow the instructions to add this repo as a remote for your local project, and push to that remote.

```shell
$ git remote add origin git@github.com:[YOUR GITHUB USERNAME]/notely.git
$ git push -u origin master
```

### [[Next: Setup|02 Setup]]
