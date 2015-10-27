We'll create a new project and initialize our app in the terminal.

First, make a new directory and move into it.

```bash
$ mkdir new-project
$ cd new-project
```

This is the "root directory" for your project. All other terminal commands in this guide should be run from this folder.

Next, we'll use our dmninteractives generator to scaffold out our working directory and download all the template files we'll need:

```bash
$ yo dmninteractives
```

The generator will prompt you to enter a name for the project, a set of AWS access keys for publishing (ask the data team) and select any other libraries you might need for your project.

![](initiate.png)

The generator will then install all dependencies the app needs. After a minute or two, the generator will finish installing dependencies and open a browser that loads a live preview of your project.

**Once your app is ready, be sure** to fill out `meta.json` with the information needed for metatagging your project.

#### Next: [Working in the development directory](Working-in-the-development-directory)
