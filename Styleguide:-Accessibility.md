## General
This document is meant to be referenced alongside the following styleguides:

* [General Front End Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-General)
* [HTML Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-HTML)
* [Sass & CSS Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-Sass-&-CSS)

- - -

## A few ground rules
In order to make our applications as inclusive as possible, be sure to:

* use the HTML 5 Doctype
* use native HTML elements in their natural habitat
* maintain tab order _(BT: provide link to what's tab order)_
* embrace the focus ring _(BT: What does this mean? Don't fuck with native focus styling?)_
* use what's necessary and don't over-engineer _(BT: Can you provide a good, but simple UI example here?)_

---

## Recipes and Snippets
* [HTML5 Doctype](#html5-doctype)
* [Landmarks and Roles](#landmarks-roles)
* [Native HTML5 Elements](#native-html5-elements)
* [Tab Order and Focus](#tab-order-focus)
* [Using Icon Fonts](#using-icon-fonts)
* [Form field helper text](#form-field-helper-text)
* [Figures](#figures)

### <a name="html5-doctype"></a>  HTML5 Doctype
```
<!DOCTYPE html>
```

- - -

### <a name="landmarks-roles"></a> Landmarks and Roles
Landmarks and roles provide meaningful, semantic keys to specific sections of the page. This allows 
users of assistive technology to quickly jump to designated sections. These can also act as 
supplementary "skip navigation" mechanisms.

#### Header and Banner
The `header` element tells assistive technology that the content contained within "heads up" following content.
```
<header role="banner">
    ...
</header>
```
`header`'s may be used more than once where semantic. For example, consider the following:
```
<section>
    <h2>Collection of articles</h2>
    <article>
        <header>
            <h3>Title of this article</h3>
            ...
        </header>
        ...
    </article>
    <article>
        <header>
            <h3>Another article title</h3>
            ...
        </header>
        ...
    </article>
</section>
```
In short,
* You may use any number of `header` elements in your document,
* you may only use a single `role="banner"` and it must be used on a `header` element.

#### Navigation
```
<nav role="navigation">
    ...
</nav>
```
_(BT: what are forms of navigation and what aren't that warrant a both this elem and this role?)_

#### Main
```
<main role="main">
    ...
</main>
```
_(BT: should a main role be only ever placed on a main elem or can it be placed on others?)_

#### Search
```
<div role="search">
    ...
</div>
```

#### Complementary
```
<aside role="complementary">
    ...
</aside>
```
_(BT: what content belongs inside of a complementary item?)_

#### Footer, contentinfo
```
<footer role="contentinfo">
    ...
</footer>
```

- - -

### <a name="native-html5-elements"></a> Native HTML5 elements
It's important to understand the native roles of elements and use them accordingly.

#### Form fields
Some of the more common input types that are useful to know are `text`, `email`, `tel`, and `date`.
While these new types offer improved functionality for desktops, they really shine on mobile.

```
<input type="text">
```
* Desktop: standard input field
* Mobile: normal keyboard

```
<input type="email">
```
* Desktop: standard input field
* Mobile: keyboard tailored for easy email typing, including the `@` symbol

```
<input type="tel">
```
* Desktop: standard input field
* Mobile: number pad keyboard suited for entering phone numbers

```
<input type="date">
```
* Desktop: most newer browsers display a built-in datepicker
* Mobile: usually a date spinner is presented for easy date picking

#### Buttons and Links
A good rule of thumb is: Buttons do something; links go somewhere.

Do this:
```
<button>I'll do something</button>
```

Not this (the role here isn't necessary):
```
<button role="button">I'll do something</button>
```

_(BT: Should a button always belong inside of a ``<form>`` element of some sort?)_
_(BT: Should a button always have a ``type`` attribute?)_

Or this:
```
<a href="#" role="button" class="button">Link that looks like a button</a>
```

#### Sections and Articles
You may, and are advised to use headers, asides, and footers within sections, as this helps improve 
semantics.

You may do this:
```
<section>
    <h2>This is a list of articles</h2>
    <header>
        <nav aria-label="Section">
            ...
        </nav>
    </header>
    <article>
        <h3>Article title</h3>
    </article>
    ...
    <footer>
        ...
    </footer>
</section>
```

- - -

### <a name="taborder-focus"></a> Taborder and Focus
We always want to maintain proper tab order so those who rely on keyboards can navigate the page or 
site without interruption.

_(BT: What is "proper tab order"?)_

#### When opening a modal, send focus to it

HTML:
```
<div class="modal" tabindex="-1" aria-hidden="true">
    ...
</div>
```

Script:
```
var initiator = document.activeElement;
$('.modal').show().focus().attr('aria-hidden', 'false');
```

#### When closing a modal, return focus to the initiator

_(BT: What is the initiator? Perhaps explain the scenario below some and define it for that case.)_

HTML:
```
<button class="close">Close</button>
```

Script:
```
$('.modal').on('click', '.close', function() {
    $('.modal').hide().attr('aria-hidden', 'true');
    initiator.focus();
});
```

---

### <a name="using-icon-fonts"></a> Using Icon Fonts
When using icon fonts, it's important to remember to:
* use off-screen text if the icon is displayed by itself
* hide the icon from audible output
* never use an icon without accompanying text

#### Icons with visible labels
```
<a href="#"><i class="icon fa-question-mark" aria-hidden="true"></i> Get help</a>
```

#### Icons by themselves, without a visible label
```
<a href="#"><i class="icon fa-close" aria-hidden="true"></i> <span class="sr">Close</span></a>
```

#### Using `aria-hidden`
Make sure to include `aria-hidden="true"` with all icons. Otherwise screen readers will try to 
announce the icon which could confuse users.

---

### <a name="form-field-helper-text"></a> Form Field Helper Text
Sometimes it's necessary to include helper text for a form field that's displayed below the field. 
Since screen readers read through the DOM linearly we need to ensure the helper text is announced. 

Example:
```
<form>
    <label for="email-address">Email address:</label>
    <input type="email" name="email-address" id="email-address" aria-describedby="helper-email-address">
    <span id="helper-email-address">Must be a valid email address. Example: user@domain.com</span>
</form>
```

---

### <a name="figures"></a> Figures
For semantics, wrap your images in `figures`. You can have more than one `img` within a `figure`. 
Using a `figcaption` is optional but if used, should add clarity to the `figure` whether it's a 
single image or a collection of images.

A single image with a caption:
```
<figure>
    <img src="path/to/image.png" alt="Puppies playing in a field">
    <figcaption>Samwise Gamgee enjoys watching his puppies play in the green grass</figcaption>
</figure>
```

Multiple images, or charts, with a collective caption:
```
<figure>
    <img src="chart-01-apples.png" alt="46% apples" aria-describedby="chart-caption">
    <img src="chart-01-oranges.png" alt="54% oranges" aria-describedby="chart-caption">
    <figcaption id="chart-caption">Ratios and percentages comparing apples to oranges</figcaption>
</figure>
```

_Note the use of `aria-described` here, tying the image to the caption_

- - -

_(BT: What are the rules for using ``aria-hidden`` with elements?.)_
_(BT: How can I hide elements visually but not semantically in my views/pages?.)_
_(BT: What visual content should I put in the DOM vs. in my CSS?)_