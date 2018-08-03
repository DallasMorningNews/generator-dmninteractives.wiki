### Change out the meter code.

#### Remove
In the head of `base.html`: 
```html
<script type="text/javascript">
           document.writeln('<sc' + 'ript type="text/javascript" src="https://sres.dallasnews.com/reg/js/tp_jsinclude.js' + '"></sc' + 'ript>');
    </script>
```

#### Add
In the head of `base.html`:
```html
<script type="text/javascript" src="//interactives.dallasnews.com/common/templates/v1.1/js/meter.js"></script>
```

### Ensure you're using the right fonts
#### Remove
In the head of `base.html`:
```html
<link rel="stylesheet" type="text/css" href="https://cloud.typography.com/6922714/7642152/css/fonts.css" />
<link href="https://fonts.googleapis.com/css?family=PT+Serif:400,400italic,700,700italic" rel="stylesheet" type="text/css">
```

#### Add
In the head of `base.html`: 
```html
<link href="https://fonts.googleapis.com/css?family=Montserrat:300,700%7CPT+Serif:400,400italic,700,700italic" rel="stylesheet" type="text/css">
```

#### Change
In `variables.scss`, change `$sans` to : 
```css
$sans: Montserrat, "Gotham A", "Gotham B", Arial, sans-serif;
```
In `base.scss`, `headers.scss`, and `footer.scss`, replace any font-family calls that include `'Gotham A', 'Gotham B'` with: 
```css
  font-family: Montserrat, 'Gotham A', Montserrat, 'Gotham B', Arial, sans-serif;
```