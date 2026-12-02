An aside on accessibility
=========================

It's important to use the correct semantic elements to create forms (for example,
use a `<button>` to submit your form, and not a `<div>` programmed to behave 
like a `<button>`). It is perfectly possible to use a combination of CSS and
JavaScript to make pretty much any HTML element look and behave like a form
element. Developers usually do this for design reasons — some form controls are
hard to style.

However, when you do this, you are making life harder for yourself and your
users. The browser provides several `<button>` and form control features by
default, with no JavaScript or other extra code required, to make forms more
usable for all users. For example:
  - Semantic elements are understood by assistive technology such as screen
    readers, which communicate their meaning to users who cannot see them.
  - Form controls and buttons are keyboard-accessible by default.
  - Notice also how tabbing between the form elements causes the focused element
    to be highlighted using a blue outline (called the focus outline). This is
    an important feature for keyboard users to know where they currently are in
    the form.

If you don't use the correct semantic elements to implement your forms, your
form elements will not behave as users expect and will seem broken. 
