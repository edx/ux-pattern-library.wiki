# General

This document is supplemental to our main styleguides:

* [General Front End Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-General)
* [Accessibility Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-Accessibility)
* [HTML Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-HTML)
* [Forms Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-Forms)
* [Sass & CSS Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-Sass-&-CSS)
* [JavaScript Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-JavaScript)


* [Using icon fonts](#using-icon-fonts)
---

## <a name="using-icon-fonts"></a>Using icon fonts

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
rely on our Font Awesome 4.6.3 set of CSS class-based icons. This brief guide will introduce our new method to you and show you some simple markup to get up and running.


### Options

You have four options:

* purely decorative; no fallback
* fallback with text

#### No fallback (the icon is purely decorative)

In some cases you may have an icon alongside text. An example might be a button with a trash can icon and text "Delete". Since there is visible text that describes the action, a fallback for the icon isn't necessary.

**HTML**
```html
<span class="icon fa fa-pencil" aria-hidden="true"></span>
```

#### Fallback with text

In this case, text is used in place of the icon font if it isn't 
available. This is the simplest to implement.

**HTML**
```html
<span>
    <span class="icon fa fa-pencil" aria-hidden="true"></span>
    <span class="text">Edit</span>
</span>
```

If the icon font - `fa-pencil` - doesn't load, the text "Edit" will 
appear instead, allowing this action to continue to be useful and 
make sense.

**HTML**
```html
<span>
    <span class="icon fa fa-pencil" aria-hidden="true"></span>
    <span class="text">Edit</span>
</span>
```

Enjoy!