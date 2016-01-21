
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

#### Port blocking error

The app uses `browser-sync` to allow you to preview pages on network connected devices. To make that happen, webpages are actually served on *two* ports, usually `3000` **and** `4000`. Occassionaly, when restarting `gulp`, you may get an error that looks like this:

```bash
Error: listen EADDRINUSE 127.0.0.1:3000
    at Object.exports._errnoException (util.js:874:11)
    at exports._exceptionWithHostPort (util.js:897:20)
    at Server._listen2 (net.js:1234:14)
    at listen (net.js:1270:10)
    at net.js:1379:9
    at GetAddrInfoReqWrap.asyncCallback [as callback] (dns.js:63:16)
    at GetAddrInfoReqWrap.onlookup [as oncomplete] (dns.js:82:10)
[14:35:18] [nodemon] app crashed - waiting for file changes before starting...
```

If you do, you'll need to clear the port process, which you may be able to do by killing the terminal session. 

You can also kill port processes on the command line:

Linux
```bash
$ fuser -k 3000/tcp
```

Mac
```bash
$ lsof -i tcp:3000
```

#### Next: [Working with HTML templates](Working-with-HTML-templates)



