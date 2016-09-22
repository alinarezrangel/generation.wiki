Generation 1 provides a group of element's classes named containers. A container is an element designed for contain another elements, instead of display information (see note 1).

The main two (2) containers are: `box` and `flexible`.

## `box` container

The box container is a simple container, without padding but with margin and not have any predefined styled associated:

```
<div class="box">Hello</div>
```

### Notes

The `<html>` and `<body>` tags are rendered with an implicit `box no-margin width-block height-block`.

## `flexible` container

The flexible container renders it's content using a flexbox (flexible box), this allows to the developer or designer play with the layout, structure and behavior of the flexbox in a small, medium or big screen.

```
<div class="flexible">Hello</div>
```

The `flexible` class is the first part: you will need more flexclasses for change all behavior of the flexbox.

### Notes

Generation try to using flexboxes inclusive when the browser not supports it, Generation have some prefixes for Firefox (old), Chrome and Chromium (old), Safari, Opera and Internet Explorer, but the flexbox not work on IE six (6) and older versions.

## Some childs

These two main classes are very minimalist, for general purpose, other classes should be used when is necessary:

### `container` container (child of `box`)

The `container` class applies a style that look like a box, but add padding, margin and other attributes. This is the main container in generation (the most used):

```
<div class="container">Hello</div>
```

#### Notes

Generally, the `container` class is only applied to these elements: `div`, `section`, `article`, `header`, `footer`, `aside`, `form` (see the `form` class) and `fieldset` (see the `fieldset` class).

### `row` container (child of `flexible`)

The `row` class displays it's children in a row (if you add the `wrap` class and more screen space is needed, the `row` will split the content into multiples lines).

```
<div class="row">
    <div class="col f1">Hello</div>
    <div class="col f1">World</div>
</div>
```

#### Notes

If you need multiples rows aligned like a grid, try the `grid` class instead of using multiples `row`s inside a `box`.

