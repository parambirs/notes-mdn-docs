The `<button>` element
======================

When a `<button>` element is included inside a `<form>` element, its default
behaviour is that it will submit the form, provided there is no invalid data
present, causing submission to be blocked by client-side form validation. 

Other button behaviours can be specified via the `<button>` element's `type`
attribute:
  - `<button type="submit">` explicitly declares that a button should behave 
    like a submit button. You don't ever really need to declare this, unless for
    some reason you are including other buttons inside your `<form>`, and you
    want to make it clear which one the submit button is. This will be very rare.
  - `<button type="reset">` creates a _reset_ button — this immediately deletes
    all data out of the form, resetting it to its initial state. __Don't use
    reset buttons__ — they used to be popular in the early days of the web, but
    they are usually more annoying than they are helpful. Most people have
    experienced filling out a long form only to click the reset button by 
    accident instead of the submit button, meaning they have to start again.
  - `<button type="button">` creates a button with the same behaviour as buttons
    specified outside of `<form>` elements. They do absolutely nothing by default,
    and JavaScript is needed to give them functionality.

Although you can create these button types by using an `<input>` element with
the same `type` values — such as `<input type="submit">`, `<input type="reset">`,
and `<input type="button">` — they have many disadvantages compared to their
`<button>` counterparts. So you should use `<button>` instead.
