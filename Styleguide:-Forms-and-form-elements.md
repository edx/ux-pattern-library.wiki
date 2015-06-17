# Forms and form elements

### Form control replacements

For certain `inputs` and `selects` we're offering options to use either the default browser-rendered control or a replaced control, either rendered by JS or CSS or both. The idea for the radio buttons and checkboxes came from [Heydon Pickering and an article on Sitepoint](http://www.sitepoint.com/replacing-radio-buttons-without-replacing-radio-buttons/). The form controls with options are:
* `radio` buttons
* `checkbox` buttons
* `select` menus

#### Radio buttons and checkboxes
To enable the enhanced version of a radio button or a checkbox, do the following:

 `<input type="radio" class="replace-radio">`
`<input type="checkbox" class="replace-checkbox">`

Replacing radio buttons and checkboxes uses an _accessible_ CSS-only approach that hides the default control, replacing it with a CSS rendered one. Interactions with the control still happen on the default control which maintains full accessibility and browser methods.

#### Select boxes
To enable the enhanced version of a select menu, do the following:

`<select class="replace-select">`

Replacing select menus uses an _accessible_ JavaScript and CSS approach. JavaScript hides the default control, replacing it with a styled wrapper using the selected value. Interaction still happens with the default control which maintains complete accessibility and compliance.

### Nested styles

In many cases we're using nested styles. The aim here is to slightly reduce modularity but promote a semantic structure.

### Form control heights and widths

To provide a nice set of options both for us internally and the Open edX community, I've created various sizes for form controls.

#### Height
Height primarily relates to `textareas`. To use a height, choose one of the following:
* `short`
* `base` our default height
* `tall`

#### Width
Width can be set for any form control. To use a width, choose one of the following:
* `short`
* `base` our default width
* `wide`
* `block` which fills the entire width of the parent container

### Range slider and Progress bars

The visual UI included a slider, but it was a hybrid of a progress bar and a range slider. Since nothing like that is available natively I created two different elements: `input type="range"` and `progress` and created styles for these as I found fit.

#### Slider/Range

The slider control allows "notched" or fixed selections along a track. There is no "before/after" or "complete/incomplete" which was the discrepancy in the UI. I've included styles for this that makes the handle increase in size when it's hovered over, making the click target/control more usable.

#### Progress

Unlike slider controls, progress bars _do_ have a "before/after" or a "complete/incomplete" state. This matches the UI a little closer, but progress bars don't have drag handles.