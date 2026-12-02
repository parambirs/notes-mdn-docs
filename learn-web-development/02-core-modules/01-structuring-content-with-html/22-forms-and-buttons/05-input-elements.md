`<input>` elements
==================

The `<input>` elements represent the different data items entered into the form.

```html
<input type="text" name="name" id="name" required />
```

The attributes are as follows:
  - `type`: Specifies the type of form control to create. There are many 
    different types of form controls, from simple text fields of different types
    to radio buttons, checkboxes, and more. Type `text` renders a basic text
    field that can accept any value.
  - `name`: Specifies a name for the data item. When the form is submitted, the
    data is sent in name/value pairs. In each case, the name is equal to this
    `name` attribute value, and the value is equal to the text entered in the
    text field.
  - `id`: Specifies an ID that can be used to identify the element. In this case,
    it is used to associate the form control with its `<label>`.
  - `required`: Specifies that a value has to be entered into the form element
    before the form can be submitted. 

You should be aware that some input types usually don't get their values from
text entered into a field. For example, `<input type="color">` renders a color
picker widget that you choose a color from, whereas `<input type="radio">`
renders a radio button control that can be selected, or not.

In the case of radio buttons, you generally need to provide the value that would
be submitted if it is selected inside a specific `value` attribute. Note that 
you _can_ specify a `value` attribute on input types like `text` and `color` —
the effect is that the value is pre-filled into the form field when it is first
rendered.

Specialized text field inputs
-----------------------------

There are several specialized text field input types designed to handle specific
types of data such as `<input type="number">`, `<input type="password">`,
`<input type="tel">`, `<input type="url">`, and so on.


