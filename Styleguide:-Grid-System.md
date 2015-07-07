# General

This document is supplemental to our main styleguides:
* [General Front End Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-General)
* [Accessibility Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-Accessibility)
* [HTML Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-HTML)
* [Forms Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-Forms)
* [Sass & CSS Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-Sass-&-CSS)
* [JavaScript Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-JavaScript)

---

# Grid System
A grid is a structure comprising a series of horizontal and vertical lines which intersect and are then used to arrange content. A **grid system** is a grid design which has been designed in such a way that it can be applied to several different uses (pages, specific areas, contexts, media) without altering it’s form.

## About the Grid System
The Pattern Library grid system is:

* leverages Susy (susy.oddbird.net) for grid utilities, math, and Sass syntax
* leverages Breakpoint Sass (breakpoint-sass.com) for breakpoint and media query management
* fluid by default (%-based widths are set by Susy)
* RTL friendly
* controllable via Sass (which keeps your grid rules at that layer + your semantic markup clean)
* responsive in nature, using predefined, customizable breakpoints.

- - -

## Configuration
Set up and customization of the Pattern Library's grid system can be edited in the following areas:

### Basic (through Sass variables)
These Pattern Library variables have been added for easier customization of Susy settings and edX UI parameters:

```scss
// grid - dimensions
$grid-max-width:                rem(1170) !default; // max width grid will expand to
$grid-column-count:             12 !default; // column count
$grid-gutter-width:             (1/3) !default; // gutter width (based on calculated column width)
$grid-container-position:       center !default; // position the grid
$grid-gutter-position:          after !default; // how/where to calculate gutters in general
$grid-manual-gutter-position:   inside !default;
$grid-column-width:             false !default;  // set to false for fluid
$grid-debug-color:              rgba(203, 89, 141, 0.33) !default; // debug color
```
See Susy's setting documentation for more detail - http://susy.readthedocs.org/en/latest/settings/.

Breakpoints are defined, according to our general guidelines, in a similar simple manner:

```scss
// grid - breakpoints
$bp-screen-sm:  320px !default;
$bp-screen-md:  768px !default;
$bp-screen-lg:  1024px !default;
$bp-screen-xl:  1280px !default;
```

### RTL/LTR
Alongside Bi-App, Susy can support a RTL or LTR layout with one setting:

```scss
// grid - configuration (susy-based)
$susy: (
    flow: rtl, // ltr/rtl values accepted
);
```

This configuration is set in the https://github.com/edx/ux-pattern-library/blob/master/_src%2Fpattern-library%2Fsass%2Futilities%2F_variables-rtl.scss and https://github.com/edx/ux-pattern-library/blob/master/_src%2Fpattern-library%2Fsass%2Futilities%2F_variables-ltr.scss files.

### Advanced (through Susy customization)
Susy has other settings (see - http://susy.readthedocs.org/en/latest/settings/) that allow for use of custom Sass mixins rather than its own (which we use to make sure Bourbon and other utilities are referenced), resetting and creating new layouts/grids, etc. These can be added per project, view, or theming customization.

- - -

## Using the Grid System
The grid system can be used in a couple of different ways. For designers and Front End Development savvy folks,they can rely on the Sass layer while keeping their DOM as semantic and simple as possible. For those less familiar with Sass/CSS, a subset of utility classes have been made which can added to structural DOM elements without editing Sass.

### Basic Structure
In general, the grid system is based off of the following structure:

```
Grid Container (will inherit the max width and positioning of the grid)
├── Row (optional if only one row, but needed to create visual breaks between two full sets of columns)
|   ├── Column (individual column in a row)
|   ├── ...
├── Gallery (special grid element that creates equal-width columns and manages their breaks)
|   ├── Gallery Item (individual item in a gallery - uniform in width to siblings)
```

* Rows (and their children columns) can be nested within columns
* Columns can span 1-12 columns in width
* Columns can be shifted left or right, also known as **pre and post-shifting**
* Galleries are similar to rows, but should be used separately for listings of items within a page layout.

### Semantic Use
When working within the Sass layer to define a layout or use the grid system, any appropriate semantic markup can be targeted (according to our [Selector guidelines](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-Sass-&-CSS#selectors)). 

Using Sass to write the basic structure involves:

* Grid Container - ``@extend grid-container;``
* Row - ``@extend grid-row;``;
* Column - ``@include span($columncount)``;

NOTE: When using the susy ``span()`` mixin, make sure you mark your first and last columns in the grid accordingly with a ``first`` or ``last`` after the $column-count)

For galleries, the following Sass is needed:

* Gallery - ``@extend %grid-gallery``
* Gallery Item - ``@include gallery($columncount per item)``

Here are examples of both markup and Sass used to create a grid.

**Example: Basic Page Layout**
```html
<div class="wrapper-content">
    <section class="content">
        <main class="content-main">
            ...
        </main>

        <aside class="content-aside">
            ...
        </aside>
    </section>
</div>
```

```scss
.content {
    @extend grid-container;
}

.content-main {
    @include span(8 of 12 first); // always set context (* of **) + note that this is the first column in the grid
}

.content-aside {
    @include span(4 of 12 last);  // always set context (* of **) + note that this is the last column in the grid
}
```

**Example: Nested Columns**
```html
<div class="wrapper-content">
  <section class="content">
    <main class="content-main">
        
        <div class="introduction">
            <div class="introduction-copy">
                <p>Donec sed odio dui. Integer posuere erat a ante venenatis dapibus posuere velit aliquet. Morbi leo risus, porta ac consectetur ac, vestibulum at eros. Aenean eu leo quam. Pellentesque ornare sem lacinia quam venenatis vestibulum. Donec id elit non mi porta gravida at eget metus.</p>
            </div>

            <div class="introduction-more">
                <h3>See Also</h3>

                <a href="">Link Title would Go Here</a>
                <a href="">Link Title would Go Here</a>
                <a href="">Link Title would Go Here</a>
                <a href="">Link Title would Go Here</a>
                <a href="">Link Title would Go Here</a>
                <a href="">Link Title would Go Here</a>
            </div>
        </div>

    </main>

    <aside class="content-aside">
      ...
    </aside>
  </section>
</div>
```

```scss
.content {
    @extend grid-container;
}

.content-main {
    @include span(8 of 12 first);
}

.content-aside {
    @include span(4 of 12 last);
}

.introduction {
    @extend grid-row; // sets introduction as new row of grid columns
}

.introduction-copy {
    @include span(5 of 8 first); // set context based on the parent/grandparent of this element
}

.introduction-more {
    @include span(3 of 8 last); // set context based on the parent/grandparent of this element
}
```

**Example: Galleries**
```html
<section class="photo-gallery photo-gallery-large">
    <figure class="photo">
        <img class="photo-source" src="http://placehold.it/200x100" alt="Puppies playing in a field">
        <figcaption class="photo-caption copy-meta">Wobbled this darn and warthog compatibly that smoothly tediously ashamed while grouped around tangibly inanimately unkindly wailed awkward</figcaption>
    </figure>

    <figure class="photo">
        <img class="photo-source" src="http://placehold.it/200x100" alt="Puppies playing in a field">
        <figcaption class="photo-caption copy-meta">Wobbled this darn and warthog compatibly that smoothly tediously ashamed while grouped around tangibly inanimately unkindly wailed awkward</figcaption>
    </figure>

    <figure class="photo">
        <img class="photo-source" src="http://placehold.it/200x100" alt="Puppies playing in a field">
        <figcaption class="photo-caption copy-meta">Wobbled this darn and warthog compatibly that smoothly tediously ashamed while grouped around tangibly inanimately unkindly wailed awkward</figcaption>
    </figure>

    <figure class="photo">
        <img class="photo-source" src="http://placehold.it/200x100" alt="Puppies playing in a field">
       <figcaption class="photo-caption copy-meta">Wobbled this darn and warthog compatibly that smoothly tediously ashamed while grouped around tangibly inanimately unkindly wailed awkward</figcaption>
    </figure>

    <figure class="photo">
        <img class="photo-source" src="http://placehold.it/200x100" alt="Puppies playing in a field">
        <figcaption class="photo-caption copy-meta">Wobbled this darn and warthog compatibly that smoothly tediously ashamed while grouped around tangibly inanimately unkindly wailed awkward</figcaption>
    </figure>

    <figure class="photo">
        <img class="photo-source" src="http://placehold.it/200x100" alt="Puppies playing in a field">
        <figcaption class="photo-caption copy-meta">Wobbled this darn and warthog compatibly that smoothly tediously ashamed while grouped around tangibly inanimately unkindly wailed awkward</figcaption>
    </figure>
</section>

<section class="photo-gallery">
    <figure class="photo">
        <img class="photo-source" src="http://placehold.it/200x100" alt="Puppies playing in a field">
        <figcaption class="photo-caption copy-micro">Wobbled this darn and warthog compatibly that smoothly tediously ashamed while grouped around tangibly inanimately unkindly wailed awkward</figcaption>
    </figure>

    <figure class="photo">
        <img class="photo-source" src="http://placehold.it/200x100" alt="Puppies playing in a field">
        <figcaption class="photo-caption copy-micro">Wobbled this darn and warthog compatibly that smoothly tediously ashamed while grouped around tangibly inanimately unkindly wailed awkward</figcaption>
    </figure>

    <figure class="photo">
        <img class="photo-source" src="http://placehold.it/200x100" alt="Puppies playing in a field">
        <figcaption class="photo-caption copy-micro">Wobbled this darn and warthog compatibly that smoothly tediously ashamed while grouped around tangibly inanimately unkindly wailed awkward</figcaption>
    </figure>

    <figure class="photo">
        <img class="photo-source" src="http://placehold.it/200x100" alt="Puppies playing in a field">
        <figcaption class="photo-caption copy-micro">Wobbled this darn and warthog compatibly that smoothly tediously ashamed while grouped around tangibly inanimately unkindly wailed awkward</figcaption>
    </figure>

    <figure class="photo">
        <img class="photo-source" src="http://placehold.it/200x100" alt="Puppies playing in a field">
        <figcaption class="photo-caption copy-micro">Wobbled this darn and warthog compatibly that smoothly tediously ashamed while grouped around tangibly inanimately unkindly wailed awkward</figcaption>
    </figure>

    <figure class="photo">
        <img class="photo-source" src="http://placehold.it/200x100" alt="Puppies playing in a field">
        <figcaption class="photo-caption copy-micro">Wobbled this darn and warthog compatibly that smoothly tediously ashamed while grouped around tangibly inanimately unkindly wailed awkward</figcaption>
    </figure>
</section>
```

```scss
.photo-gallery {
    @extend %grid-gallery; // creates a new gallery-based row

    .photo {
        @include gallery(3); // 3 .photo elements will be placed on the grid and a break will occur between the next three.
    }
}
```

### DOM-based Manual Use
When using only classes on DOM elements to configure a layout, **you need to separate out your structural DOM elements (the ones that will have the grid-based classes assigned to them) from your content**. The following structure is expected on your structural DOM elements:

* Grid Container - ``.grid-container .grid-manual``
* Row - ``.row``;
* Column - ``.col .col-$columncount``;

NOTE: ``.grid-manual`` is needed to invoke the grid system manually. This will make sure certain settings are turned on for columns and rows.

For galleries, the following structure is expected:

* Gallery - ``.gallery`` + ``gallery-$columncount``
* Gallery Item - ``.gallery-item``

**Example: Basic Grid System**
```html
<div class="grid-container grid-manual">
    <div class="row">
        <div class="col col-3">
            <!-- 3 columns wide -->
            <nav class="nav-global"> ... </nav>
        </div>

        <div class="col col-6">
            <!-- 3 columns wide -->
            <main class="content"> ... </main>
        </div>

        <div class="col col-3">
            <!-- 3 columns wide -->
            <aside class="utilities"> ... </aside>
        </div>
    </div>
</div>
```

NOTE: both ``.col`` and ``.col-$columncount`` are needed to render columns within a grid.

**Example: Nested Columns**
```html
<div class="grid-container grid-manual">
    <div class="row">
        <div class="col col-8">
            <!-- parent spans 8 of 12 columns -->
            ...
            
            <div class="row">
                <div class="col col-4">
                    <!-- child spans 4 of 8 columns -->
                </div>

                <div class="col col-2">
                    <!-- child spans 2 of 8 columns -->
                </div>

                <div class="col col-2">
                    <!-- child spans 2 of 8 columns -->
                </div>
            </div>

            <div class="row">
                <div class="col col-2">
                    <!-- child spans 2 of 8 columns -->
                </div>

                <div class="col col-2">
                    <!-- child spans 2 of 8 columns -->
                </div>

                <div class="col col-2">
                    <!-- child spans 2 of 8 columns -->
                </div>

                <div class="col col-2">
                    <!-- child spans 2 of 8 columns -->
                </div>
            </div>
        </div>

        <div class="col col-4">
            ...
        </div>
    </div>
</div>
```

**Example: Galleries**
```html
<div class="grid-container grid-manual">
    <!-- gallery items will take up 2 columns each -->
    <ul class="gallery gallery-2">
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
    </ul>
    
    <!-- gallery items will take up 3 columns each -->
    <ul class="gallery gallery-3">
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
    </ul>
    
    <!-- gallery items will take up 4 columns each -->
    <ul class="gallery gallery-4">
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
        <li class="gallery-item"> ... </li>
    </ul>
</div>
```

NOTE: Not all column counts are accounted for with manual DOM-based classes. 1,2,3,4,6, and 12 columns are the current options.

- - -

## Utilities
The grid system also provides several utilities to handle specific design and layout situations.

### Responsive
Considering layouts from a [mobile-first perspective](http://www.lukew.com/resources/mobile_first.asp), layouts can be defined on a per breakpoint basis.

When using the Sass layer to invoke the grid system, here's how to define specific layouts per defined breakpoint:

**Example: Sass-based responsive page layout**
```html
<div class="wrapper-content">
    <main class="content-main">
        <h1>Example News Page</h1>

        <div class="news">
            <article class="news-story">
                ...
            </article>

            <article class="news-story">
                ...
            </article>

            <article class="news-story">
                ...
            </article>

            <article class="news-story">
                ...
            </article>

            <article class="news-story">
                ...
            </article>

            <article class="news-story">
                ...
            </article>
        </div>
    </main>
    <aside class="content-supplemental">
        ...
    </aside>
</div>
```

```scss
.wrapper-content {
    @extend grid-container;
}

.content-main {
    @include span(full); // take up the whole grid by default for smaller screens
    
    // use susy-breakpoint mixin and pass media query + susy layout configuration as arguments

    // CASE: medium viewport breakpoint
    @include susy-breakpoint($bp-screen-md, $susy-default) {
        @include span(8 of 12);
    }
    
    // CASE: large viewport breakpoint
    @include susy-breakpoint($bp-screen-lg, $susy-default) {
        @include span(9 of 12);
    }
}

.content-supplemental {
    @include span(full);
    
    // CASE: medium viewport breakpoint
    @include susy-breakpoint($bp-screen-md, $susy-default) {
        @include span(4 of 12);
    }
    
    // CASE: large viewport breakpoint
    @include susy-breakpoint($bp-screen-lg, $susy-default) {
        @include span(3 of 12);
    }
}

.news {
    @extend %grid-gallery;
}

.news-story {
    @include span(full);

    // CASE: medium viewport breakpoint
    @include susy-breakpoint($bp-screen-md, $susy-default) {
        @include gallery(4 of 8);
    }
    
    // CASE: large viewport breakpoint
    @include susy-breakpoint($bp-screen-lg, $susy-default) {
        @include gallery(3 of 9);
    }
}
```

NOTE: please use or add to preset global breakpoint variables found in [_variables.scss](https://github.com/edx/ux-pattern-library/blob/master/_src/pattern-library/sass/utilities/_variables.scss) or if breakpoints are specific to your project, app, or view, create variables within the proper project sass directory.

When using the DOM-based Manual approach...

1. You are limited to the pre-defined breakpoints as part of the Pattern Library or your app/project.
2. You need to add more classes to your structural elements for specific breakpoint cases.

**Example: DOM-based Manual responsive page layout**
```html
<div class="wrapper-content">
    <div class="grid-container grid-manual">
        <div class="row">
            <main class="content-main col col-12 md-col-8 lg-col-9">
                <h1>Example News Page</h1>
                
                <div class="news gallery gallery-12 md-gallery-4 lg-gallery-3">
                    <article class="news-story gallery-item">
                        ...
                    </article>

                    <article class="news-story gallery-item">
                        ...
                    </article>

                    <article class="news-story gallery-item">
                        ...
                    </article>

                    <article class="news-story gallery-item">
                        ...
                    </article>

                    <article class="news-story gallery-item">
                        ...
                    </article>

                    <article class="news-story gallery-item">
                        ...
                    </article>
                </div>
            </main>

            <aside class="content-supplemental col col-12 md-col-4 lg-col-3">
                ...
            </aside>
        </div>
    </div>    
</div>
```

### Column Shifting
Shifting columns in a row left/right (or pre/post in Susy speak) can also be done. 

When using the Sass layer to invoke the grid system, here's how to shift columns using the Susy ``pre()`` and ``post()`` mixins

**Example: Shifting Elements Left and Right**
```html
<div class="wrapper-callout">
    <a href="" class="callout">
        <h3>I'm a callout!</h3>
        <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit. Saepe eaque excepturi recusandae ab quod adipisci nemo distinctio veritatis quidem doloremque aliquid, nostrum at sunt doloribus, accusamus sit facilis. Temporibus, sed.</p>
    </a>
</div>
```

```scss
.wrapper-callout {
    @extend grid-container;    // set as grid-container
}

.callout {
    @include span(4 of 8);
    @include pre(2 of 8);      // pushes callout 2 from left
    @include post(2 of 8);     // pushes callout 2 from right
}
```

When using the DOM-based Manual approach, you need to use the following classes on ``.col`` elements:

* ``pre-$columncount``: amount of columns to shift before element
* ``post-$columncount``: amount of columns to shift after element

```html
<div class="grid-container grid-manual">
    <div class="row">
        <div class="col col-2 pre-5 post-5">
            <!-- 2 columns wide + 5 columns shift before and after -->
        </div>

        <div class="col col-4 pre-4 post-4">
            <!-- 4 columns wide + 3 columns shift before and after -->
        </div>

        <div class="col col-6 pre-3 post-3">
            <!-- 6 columns wide + 3 columns shift before and after -->
        </div>

        <div class="col col-8 pre-2 post-2">
            <!-- 8 columns wide + 2 columns shift before and after -->
        </div>

        <div class="col col-10 pre-1 post-1">
            <!-- 10 columns wide + 1 columns shift before and after -->
        </div>
    </div>
</div>
```

### Use Grid Math/Values Elsewhere
Susy allows you to use utility functions to reference grid math and calculations elsewhere in your styling. The following are common and useful methods:

* ``span($columncount)`` function: returns the width of X amount of columns - see http://susy.readthedocs.org/en/latest/toolkit/#span-function
* ``gutter($guttercount)`` function: returns the width of X amount of gutters - see http://susy.readthedocs.org/en/latest/toolkit/#gutters
* ``container($layout)`` function: returns the width of either the default or a specifc layout's grid container - see http://susy.readthedocs.org/en/latest/toolkit/#container

* ``show-grid(overlay)`` mixin: shows the visual grid on the element you call the mixin from - see http://susy.readthedocs.org/en/latest/toolkit/#show-grid

- - -

## Best Practices
* The grid is by default 12 columns. Use this max when calculating columns per row and plan your visual breaks accordingly
* The grid should only be used for larger page and element layout, do not use this for micro-positioning of buttons, type, etc.
* Consider your layouts from a [mobile-first perspective](http://www.lukew.com/resources/mobile_first.asp), making sure that elements' default states render well on mobile and then are changed/augmented for larger viewports.
* Do not mess with the natural flow of a page/document. Organize your HTML as it should be read/presented to a user (for accessibility support).
* 
* Separate out structure from content when using the DOM-based manual approach

- - -

## Outstanding Questions and Issues

* Currently there is an issue with nesting layouts/columns using the DOM-based manual technique that has to do with Susy not having the context it needs  (see [this article for more information on susy context](http://www.zell-weekeat.com/context-with-susy/)).

