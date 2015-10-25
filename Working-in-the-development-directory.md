
Once the generator has created your project, you should have a directory with folder structure like this:

![](directories.png)

Your project is separated into two main directories: a `build` and a `public` folder.

(The `node_modules` directory contains programs used by the app. Nevermind it.)

#### Build

The `build` directory is the development directory. It contains un-minified stylesheets and scripts, raw images and html templates.

It is your working directory where you'll write all your code and place all your static assets like CSS stylesheets and images.

#### Public

The `public` directory contains the rendered webpage and minified static assets that will be published.

As you make changes in your `build` directory, your project will be automatically compiled in the `public` directory.

Generally, you'll never need to look at the files in this folder, though it may help you better understand exactly what's getting rendered and published from this folder.



