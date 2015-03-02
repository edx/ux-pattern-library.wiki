# Atomic elements

## Global definitions
These definitions may be defined globally and assigned to various elements.
* `is-focused`        // Simple definition of borders, backgrounds, etc.
* `is-active`         // Defines the pressed state for buttons, selected state for various
* `is-disabled`       // Simple definition of borders, backgrounds, etc.

Additionally, we are using certain prefixes for certain things. For example:
* `has-` and `is-` are used to denote a state, for example "this has something" or "this is in some state" (Example: has-tip or is-active)
* `[element]-` is used for visual appearance only, for example, "a horizontal form" (Example: form-inline)

## Forms

### Buttons `<button>`

Required class:
* `button`

Additional classes:
* `button-primary`    // Uses primary palette color
* `button-secondary`  // Uses secondary palette color
* `button-tertiary`   // Uses a tertiary palette color, or white

States:
* `is-focused`
* `is-active`
* `is-disabled`

### Input `<input>`

Required class:
* `input`

Types:
* `input-text`
* `input-checkbox`
* `input-radio`
* `input-submit`

Options:
* `has-error`        // Can receive focus programmatically; alert color styling
* `has-hint`         // Denotes if this field has hint text

States
* `is-focused`
* `is-disabled`

### Select `<select>`

Required class:
* `select`

Options:
* `has-error`
* `has-hint`

States:
* `is-focused`
* `is-disabled`

### Textarea `<textarea>`

Required class:
* `textarea`

Options:
* `has-error`
* `has-hint`

States:
* `is-focused`
* `is-disabled`

### Label `<label>`

Required class:
* `label`

States:
* `is-required`

### Progress bars `<progress>`

Required class:
* `progress`

States:
* `is-working`
* `is-complete`
* `has-error`

### Form `<form>`

Required class:
* `form`

Types:
* `form-horizontal`  // Defaults items to display: inline-block (label - field)
* `form-vertical`    // Defaults items to display: block

- - -

## Content and Text
_A note on lists: Once we describe the list type (ordered, unordered, etc.) there's no need to describe the individual items (`li`) on a base level since a list item is assumed and proper valid syntax. You may, however, add classes to extend styling to the individual items._

### Ordered Lists `<ol>`

Required class:
* `list`

Types:
* `list-bulleted`     // When used on ordered lists, displays numbers
* `list-plain`
* `list-inline`       // Displays items inline-block, rather than block
* `list-tabs`         // Displays items like tabs

### Unordered Lists `<ul>`

Required class:
* `list`

Types:
* `list-bulleted`     // When used on unordered lists, displays filled disc / hollow disc (nested)
* `list-plain`
* `list-inline`
* `list-tabs`

### Data Lists `<dl>`

Required class:
* `list`

Types:
* `list-stacked`     // Overrides the default indented styling
* `list-inline`

### Blockquote `<blockquote>`

Required class:
* `blockquote`

States:
* `blockquote-visual` // If present, would use :before and :after to insert "'s for visual

- - -

## Tables

### Table `<table>`

Required class:
* `table`

Types:
* `table-comfortable` // Lots o' padding; more than normal
* `table-cozy`        // Minimal padding; less than normal
