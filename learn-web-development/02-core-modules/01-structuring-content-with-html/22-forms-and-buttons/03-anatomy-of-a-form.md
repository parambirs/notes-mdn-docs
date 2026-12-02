The anatomy of a form
=====================

A basic form contains three things:
  - A `<form>` element, which wraps all of the other form content. Any form
    controls inside the `<form></form>` tags are part of the same form, and 
    their data is included when the form is submitted.
  - One or more pairs each consisting of a `<label>` element and a form control
    element (usually an `<input>` element, but there are other types as well,
    for example `<select>`):
      - The form control element allows the user to choose or enter some data,
        which will be sent to the server when the form is submitted.
      - The `<label>` element provides an identifying label associated with the
        form control describing the data that should be entered into it.
      - A `<button>` element, used to submit the form.

The `<form>` element
--------------------

The `<form>` element acts as the outer wrapper for the form, grouping all the
form controls inside it. When the `<button>` is pressed, all the data 
represented by the form controls will be submitted to the server. The two most
important `<form>` element attributes are:
  - `action`: Contains a path to the page that we want to send the submitted
    form data to, to be processed. 
  - `method`: Specifies the data transmission method you want to use for sending
    the form data to the server. The `get` value causes the data to be sent as
    parameters attached to the end of the URL.

Structuring forms
-----------------

You can include any HTML elements you like inside a `<form>` element to 
structure the form elements themselves and provide containers to target with CSS 
for styling, etc.

You can put each input/label pair and the submit button inside a separate `<p>`,
so that each will appear on a separate line. These elements are all inline by
default, meaning that if we didn't do this, they would all sit on the same line.

This is a common pattern for form structuring. Some people use `<p>` elements to
separate out their form elements, some use `<div>`, `<section>`, or even `<li>`
elements. It doesn't matter a great deal, as long as the elements used make
semantic sense. 

There is a specialized element for grouping form elements together called 
`<fieldset>`. This is useful in certain circumstances, such as in complex forms
and when grouping multiple checkboxes and radio buttons. 
