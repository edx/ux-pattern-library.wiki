## General
This document is meant to be referenced alongside the following styleguides:

* [General Front End Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-General)
* [HTML Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-HTML)
* [Sass & CSS Styleguide](https://github.com/edx/ux-pattern-library/wiki/Styleguide:-Sass-&-CSS)

---

## Recipes and Snippets
* [HTML5 Doctype](#html5-doctype)
* [Landmarks and Roles](#landmarks-roles)
* [Native HTML5 Elements](#native-html5-elements)
* [Tab Order and Focus](#tab-order-focus)
* [Using Icon Fonts](#using-icon-fonts)
* [Form field helper text](#form-field-helper-text)
* [Figures](#figures)
* [Hiding content](#hiding-content)

---

## Other accessibility considerations
* [Hiding content](#hiding-content)
* [Using images: DOM or CSS?](#css-dom-images)
* [Embrace the focus ring](#focus-indicator)
* [Don't over-engineer](#overoveroverengineered)

---

### <a name="html5-doctype"></a>  HTML5 Doctype
```html
<!DOCTYPE html>
```

- - -

### <a name="landmarks-roles"></a> Landmarks and Roles
Landmarks and roles provide meaningful, semantic keys to specific sections of the page. This allows 
users of assistive technology to quickly jump to designated sections. These can also act as 
supplementary "skip navigation" mechanisms.

#### Header and Banner
The `header` element specifies a header for a document or section.
```html
<header>
    // Stuff here
</header>
```
The ARIA `role="banner"` is used to indicate mostly site-oriented content rather than page-specific content.
```html
<div role="banner">
    // Page header
</div>
```
* The `header` element should be used as a container for introductory content
* You can have several `header` elements in one document
* You may only use a single `role="banner"` and it must be used on a `header` element.

- - -

#### Navigation
The `nav` element represents a section of a page that links to other pages or to parts within the page: a section with navigation links. It represents its parent element (e.g., if placed within a `header`, it would represent navigation for the `header`).

The ARIA `role="navigation"` is used to indicate a collection of links to navigate the document or related documents.
```html
<nav role="navigation" aria-label="Site">
    <!-- Screen readers would announce this as "Site navigation" -->
    <ul>
        <!-- List items with links -->
        ...
    </ul>
</nav>
```
Typical forms of navigation include site navigation, section navigation, page navigation, utility navigation, and footer navigation. The `nav` element usually wraps, but isn't limited to, a `list` element.
* You may use any number of `nav` elements. They represent their parent element.
* Always use `role="navigation"`
* It is recommended to include an `aria-label` that describes the navigation, but don't use the word "navigation" itself as it'll be announced twice.

- - -

#### Main
The `main` element is used to indicate the content that relates directly to the central topic of the document.
```
<main role="main">
    ...
</main>
```
Authors are advised to use ARIA `role="main"` attribute on the main element until user agents implement the required role mapping.
* There should only be one `main` element
* As a result, there should also be only a single instance of `role="main"`

- - -

#### Search
The ARIA `role="search"` is used to define a region where search functionality is located.
```
<div role="search">
    ...
</div>
```
* Add the attribute `aria-labelledby` to the wrapper to explicitly say what the `heading` is for this section.

- - -

#### Complementary
The ARIA `role="complementary"` is used to indicate content that is complementary to the main content, yet has meaning when separated from the main content.
```
<div role="complementary">
    ...
</div>
```
* Add the attribute `aria-labelledby` to the wrapper to explicitly say what the `heading` is for this section.

- - -

#### Footer, contentinfo
The ARIA `role="contentinfo"` indicates a region that contains information about the parent document. It often contains information like copyright and privacy statements and usually attached to the `footer`.
```
<footer>
    ...
</footer>

<div role="contentinfo">
    <!-- Copyright, privacy, terms, etc. -->
    ...
</div>
```
* Much like `header`, you may use multiple `footer` elements per page
* You should use the `role="contentinfo"` on only one, and only once per page
* It is permissible to not include an `aria-labelledby` attribute (for this role or for any other role) if there is no visual label for a region and you have used one of the standard ARIA roles to identify the role of the region.

---

### <a name="native-html5-elements"></a> Native HTML5 elements
It's important to understand the native roles of elements and use them accordingly.

#### Form fields
Some of the more common input types that are useful to know are `text`, `email`, `tel`, and `date`.
While these new types offer improved functionality for desktops, they really shine on mobile.

*(BT: Should form fields always have particular attributes for a11y purposes? id? name? ``<label>``)*

```html
<input type="text">
```
* Desktop: standard input field
* Mobile: normal keyboard

```html
<input type="email">
```
* Desktop: standard input field
* Mobile: keyboard tailored for easy email typing, including the `@` symbol

```html
<input type="tel">
```
* Desktop: standard input field
* Mobile: number pad keyboard suited for entering phone numbers

```html
<input type="date">
```
* Desktop: most newer browsers display a built-in datepicker
* Mobile: usually a date spinner is presented for easy date picking

#### Buttons and Links
A good rule of thumb is: Buttons do something; links go somewhere.

Do this:
```html
<button>I'll do something</button>
```

Not this (the role here isn't necessary):
```html
<button role="button">I'll do something</button>
```

Or this:
```html
<a href="#" role="button" class="button">Link that looks like a button</a>
```
* `button`'s are not required to appear within a `form`. Using the `form` element only aids with graceful degradation in instances where JavaScript isn't available.
* It is recommended that you supply a `type`. The available types are:
    * `submit`: The button submits the form data to the server. This is the default if the attribute is not specified, or if the attribute is dynamically changed to an empty or invalid value.
    * `reset`: The button resets all the controls to their initial values.
    * `button`: The button has no default behavior. It can have client-side scripts associated with the element's events, which are triggered when the events occur.

#### Sections and Articles
The `section` element defines a section in a document. It should contain a `heading`. It should _not_ be used as a stylistic wrapper as it has meaning.
```html
<section>
    <h2>This is a list of articles</h2>
    <header>
        <nav role="navigation" aria-label="Section">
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
Tab order is the order in which focus is moved throughout the document when navigating using the `Tab` key. Tab order follows the DOM and moves from the top of the DOM to the bottom. It is important to maintain proper tab order so those who rely on keyboards can navigate the page or site without interruption.

#### When opening a modal, send focus to it

HTML:
```html
<div class="modal" tabindex="-1" aria-hidden="true">
    ...
</div>
```

Script:
```
var initiator = document.activeElement;
$('.modal').show().focus().attr('aria-hidden', 'false');
```

#### When closing a modal, return focus to the element that triggered it (initiator)
By sending focus back to the initiating control, we help maintain a natural, semantic page flow.

HTML:
```html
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
```html
<a href="#"><i class="icon fa-question-mark" aria-hidden="true"></i> Get help</a>
```

#### Icons by themselves, without a visible label
```html
<a href="#"><i class="icon fa-close" aria-hidden="true"></i> <span class="sr">Close</span></a>
```

#### Using `aria-hidden`
Make sure to include `aria-hidden="true"` with _all_ icons. Otherwise screen readers will try to 
announce the icon which could confuse users.

---

### <a name="form-field-helper-text"></a> Form Field Helper Text
Sometimes it's necessary to include helper text for a form field that's displayed below the field. 
Since screen readers read through the DOM linearly we need to ensure the helper text is announced. 

Example:
```html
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
```html
<figure>
    <img src="path/to/image.png" alt="Puppies playing in a field">
    <figcaption>Samwise Gamgee enjoys watching his puppies play in the green grass</figcaption>
</figure>
```

Multiple images, or charts, with a collective caption:
```html
<figure>
    <img src="chart-01-apples.png" alt="46% apples" aria-describedby="chart-caption">
    <img src="chart-01-oranges.png" alt="54% oranges" aria-describedby="chart-caption">
    <figcaption id="chart-caption">Ratios and percentages comparing apples to oranges</figcaption>
</figure>
```

_Note the use of `aria-described` here, tying the image to the caption_

- - -

## <a name="hiding-content"></a> Hiding content
There are several mechanisms that can be used for hiding content. It's important that a technique be implemented that results in the desired outcome and accessibility.

_(BT: We should pick one technique we think is best for each case - A) hiding from everything; B) hiding visually, but not from SR; and C_ hiding from SR, but not visually)_

### `visibility: hidden` and/or `display: none`
These styles will hide text from all users. The text is removed from the visual flow of the page and is ignored by screen readers. Do not use this CSS if you want the content to be read by a screen reader. But DO use it for content you don't want read by screen readers.

_(BT: My vote for A would be this)_
_(BT: My vote for C would not be this - why not used ``aria-hidden``)_

### `width: 0px, height: 0px` or other `0` pixel sizing techniques
As above, because an element with no height or width is removed from the flow of the page, most screen readers will ignore this content. HTML width and height may give the same result. Do not size content to `0` pixels if you want the content to be read by a screen reader. Content styled with font-size: 0px or line-height: 0 may work, though the elements would still take horizontal space on the screen. All of these techniques may result in search engine penalties as they may interpreted to be malicious.

### `text-indent: -10000px`
This approach moves the content to the left `10000` pixels - thus off the visible screen. The actual value matters little, so long as it is positioned off-screen. Screen readers will still read text with this style. However, if a link or form element is given this style, it may result in a focus indicator (the dotted lines or 'marching ants' that surround a focused link) that extends from where the element should be located in the page to the place it is actually located (way to the left). This is not very pretty. This approach also causes issues in right-to-left languages. As such, this approach may be a viable option if the element does not contain navigable elements, though better techniques are available.

### CSS clip
```css
position: absolute;
clip: rect(1px, 1px, 1px, 1px);
```
A fairly modern technique of using CSS to hide or clip content that does not fit into a `1` pixel visible area will essentially hide the content visibly, but still allow it to be read by modern screen readers.

_(BT: My vote for B) hiding visually, but not from SR - we already use this elsewhere and in [the PL site UI](https://github.com/edx/ux-pattern-library/pull/5/files#diff-6e9f56ec8bd75c3d0af49b2125590370R281))_

### Absolutely positioning content off-screen
Using CSS to move hidden elements to a position off-screen is generally accepted as the most useful and accessible method of hiding content visually.
```css
.hidden { // We sometimes use the .sr class instead
    position: absolute;
    left: -10000px;
    top: auto;
    width: 1px;
    height: 1px;
    overflow: hidden;
}
```

- - -

## <a href="#css-dom-images"></a> Using images: DOM or CSS?
When it comes to using and including images in your document, where's the best place to put them? The easy answer is: **If the image provides context or meaning, it should be in the DOM.** A good example of this is the edX unit navigation which lets students navigate between sections within a course. The icons provide context as to which type of content to expect (video, assignment, problem, etc.) and should be included in the DOM (and therefore announced to screen readers).

If the images are purely decorative, they should be shown using CSS.

- - - 

## <a href="#focus-indicator"></a> Embrace the focus ring
The focus ring (the blue glow or dotted line that appears on buttons, links, or anything that has focus) is extremely important to people who rely on the keyboard to navigate. It indicates where focus is! Many designers disable or downplay the focus indicator, but this severely limits the ability to use a keyboard effectively and hurts the overall user experience.

We recommend leaving the styles alone and letting the browsers determine how they are displayed. If you feel strongly against the blue glow, you may re-style the focus, but in no circumstances are you to remove it.
```css
:focus {
    outline: none; // Not cool
}

:focus {
    outline: 2px solid yellow; // OK
}

:focus {
    // Love it like it is
}
```
- - -

## <a href="#overoveroverengineered"></a> Don't over-engineer
asdf