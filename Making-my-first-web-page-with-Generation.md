This tutorial provides a quick guide into Generation 1.

## Creating the page

First, we need create a folder for own web page, call it `helloworld`. Enter on `helloworld` and create these files:

* A file called `index.html`.
* A directory called `stylesheets`.
* A directory called `scripts`.

The directory structure should be something like:

```
helloworld/
     index.html
     stylesheets/
     scripts/
```

Now, we are ready for download and install generation.

## Downloading and installing

Download the Generation 1 source code and extract all files into a new directory called `generation` inside the `helloworld/stylesheets` folder.

```
helloworld/
     index.html
     stylesheets/
         generation/  (extracted)
             index.html
             tutorial.html
             LICENSE.txt
             README.md
             css/
                 generation.css
                 pallete_basics.css
             js/
                 generation.js
     scripts/
```

And we can start to write the page!

## Writing the page

Edit the file `index.html` in the `helloworld` folder, and enter this code:

```
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8" />
        <title>Hello World</title>
        <link rel="stylesheet" type="text/css" href="stylesheets/generation/css/generation.css" />
        <link rel="stylesheet" type="text/css" href="stylesheets/generation/css/pallete_basics.css" />
        <script src="stylesheets/generation/js/generation.js" type="text/javascript"></script>
        <!-- The script link is optional, but needed for use modals -->
    </head>
    <body>
        <main class="flexible width-block height-block center">
            <h1 class="text-jumbo-3">Hello World</h1>
            <h2 class="text-ultra-big">Welcome to Generation</h2>
        </main>
    </body>
</html>
```

And open the file with your browser. We now created a simple HTML page with Generation!

**Explanation**: The `flexible` class in the `<main>` tag force to render it as a flexbox instead of a CSS block, with the `center` class this aligns the child to the center vertical and horizontally. The `width-block height-block` classes forces the items size to all parent size (the parent is the `<body>` tag, then, the flexbox occupies the page) and the `text-*` classes changes the text size.

Now, you probably want to change some classes and play with its, first, we go to create another web page:

```
<!DOCTYPE html>
<html lang="en">
    <head>
        <meta charset="utf-8" />
        <title>Hello World</title>
        <link rel="stylesheet" type="text/css" href="stylesheets/generation/css/generation.css" />
        <link rel="stylesheet" type="text/css" href="stylesheets/generation/css/pallete_basics.css" />
        <script src="stylesheets/generation/js/generation.js" type="text/javascript"></script>
        <!-- The script link is optional, but needed for use modals -->
    </head>
    <body class="flexible no-margin no-padding direction-column no-wrap align-stretch justify-space-around">
        <header class="container color-everblack o1">
            <h1>Hello World</h1>
        </header>
        <nav class="top-navigation padding-4 color-black o2">
            <a href="#">Home</a>
            <a href="#">About</a>
            <a href="http://github.com/alinarezrangel/generation">Generation 1</a>
            <a href="#">See more</a>
        </nav>
        <main class="container f1 o3">
            <section class="container">
                <h2>Latest posts</h2>
                <article class="container border bs-2 border-color-everblack">
                    <h3>Build responsive web pages with Generation</h3>
                    <p>
                        Some awesome things...
                    </p>
                </article>
            </section>
        </main>
        <footer class="container padding-32 o4 color-dark-aqua">
            Builded with Generation 1.
        </footer>
    </body>
</html>
```

Now see the page, looks more like a real web page not? you can use CSS classes for styling elements and Generation adds automatic padding, overflow, margin, color, borders, etc.
