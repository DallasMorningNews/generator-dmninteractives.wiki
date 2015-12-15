To use the interactives app you must have several programs installed on your computer.

## Node.js

First, your computer must have [node.js](https://nodejs.org/en/download/) installed with the node package manager, [npm](https://www.npmjs.com/).

To make sure you have npm, open your terminal and type:

```bash
$ npm -v
```

You should see a version number printed.

(If you're not yet familiar with working in the terminal, take a few minutes to watch an [introductory video](https://www.youtube.com/watch?v=-Vl4rpZVA6I) on the basics. It's not as scary as it seems.)

## Dependencies

Once you have npm installed, you'll need to install several dependencies, including the dmninteractives generator.

Be sure to install them with npm globally like this (may need sudo privileges):

```bash
$ npm install -g nodemon
$ npm install -g gulp
$ npm install -g yo
$ npm install -g generator-dmninteractives
```

#### ImageMagick

You'll also need to make sure you have installed [ImageMagick](http://www.imagemagick.org/script/index.php) in order to create responsive image sets.

Mac OSX, install [Homebrew](http://brew.sh/), if you haven't yet, and then:
```bash
brew install imagemagick
```

Ubuntu:
```bash
apt-get install imagemagick
```

#### Updating the app

Whenever updates are made to the interactives app by developers, you'll want to update your locally installed version, as well.

Check which version of the app you have installed:

```bash
npm list -g --depth=0
```

Make sure your app matches the latest version on [npm](https://www.npmjs.com/package/generator-dmninteractives):

```bash
├── generator-dmninteractives@0.1.0
```

If it doesn't:

```bash
npm update -g generator-dmninteractives
```


#### Next: [Starting a new project](Starting-a-new-project)