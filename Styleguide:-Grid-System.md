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
```

* Rows (and their children columns) can be nested within columns
* Columns can span 1-12 columns in width
* Columns can be shifted left or right, also known as **pre and post-shifting**
* 

### Semantic Use
When working within the Sass layer to define a layout or use the grid system, any appropriate semantic markup can be targeted (according to our [Selector guidelines](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-Sass-&-CSS#selectors)). 

Using Sass to write the basic structure involves:

* Grid Container - ``@extend grid-container;``
* Row - ``@extend grid-row;``;
* Column - @include span($column-count);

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
    @include span(8 of 12 first); // always set context (* of **)
}

.content-aside {
    @include span(4 of 12 last);  // always set context (* of **)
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

### DOM-based Manual Use

- - -

## Utilities

### Responsive

### Column Shifting

### Use Grid Math/Values Elsewhere

- - -

## Best Practices
* The grid should only be used for larger page and element layout, do not use this for micro-positioning of buttons, type, etc.
* 
* Do not mess with the natural flow of a page/document. Organize your HTML as it should be read/presented to a user (for accessibility support).
* 
* Separate out structure from content when using the DOM-based manual approach

- - -

## Outstanding Questions and Issues

