# Using icon fonts

We've implemented a new, fully accessible method of using icon fonts 
in our platform. Much of the usage will look familiar as we still 
rely on our Font Awesome 4.3 set of CSS class-based icons. However, 
we now offer a graceful fallback for instances where either the icon 
font doesn't load, or when users specifically choose to not let them 
load. This brief guide will introduce our new method to you and show 
you some simple markup to get up and running.

## Additional libraries

In addition to our Font Awesome 4.3 set of icons, we are utilizing 
a custom [Modernizr](http://modernizr.org) which determines if the 
browser can actually process `@font-face` CSS rules. We're also 
using [A Font Garde](https://github.com/filamentgroup/a-font-garde), a small CSS and JS file offered by The 
Filament Group.

### Modernizr

The custom version of Modernizr we are using simply checks if the 
browser is capable of a) `@font-face` and b) `generated content`. 
If the browser is capable (and in almost every instance they will be
) two classes are appended to the `html` element indicating as such.

### A Font Garde

The second library consists of a simple CSS and JS file. The JS file 
leverages the custom Modernizr and attempts to render a few random 
glyphs from the specified font name. If this 
test passes, a third class is appendd to the `html` element - the 
name of the icon font we're using (i.e., `fontawesome`).

The CSS file then handles the display of the icons based on a number 
of markup use cases, which I'll explain next.

## Options

You have three options:

* fallback with text
* fallback with an image
* fallback with a glyph

### Fallback with text

In this case, text is used in place of the icon font if it isn't 
available. This is the simplest to implement.

```
<span class="icon-fallback-text">
    <span class="icon fa fa-pencil" aria-hidden="true"></span>
    <span class="text">Edit</span>
</span>
```

If the icon font - `fa-pencil` - doesn't load, the text "Edit" will 
appear instead, allowing this action to continue to be useful and 
make sense.

### Fallback with an icon

Here, we'll leverage CSS background images if the icon font isn't 
available.

```
<span class="icon-fallback-img">
    <span class="icon fa fa-pencil" aria-hidden="true"></span>
    <span class="text">Edit</span>
</span>
```
__Markup__

```
.fa-pencil {
    background: url('path/to/pencil.svg') center center no-repeat;
}
```
__CSS__

### Fallback with a glyph

Finally, you may use a unicode glyph as a fallback, but only if an 
appropriate and similar glyph is avialable. You can find unicode 
glyph tables online.

```
<span class="icon-fallback-glyph">
    <span class="icon fa fa-pencil" aria-hidden="true"></span>
    <span class="text">Edit</span>
</span>
```
__Markup__

```
.fa-pencil {
    content: "\uE265";
}
```
__CSS__

## Initialization script

All of this is initialized by a final piece of JavaScript that 
should be loaded __after__ the previous scripts. If using Require, 
then you'll want to define the above scripts at the top as 
dependencies.

```
define([
    'afontgarde.js'
    ], function() {

    AFontGarde('fontawesome', { // font icon font family
        // Check a few random icons to see if our font loads
        glyphs: '\uE621\uE622\uE623'
    });
});
```

## RequireJS

Finally, all of these are RequireJS ready.

Enjoy!