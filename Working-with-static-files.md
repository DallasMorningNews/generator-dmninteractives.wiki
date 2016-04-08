Static files like CSS, JS and images should be placed in the `build/static` directory. They will be rendered into the `public` folder and can be referenced by a relative address. For example:

```html
<script type="text/javascript" src="js/myDataviz.js"></script>
```

**Note:** Static files that are no longer needed will need to be manually deleted from the public directory.   

- [JS, CSS and SCSS](#js-css-scss)
    + [Minifying static files](#minifying-static-files)
    + [Bundling static files](#bundling-static-files)
    + [Vendor scripts](#vendor-scripts)
    + [JSON data](#json-data)
    + [SCSS](#scss)
- [Images](#images)
    + [Resizing images](#resizing-images)
- [Other assets](#other-assets)

---

## JS, CSS, SCSS

#### Bundling static files

It's always a good idea to bundle JS and CSS files into a single file to save your reader multiple HTTP requests that can slow a page down, especially on mobile.

The app is designed to do much of that work for you.

Any javascript file or CSS stylesheet whose filename begins with a plus sign, e.g., `+styles.css`, will be bundled by the app into a single file already included in the template. 

As a general rule, if your script or stylesheet should be applied across all pages, in your project, i.e., a common script, it should be bundled. If it only applies to a single page in a multi-page project, then you may consider not bundling the file, in which case you can create free-standing files without the plus. These will be copied (and minified) as they are and will need to be linked to in the head or foot section of individual pages.

**Important:** When bundling, all files are combined in alphabetical sort order. That means style rules in a stylesheet later down in the alphabetical order *may override* styles in a higher file.

#### Minifying static files

All CSS and JS scripts are minified by the app during the publishing step and rendered into the `publish` directory. 

JS files are minified using UglifyJS2, so be aware variable names will be mangled. 

#### Vendor scripts

When you generated your app, all your selected dependencies were put into the `build/static/vendor` folder. 

These files are minified and bundled into two files: 
- `dependency-bundle.css`
- `dependency-bundle.jss`

These files are loaded into the template **before** your custom scripts and stylesheets so they can be overwritten.

Use [bower](http://bower.io/#getting-started) to install additional dependencies into this directory.


#### JSON data

JSON data is copied to the `public/js` folder, directly. You can reference these files in your code like this:

```html
<script type="text/javascript">
    $.getJSON( "js/data.json", function( data ) {
        ...
    })
</script>
```

#### SCSS

First, SASS/SCSS is awesome and incredibly easy to use. [Go try it!](http://sass-lang.com/guide)

If an SCSS filename begins with a plus sign, e.g., `+custom.scss`, the app will rendered it into the `build/static/css/common` and will bundle it with other stylesheets. 

If the filename does not begin with plus, the file will be rendered into the `build/static/css` directory and will not be bundled.

If the file begins with an underscore, e.g., `_colors.scss`, sass will treat it as a partial and not render it.


## Images

Put images in `build/static/images`.

#### Resizing images

It's always best to resize large images so that a reader loading your site on their mobile phone or tablet isn't taxing their data connection with unnecessarily large file sizes.

The app does this for you.

Images put in the build directory `build/static/images/` are automatically resized into responsive copies at 5 widths: 3000px, 2400px, 1800px, 1200px and 600px. To use the smaller-sized images on smaller screens, use the `srcset` syntax in your image tags:

```html
<img 
    srcset="images/cat-600.jpg 600w, images/cat-1200.jpg 1200w, images/cat-1800.jpg 1800w, images/cat-2400.jpg 2400w, images/cat-3000.jpg 3000w"
    sizes="(min-width: 1px) 100vw, 100vw"
    src="images/cat-1800.jpg"
    alt="A black cat"
/>
```

If that seems like a lot of code to write, **you're right!**

For your convenience, you can use a Nunjucks [macro](https://mozilla.github.io/nunjucks/templating.html#import) to quickly fill out an `img` tag with the correct responsive attributes.

```html
<!-- For an image, cat.jpg -->
{{ img.jpg('cat','A black cat') }}
```

Passing, first, the base filename (excluding the extension) and, second, the ALT text to the macro creates an image tag like this:

```html
<img 
    srcset="images/cat-600.jpg 600w, images/cat-1200.jpg 1200w, images/cat-1800.jpg 1800w, images/cat-2400.jpg 2400w, images/cat-3000.jpg 3000w"
    sizes="(min-width: 1px) 100vw, 100vw"
    src="images/cat-1800.jpg"
    alt="A black cat"
    class = ""
    id = ""
/>
```

You can also explicitly set the `id`, `class` and `sizes` attributes on the created tag.

```html
<!-- For an image, cat.jpg -->
{{ img.jpg('cat','A black cat', class='catpic', id='fluffy', sizes='(min-width: 1500px) 1400px, 90vw' ) }}
```

There's also a png macro:

```html
<!-- For an image, dog.png -->
{{ img.png('dog','A golden retriever') }}
```

**If you'd prefer not to resize your image**, simply give it a filename beginning with an underscore, e.g., `_myDog.jpg` and the app will copy the file to the preview directory without resizing it.

SVGs and all other image formats, i.e., not PNG or JPG, will be copied this way.

**Note:** Because resizing images is a time-consuming task, they are not processed as part of the default gulp queue when you run `gulp` (like SCSS files are, etc.). Instead, the app will watch for new images added to the `images/` folder and resize them individually **while gulp is running**. 

If you place images in the folder while gulp *is not* running, you'll need to tell gulp explicitly to process them.

```bash
gulp img
```

## Other assets

Put all other assets -- video, audio and CSVs -- in the `build/static/assets` folder. They will be copied wholesale to `preview` and `publish`.

#### Next: [Publishing a project](Publishing-a-project)