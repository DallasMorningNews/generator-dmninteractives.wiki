All static files should be placed in the `build/static` directory.

As a rule, all scripts and stylesheets in this directory are minified and bundled to limit pageload time on the published page. 

**Important:** When bundling script files or stylesheets, all files are combined in alphabetical sort order except where otherwise specified.

All static files are rendered into the `public/static` folder.

### Vendor

When you generated your app, all your selected dependencies were put into the `build/static/vendor` folder. 

These files are minified and bundled into two files: 
- `dependency-bundle.css`
- `dependency-bundle.jss`

These files are loaded into the template **before** your custom scripts and stylesheets so they can be overwritten.

### Javascript files

All javascript files put into this folder will be bundled into one file and minified before being rendered into `public/static/js`.

This script is **already included** in the template at the foot of the HTML body in the `base.html` template.

```html
<script type="text/javascript" src="static/js/scripts.js"></script>
```

#### JSON data

JSON data is copied to the `public/static/js` folder, directly. You can reference these files in your code like this:

```html
<script type="text/javascript">
    $.getJSON( "static/js/data.json", function( data ) {
        ...
    })
</script>
```

### Stylesheets

#### CSS

CSS files, like all others, are minified and bundled into a single file. 

This file is **already included** in the head section of the `base.html` template.

```html
<link rel="stylesheet" type="text/css" href="static/css/styles.css"/>
```

#### SCSS

SCSS files are first rendered into CSS in the `build/static/css` directory. From there they are rendered into a single CSS file, minified with any other CSS files in `build/static/css` and copied to the `public/static/css` directory.

**Note:** SCSS files are bundled *before* any standard CSS files, so mind the priority order of your style rules.

### Images

Images put in the build directory `build/static/img/` are automatically resized into responsive copies at 4 widths: 2400px, 1280px, 640px and 320px. To use the smaller-sized images on smaller screens, use the following `srcset` syntax in your image tags:

```html
<img 
    src="static/img/cat.jpg"
    alt="A black cat"
    sizes="(min-width: 1px) 100vw, 100vw"
    srcset="static/img/cat-320.jpg 320w, static/img/cat-640.jpg 640w, static/img/cat-1280.jpg 1280w, static/img/cat-2400.jpg 2400w"
/>
```

#### img macro

As a convenience, you can use a Nunjucks [macro](https://mozilla.github.io/nunjucks/templating.html#import) to quickly fill out an `img` tag with the correct responsive attributes.

```html
<!-- For an image, cat.jpg -->
{{ img.jpg('cat','A black cat') }}
```

Passing, first, the base filename (excluding the extension) and, second, the ALT text to the macro creates an image tag like this:

```html
<img 
    src="static/img/cat.jpg"
    alt="A black cat"
    class= ''
    id = ''
    sizes="(min-width: 1px) 100vw, 100vw"
    srcset="static/img/cat-320.jpg 320w, static/img/cat-640.jpg 640w, static/img/cat-1280.jpg 1280w, static/img/cat-2400.jpg 2400w"
/>
```

You can also explicitly set the `id`, `class` and `sizes` attribute on the created tag.

```html
<!-- For an image, cat.jpg -->
{{ img.jpg('cat','A black cat', class='catpic', id='fluffy', sizes='(min-width: 1500px) 1400px, 90vw' ) }}
```

There's also a png macro:

```html
<!-- For an image, dog.png -->
{{ img.png('dog','A golden retriever') }}
```

#### Next: [Publishing a project](Publishing-a-project)