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
* maintain tab order
* embrace the focus ring
* use what's necessary and don't over-engineer

---

## Recipes and Snippets
* [HTML5 Doctype](#html5-doctype)
* [Landmarks and Roles](#landmarks-roles)
* [Native HTML5 Elements](#native-html5-elements)
* [Tab Order and Focus](#tab-order-focus)
* [Using Icon Fonts](#using-icon-fonts)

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
```
<header role="banner">
    ...
</header>
```

#### Navigation
```
<nav role="navigation">
    ...
</nav>
```

#### Main
```
<main role="main">
    ...
</main>
```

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

#### Footer, contentinfo
```
<footer role="contentinfo">
    ...
</footer>
```

- - -

### <a name="native-html5-elements"></a> Native HTML5 elements
It's important to understand the native roles of elements and use them accordingly. Adding an ARIA 
role that isn't native to the element will override the elements' role and cause confusion for both 
users and applications.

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

#### `aria-hidden`
Make sure to include `aria-hidden="true"` with all icons. Otherwise screen readers will try to 
announce the icon which could confuse users.



---
---
---
---


## General

- - -

## Guidelines

## Accessibility Recipes
* [Tab order and focus outlines](#tab-order)
* [Links](#links)
* [Images/Figures](#images-alt)
* [Forms](#forms)
* [Contrast](#contrast)

### <a name="tab-order"></a> Tab order and focus outlines
For many users, the mouse is a means of interacting with the Web. For others, interactions are performed by the keyboard. For keyboard users, the tab order is very important to a positive experience.

#### What is tab order?
When a web page loads, the browser automatically assigns a tab order based on the markup structure, going from top to bottom. While it is possible to override the default order using `tabindex` on an element, it's best in almost every case to let the browser handle this.

#### When is it okay to set tab order?
While we don't advise every setting the tab order, we do recommend using `tabindex="-1"` on elements that will need to receive programmatic focus. `tabindex="-1"` doesn't interrupt the browser default order, but instead allows certain elements to receive focus through scripting.

#### Example of `tabindex`
```
<section class="modal" tabindex="-1" aria-hidden="false">
    <h2>Modal title</h2>
    <p>Something you need to know right now that was initiated via a button underneath.</p>
    <button>Okay</button>
</section>
```

#### Deciphering what's going on
In the above code we have a modal. In theory, this modal was initially hidden and then shown with some action. Clicking on the button or link or whatever it was, programmatically caused this modal to appear. By setting its `tabindex` to `-1` we can send focus to the modal. If we didn't do this, focus would still be on the button that was clicked to open this modal, and the user would never be presented with the information in the modal.

Additionally, we're changing the value of `aria-hidden` to `false` so that the content within can be announced.

When this modal is closed, we set `aria-hidden` back to `true` and send focus back to the element that launched this modal.

### <a name="links"></a> Links
Links are the backbone and foundation of the Internet. Without them, we have no Internet. Links should look like links and _not_ look like its surrounding content. Additionally, there should be nothing that looks like a link unless it _is_ a link.

A good example of this would be how Github (this page you're reading) handles links. Links are blue while the text is black. It is extremely clear what is clickable and what is not.

#### Links as buttons and buttons as links
A good rule of thumb to remember is: "Links *go*; buttons *do*". Meaning, if you're navigating somewhere, you'll want to use a link. If you're doing something on the current page, you'll want to use a button.

Rather than styling links to look like buttons, just use a button! Likewise, rather than styling a button to look like a link, use a link. This of course assumes the rule is sound.

#### Example
This is a paragraph, and [within it](#) is a link. Can you find the link?

```
This is a paragraph, and <a href="#">within it</a> is a link. Can you find the link?
```

### <a name="images-alt"></a> Images/Figures and `alt` attributes
Images can help convey certain information and can add interestingness to your web pages. Images that provide context for content or that are useful, should always have an `alt` attribute. The `alt` attribute provides alternative text for non-sighted users that briefly explains what the image is. When `alt` attributes are used properly, they can even assist visually impaired users better make sense of the content. However when used improperly they can hurt accessibility big time.

#### Using `alt` attributes
* *DO* use on images that are relevant to the context
* *DO NOT* use on images that are decorative

#### What's this about `figure`?
Glad you asked! HTML5 offers a new element: `figure` and within it `figcaption`. Images that are inline with your content should be in a `figure`. The `figcaption` should be the images caption, if applicable.

#### Example
```
<figure>
    <img src="/location/to/image.png" alt="A sad looking kitten">
    <figcaption>A sad looking kitten</figcaption>
</figure>
```

### <a name="forms"></a> Forms
asdf

#### Labels
#### Input elements
#### HTML5 input elements
#### Buttons and button roles

### <a name="contrast"></a> Contrast
Providing enough contrast makes your content easier to consume. For those with vision impairments or with old/aging eyesight, contrast is extremely important. The ability to differentiate between black and white is super easy. In contrast (pun intended) the ability to differentiate between light gray on a dark gray is more difficult. This difficulty is more pronounced for those with vision impairments.

Best practices state require:
* a contrast ratio of *4.5:1* for normal sized text (paragraphs, lists, etc.)
* a contrast ratio of *3:1* for larger text (headings, etc.)

[Learn more about accessible contrast](http://webaim.org/resources/contrastchecker/) and check your contrast with this [interactive tool](http://leaverou.github.io/contrast-ratio/).

- - -

## Other Accessibility Links