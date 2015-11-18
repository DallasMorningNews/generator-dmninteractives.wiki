When you've finished your project, publishing it is as easy as typing a single command. 

If you haven't already, exit the gulp live preview by typing `Ctrl+C` in your terminal. Then simply enter:

```bash
$ gulp publish
```

Gulp will minify your CSS and JS files and move all other assets into your `publish` folder. Then a prompt will confirm what directory to upload the publish directory to in our `interactives.dallasnews.com` S3 bucket. Gulp will upload your project and zip up your working directory (excluding `aws.json`, for security) and deposit a compressed file at the root of the new project directory for safe keeping.

Go to the address at interactives.dallasnews.com/2015/your-project to review you project.

#### Need to publish to a test directory first?

Simply run:

```bash
$ gulp publish-test
```

This will create a `test/<your project>` directory.

In order to keep the test directly clean, the next time you run `gulp-publish` this test directory **will be deleted**.


#### Need to make changes? 

Make them in your build directory, preview them in gulp, and then simply republish your project.

#### Next: [Restarting a project](Restarting-a-project)