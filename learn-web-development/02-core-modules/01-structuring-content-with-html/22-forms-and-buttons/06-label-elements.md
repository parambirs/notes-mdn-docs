`<label>` elements
==================

`<label>` elements provide identifying labels associated with form controls that
describe the data that should be entered into them. You can put whatever text
content you like in `<label>` elements, but they should accurately describe what
data the associated form control expects. The association is created by giving
the form control an `id` attribute, then giving the `<label>` element a `for`
attribute with the same value as the control's `id`.

```html
<label for="name">Name:</label>
<input type="text" name="name" id="name" required />
```

`<label>` elements are important for several reasons, most notably that:
  - When visually impaired users use a screen reader to help them read and 
    interact with web page content, the screen reader will read out the 
    associated label text when each control is encountered. This makes it easier
    for the users to understand what content should be entered into each control.
  - They enable you to focus the form elements by clicking on their label text 
    as well as the controls. This is especially useful for mobile phone users,
    where it can be difficult to accurately select a form element with your
    finger on a touch screen. Making the __hit area__ larger is useful in such
    circumstances.

Explicit and implicit form labels
---------------------------------

The form label style above is called an __explicit form label__ — the association
between control and label is explicitly made via the `id` and `for` attributes.
You can also implement an __implicit form label__ by nesting the control inside
the label, like this:

```html
<label>
  Name:
  <input type="text" name="name" required />
</label>
```

Either approach is OK, but we'd recommend using the explicit labeling approach.
This is because the explicit association is usually easier to identify and
understand, especially as your HTML code gets more complex. In addition, screen
readers (and other assistive technologies) don't always handle implicit labels
correctly.
