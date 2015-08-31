# General

This document is supplemental to our main styleguides:
* [General Front End Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-General)
* [Accessibility Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-Accessibility)
* [HTML Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-HTML)
* [Forms Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-Forms)
* [Sass & CSS Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-Sass-&-CSS)
* [JavaScript Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-JavaScript)

---

## Icon fonts in general

Icons are used to make certain actions more visible at-a-glance and can sometimes reduce on-screen clutter and wordiness. Icon fonts are a relatively new method that use scalable images (very similar to fonts) instead of pixel graphics. Some advantages of icon fonts are that they use many of the same CSS styles as fonts, such as size, color, line-height, etc.

When using icon fonts in your markup, consider its purpose as there are different use cases, each with different accessibility practices.

Misusing icon fonts and not being mindful of users with disabilities or other impairments, may severely hurt the user experience and usability of the interface.

## EdX icon fonts

EdX uses a custom set of icon fonts built using the Icomoon service. Icomoon is a free service that offers various collections of free-to-use icon fonts with which you can build a customized set. In addition to creating a custom set of icons, Icomoon lets you manage them at any time. We chose Icomoon because it offers SVGs in addition to normal CSS-based icon fonts, which are more accessible.

## Using icon fonts

Find out how to use icon fonts by selecting from the following use cases:
* [Icons by themselves (no accompanying text)](#icons-by-themselves)
* [Icons with accompanying text](#icons-with-text)

### <a name="icons-by-themselves"></a> Icons by themselves

#### Example

![edX social media icons](http://i.imgur.com/MfCa6RE.png?1)

#### Code

```
...
<a href="http://www.twitter.com">
    <svg class="icon icon-twitter"><use xlink:href="svgdefs.svg#icon-twitter-square"></use></svg>
    <span class="icon-text sr-only">Twitter</span
</a>
...
```
#### Explanation

Non-sighted users won't be able to see these icons so having text in the markup that can be read with a screen reader is needed. Provide appropriate `sr-only` text that describes the icon. It is this text that is announced in place of the visual icon. In this case, a screenreader may read:

_"Link, Twitter"_


- - -

### <a name="icons-with-text"></a> Icons with text

#### Example

![An icon with visible text](http://i.imgur.com/wYMIEwh.png?1)

#### Code

```
<button>
    <svg class="icon icon-pencil"><use xlink:href="svgdefs.svg#icon-pencil"></use></svg>
    <span class="icon-text">Write a review</span>
</button>
```

#### Explanation

This example is very similar to the previous one, except we're not hiding the icon text visually.

---

## Best practices

We encourage you to follow these guidelines when using icon fonts in your interfaces:
* always include accompanying text with your icon
* use the `sr-only` class on the accompanying text if you want only the icon to be displayed
* make sure your icon text clearly describes the visual icon and make sure it would make sense on its own
* remove the `title` attribute from inline SVGs if one is present (we don't want to overwhelm or confuse users with icon meanings; we want to rely on our inline `icon-text` instead)
