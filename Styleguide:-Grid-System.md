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


### Basic Structure

### Semantic Use

### DOM-based Manual Use

- - -

## Utilities

### Responsive

### Column Shifting

### Use Grid Math/Values Elsewhere

- - -

## Best Practices

#### With DOM-based Manual Use
* Separate out structure from content

- - -

## Outstanding Questions and Issues

