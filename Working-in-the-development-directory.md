
Once the generator has created your project, you should have a directory with folder structure like this:

![](directories.png)

Your project is separated into two main directories: a `build` and a `public` folder.

(The `node_modules` directory contains programs used by the app. Nevermind it.)

- [Build](#build)
- [Public](#public)
- [Gulp](#gulp)

---

#### Build

The `build` directory contains un-minified stylesheets and scripts, raw images and html templates.

It is your working directory where you'll write all your code and place all your static assets like CSS stylesheets and images.

#### Public

As you make changes in your `build` directory, your project will be automatically compiled in the `public` directory.

This directory represents what will be published to an AWS S3 bucket.

### Gulp

The app uses [gulp](http://gulpjs.com/), a node-based task runner, to take files and code in your `build` directory and render them into your `public` directory. 

Gulp also creates an interactive working environment, watching your `build` folder for changes as you code and re-rendering HTML templates and static files. It also creates a live link to your web browser (Chrome), which lets you preview your work.

After you run the generator, gulp is started automatically and opens a browser tab with your live preview. If not, you can open a new tab with _localhost:3000_.

You can exit gulp anytime by hitting `Ctrl+C` in your terminal.

To re-launch gulp manually in your project's root directory, enter in your terminal:

```bash
$ gulp
```

As long as gulp is running, any changes you make in the `build` directory will be reflected in your `public` folder and can be published online.

**Important:** If you make any changes to your code while gulp *is not* running, these changes **will not** be picked up in your `public` directory until the next time you run `gulp` and then `gulp publish`.

#### Next: [Working with HTML templates](Working-with-HTML-templates)

