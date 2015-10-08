# General

This document is supplemental to our main styleguides:

* [General Front End Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-General)
* [Accessibility Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-Accessibility)
* [HTML Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-HTML)
* [Forms Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-Forms)
* [Sass & CSS Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-Sass-&-CSS)
* [JavaScript Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-JavaScript)

Additionally, there are two main sections you should focus on:

* [Using icon fonts](#using-icon-fonts)
* [Updating the icon font set](#updating-font-set)

---

## <a name="using-icon-fonts"></a> Using icon fonts

Icons are used to make certain actions more visible at-a-glance 
and can sometimes reduce on-screen clutter and wordiness. Icon 
fonts are a relatively new method that use scalable images (very 
similar to fonts) instead of pixel graphics. Some advantages of 
icon fonts are that they use many of the same CSS styles as fonts, 
such as size, color, line-height, etc.

When using icon fonts in your markup, consider its purpose as 
there are different use cases, each with different accessibility 
practices.

Misusing icon fonts and not being mindful of users with 
disabilities or other impairments, may severely hurt the user 
experience and usability of the interface.

We've implemented a new, fully accessible method of using icon fonts 
in our platform. Much of the usage will look familiar as we still 
rely on our Font Awesome 4.3 set of CSS class-based icons. However, 
we now offer a graceful fallback for instances where either the icon 
font doesn't load, or when users specifically choose to not let them 
load. This brief guide will introduce our new method to you and show 
you some simple markup to get up and running.

### EdX icon fonts

EdX uses a custom set of icon fonts built using the Icomoon 
service. Icomoon is a free service that offers various collections 
of free-to-use icon fonts with which you can build a customized 
set. In addition to creating a custom set of icons, Icomoon lets 
you manage them at any time. We chose Icomoon because it offers a 
number of different font filetypes in addition to normal CSS-based 
icon fonts, giving us more accessible options.

### Additional libraries

In addition to our Font Awesome 4.3 set of icons, we are utilizing 
a custom [Modernizr](http://modernizr.org) which determines if the 
browser can actually process `@font-face` CSS rules. We're also 
using [A Font Garde](https://github.com/filamentgroup/a-font-garde), 
a small CSS and JS file offered by The Filament Group.

#### Modernizr

The custom version of Modernizr we are using simply checks if the 
browser is capable of a) `@font-face` and b) `generated content`. 
If the browser is capable (and in almost every instance they will be
) two classes are appended to the `html` element indicating as such.

#### A Font Garde

The second library consists of a simple CSS and JS file. The JS file 
leverages the custom Modernizr and attempts to render a few random 
glyphs from the specified font name. If this test passes, a third 
class is appenddd to the `html` element - the name of the icon font 
we're using (i.e., `fontawesome` in the platform and `edx-icons` in 
the pattern library).

The CSS file then handles the display of the icons based on a number 
of markup use cases, which I'll explain next.

### Options

You have four options:

* purely decorative; no fallback
* fallback with text
* fallback with an image
* fallback with a glyph

#### No fallback (the icon is purely decorative)

In some cases you may have an icon alongside text. An example might be a button with a trash can icon and text "Delete". Since there is visible text that describes the action, a fallback for the icon isn't necessary.

**HTML**
```
<span class="icon-fallback-text">
    <span class="icon icon-pencil" aria-hidden="true"></span>
    <span class="text">Edit</span>
</span>
```

#### Fallback with text

In this case, text is used in place of the icon font if it isn't 
available. This is the simplest to implement.

**HTML**
```
<span class="icon-fallback icon-fallback-text">
    <span class="icon icon-pencil" aria-hidden="true"></span>
    <span class="text">Edit</span>
</span>
```

If the icon font - `icon-pencil` - doesn't load, the text "Edit" will 
appear instead, allowing this action to continue to be useful and 
make sense.

#### Fallback with an image

Here, we'll leverage CSS background images if the icon font isn't 
available.

**HTML**
```
<span class="icon-fallback icon-fallback-img">
    <span class="icon icon-pencil" aria-hidden="true"></span>
    <span class="text">Edit</span>
</span>
```

**CSS**
```
.icon-pencil {
    background: url('path/to/pencil.svg') center center no-repeat;
}
```

#### Fallback with a glyph

Finally, you may use a unicode glyph as a fallback, but only if an 
appropriate and similar glyph is available. You can find unicode 
glyph tables online.

_Note, because unicode glyphs vary from platform to platform, and because screen readers will speak the description (i.e., "black spade") of the glyph, we do not recommend using this method._

**HTML**
```
<span class="icon-fallback icon-fallback-glyph">
    <span class="icon icon-pencil" aria-hidden="true"></span>
    <span class="text">Edit</span>
</span>
```

**CSS**
```
.icon-pencil {
    content: "\uE265";
}
```

_Note that omitting the `icon-fallback` class will assume the icon is decorative and not provide a fallback._

### Initialization script

All of this is initialized by a final piece of JavaScript that 
should be loaded _after_ the previous scripts. If using Require, 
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
_the initialization script_

### RequireJS

Finally, all of these are RequireJS ready.

Enjoy!

---

## <a name="updating-font-set"></a> Updating the icon font set

We've custom built our set of icons to provide nearly every useful 
option that may exist. But, if you need an icon that isn't in this 
set, or if you find yourself wanting to slim down the set to save 
weight, doing so is easy.

### Using the Icomoon service

Our font icon set contains the following files:
```
edx-icons
|-- edx-icons.ttf
|-- edx-icons.woff
|-- selection.json
```
_The TTF and WOFF files are the actual icon fonts. The third file 
is the stored settings for our customized build._

Navigate to [Icomoon's free online app](https://icomoon.io/app/#/select) 
and click "Import Icons" in the top header bar. You will be 
prompted to upload your settings file. Find `selection.json` on the 
system and upload it to the app.

The screen will update, automatically loading and selecting all of 
the icons in our set.

You can click an icon that is already selected to remove it from the 
set, or search for additional icons to add to the set. It is 
important to note that you may add icons from a number of different 
font icon packs; you aren't limited to the Font Awesome pack.

At the bottom of the screen are three buttons: "Generate SVG, PNG, PDF", 
"Selection (number)", and "Generate Font". To generate individual 
image files, click the first button. While we don't include images 
in our pattern library, this option is important should you wish to 
use the A Font Garde fallback method of an image instead of a glyph 
or text.

To generate the font files click the third button.

Both options allow you further define and customize your icon font 
set, but this JSON file should pre-set all of that for you.

Once you've downloaded your updated icon font set, simply upload 
the individual files or folders to the platform, overwriting any 
existing files if desired.

### Updating the icon variables

Next, you'll want to find the CSS file with all of the font icon 
variables (likely `edx-icons.css`) and copy the icon styles. Then, 
paste those styles into `/pattern-library/sass/components/_icons.scss` 
overwriting the previous matching rules.

For specificity, we'll want to add the name of our icon class to 
the front of each `.icon`. An example of this can be seen on the 
[pattern library file](https://github.com/edx/ux-pattern-library/blob/master/pattern-library/sass/components/_icons.scss) 
of the same.

An example would be:

**before**
```
.icon-pencil:before
```

**after**
```
.edx-icon .icon-pencil:before
```

## Protip: testing your fallbacks

Test to ensure your fallbacks are working by disallowing sites to use their own fonts . Firefox allows you to do this easily by navigating to `Preferences` -> `Content` and clicking "Advanced" next to Fonts & Colors. Once there, uncheck the checkbox that says "Allow pages to choose their own fonts, instead of my selections above".

By default all fonts on the site will load in Times New Roman (or whatever font you've got your default set to), preventing alternate font families from being loaded, forcing the icon fonts to use their fallbacks.

And that's it, enjoy!
