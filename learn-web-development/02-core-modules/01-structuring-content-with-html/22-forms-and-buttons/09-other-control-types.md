Other control types
===================


Radio buttons
-------------

Implemented using `<input type="radio">` controls. These render as a set of push
button controls where only one of the set can be selected at any one time — you
can't select more than one at once. They are named after the buttons found on
old-fashioned radios, where you press one button and the previously-selected one
pops out again.

```html
<fieldset>
  <legend>Choose hotel room type:</legend>
  <div>
    <input
      type="radio"
      id="hotelChoice1"
      name="hotel"
      value="economy"
      checked />
    <label for="hotelChoice1">Economy (+$0)</label>

    <input type="radio" id="hotelChoice2" name="hotel" value="superior" />
    <label for="hotelChoice2">Superior (+$50)</label>

    <input
      type="radio"
      id="hotelChoice3"
      name="hotel"
      value="penthouse"
      disabled />
    <label for="hotelChoice3">Penthouse (+$150)</label>
  </div>
</fieldset>
```

- The `name` attributes for each set of radio buttons have to contain the same
  value, to associate them together as one set. If they contain different values,
  they will effectively be separate sets, with different values on submission.
- You have to include a `value` attribute containing the value to submit for each
  radio button. The submitted value will be a name/value pair, but the name will
  always be the same, for example, `hotel=economy` or `hotel=superior`.
- The `<label>` for each radio button should describe that particular value 
  choice, rather than the overall value you are selecting. The preferred way to
  describe the overall value choice is to wrap them in a `<fieldset>`, which
  takes a `<legend>` element as a child that contains the description.

Note: Besides structuring and labeling forms, fieldsets have other uses, such as
disabling an entire set of controls as a single unit.

It's also worth noting that we've applied the `checked` attribute to the first
radio button — this causes it to be selected when the page first loads. This
means one option will always be selected, and you can't deselect a radio button
without selecting another one.


Disabling form controls
-----------------------

In the above example, you'll notice that the third radio button has the `disabled`
attribute set on it. This causes the rendered control to be grayed out and
unselectable. 

You can set the `disabled` attribute on any form control, including `<button>`
elements. `<fieldset>` elements can also accept the `disabled` attribute — this
causes every form control inside the fieldset to be disabled.


Checkboxes
----------

Checkboxes are implemented using`<input type="checkbox">` controls. These render
as a set of on/off state checkboxes. Unlike radio buttons, you can select more 
than one at once.

```html
<fieldset>
  <legend>Choose classes to attend:</legend>
  <div>
    <input type="checkbox" id="yoga" name="yoga" />
    <label for="yoga">Yoga (+$10)</label>

    <input type="checkbox" id="coffee" name="coffee" />
    <label for="coffee">Coffee roasting (+$20)</label>

    <input type="checkbox" id="balloon" name="balloon" />
    <label for="balloon">Balloon animal art (+$5)</label>
  </div>
</fieldset>
```

They can also take `checked` attributes to render them pre-selected when the 
page loads. 

The main difference from radio buttons is that each checkbox has a different
`name` value, and they generally aren't given `value` attributes. Behavior-wise,
this means they represent different data values, whereas a radio button set only
represents one. On submission, each value is submitted with a value of `on` if
the checkbox was checked — `yoga=on`, `balloon=on`, etc.

Note: It is possible to change the value submitted for a checkbox by giving it a
`value` attribute, for example: `<input type="checkbox" id="yoga" name="yoga" 
value="yes" />` would result in `yoga=yes` being submitted if checked.


Drop-down menus
---------------

Drop-down menus are implemented not with an `<input>` type, but with the 
`<select>` and `<option>` elements:

```html
<label for="transport">How are you getting here:</label>
<select name="transport" id="transport">
  <option value="">--Please choose an option--</option>
  <option value="plane">Plane</option>
  <option value="bike">Bike</option>
  <option value="walk">Walk</option>
  <option value="bus">Bus</option>
  <option value="train">Train</option>
  <option value="jetPack">Jet pack</option>
</select>
```

The `<select>` element wraps all the different value choices. It is where you set
the `id` attribute that associates the control with its label, and the `name`
attribute that sets the name of the data item to be submitted.

Each possible value for the data item is represented by an `<option>` element,
nested inside the `<select>` element. Each `<option>` element can take a `value`
attribute, which specifies the value to be submitted if that option is chosen
from the drop-down list. If you don't specify a `value`, the text inside the
`<option></option>` tags is used as the value.

You can also split the options inside a `<select>` drop-down menu into multiple
subgroups using the `<optgroup>` element. 

Note: If you want to have a specific option selected on page load, you can add a
`selected` attribute to the relevant `<option>` element.


Multi-line text input fields
----------------------------

Multi-line text input fields are created using `<textarea>` elements:

```html
<label for="comments">Any other comments:</label>
<textarea id="comments" name="comments" rows="5" cols="33"></textarea>
```

They behave in the same way as `<input type="text">` elements, except that they
allow multiple lines of text to be entered. The `rows` attribute specifies the
number of rows tall the text area will be by default, while the `cols` attribute
specifies the number of columns wide the text area will be by default. If they 
are not specified, the values used are `cols="20"` and `rows="2"`.

Most browsers render text areas with a drag handle in one corner, which can be
used to resize it. 
