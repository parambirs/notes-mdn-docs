Buttons
=======

The simplest button is implemented using the following code:

```html
<button>Press me</button>
```

The text appearing in-between the `<button></button>` tags is rendered inside
the button, and it is given some basic styling by the browser so it will look
and behave like a button by default. However, the button won't do anything
useful on its own. To make it do something useful, you'll need to put it inside
a form, or add some JavaScript. 

For example:
```js
const btn = document.querySelector("button");
btn.addEventListener("click", () => {
    btn.textContent = "YOU CLICKED ME!! ❤️";
    setTimeout(() => {
        btn.textContent = "Press me";
    }, 1000);
});
````
