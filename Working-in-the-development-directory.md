
Once the generator has created your project, you should have a directory with folder structure like this:

![](directories.png)

Your project is separated into three main directories: a `build`, a `preview` and a `publish` folder.

(The `node_modules` directory contains programs used by the app. Nevermind it.)

- [Build](#build)
- [Preview](#preview)
- [Publish](#publish)
- [Gulp](#gulp)

---

#### Build

The `build` directory contains un-minified stylesheets and scripts, raw images and html templates.

It is your working directory where you'll write all your code and place all your static assets like CSS stylesheets and images.

#### Preview

As you make changes in your `build` directory, your project will be automatically compiled in the `preview` directory.

Generally, you'll never need to look at the files in this folder, though it may help you better understand exactly what's getting rendered.

#### Publish

The `publish` directory contains the rendered webpage and minified static assets that will be published.

Assets are moved here and copied to S3 when you run `gulp publish`.

### Gulp

The app uses [gulp](http://gulpjs.com/), a node-based task runner, to take files and code in your `build` directory and render them into your `preview` and `publish` directories. 

Gulp also creates an interactive working environment, watching your `build` folder for changes as you code and re-rendering HTML templates and static files. It also creates a live link to your web browser (Chrome), which lets you preview your work.

After you run the generator, gulp is started automatically and opens a browser tab with your live preview. If not, you can open a new tab with _localhost:4000_

You can exit gulp anytime by hitting `Ctrl+C` in your terminal.

To re-launch gulp manually in your project's root directory, enter in your terminal:

```bash
$ gulp
```

As long as gulp is running, any changes you make in the `build` directory will be reflected in your `preview` folder and can be published online.

**Important:** If you make any changes to your code while gulp *is not* running, these changes **will not** be picked up in your `publish` directory until the next time you run `gulp` and then `gulp publish`.

#### Next: [Working with HTML templates](Working-with-HTML-templates)



