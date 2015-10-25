## Node.js

First, your computer must have [node.js](https://nodejs.org/en/download/) installed with the node package manager, [npm](https://www.npmjs.com/).

To make sure you have npm, open a console and type:

```bash
$ npm -v
```

The console should list a version number.

## Dependencies

Once you have npm installed, you'll need to install several dependencies, including the dmninteractives generator.

Be sure to Install them globally like this (may need sudo privileges):

```bash
$ npm install -g nodemon
$ npm install -g gulp
$ npm install -g yo
$ npm install -g generator-dmninteractives
```

You'll also need to make sure you have installed [GraphicsMagick](http://www.graphicsmagick.org/README.html) in order to create responsive image sets.
