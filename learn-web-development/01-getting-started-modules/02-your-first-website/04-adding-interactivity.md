JavaScript: Adding interactivity
================================

JavaScript is a programming language that adds interactivity to websites. You
can use it to control just about anything — form data validation, button
functionality, game logic, dynamic styling, animation updates, and much more.

What is JavaScript
------------------

JavaScript, when used on web pages (though it can also be used in other places),
generally works by:
- Getting references to one or more values such as numbers or to elements on the
  page.
- Doing something with those values, such as adding the numbers together.
- Returning a result that can be used to do something else later on. For example,
  you might want to display the sum of those numbers on the page.

Let's look at an example:

```html
<p>Instructions for life:</p>

<ul>
  <li>Eat</li>
  <li>Sleep</li>
  <li>Repeat</li>
</ul>
```

We'll also define a CSS class called `.done` that will style any element it's
applied to, making it look like a completed task with green text color and a 
strikethrough. We'll apply it to our `<li>` elements using JavaScript in the
next step.

```css
.done {
  color: darkseagreen;
  text-decoration: line-through solid black 2px;
}
```

Now on to the JavaScript. Here, we first store references to the `<li>` elements
inside a variable called `listItems`. We then define a function that adds the
`done` class to a list item if it doesn't already have it, and removes the class
if it does. Finally, we loop through the list items and add an event listener to
each list item so that when it is clicked, the `done` class is toggled, applying
the CSS we defined earlier:

```js
const listItems = document.querySelectorAll("li");

function toggleDone(e) {
  if (!e.target.className) {
    e.target.className = "done";
  } else {
    e.target.className = "";
  }
}

listItems.forEach((item) => {
  item.addEventListener("click", toggleDone);
});
```

Try out this code in `js-basics.html`. Try clicking the list items a few times
and note how the "done" styles are toggled on and off as a result.

A "Hello world!" walkthrough
----------------------------

Go to your `index-js.html` file and enter this code on a new line, just before
the closing `</head>` tag:
```html
<script async src="scripts/hello.js"></script>
```

This does the same job as the `<link>` element for CSS — it applies the JavaScript
to the page so it can affect the HTML (along with the CSS and anything else on
the page).

Add this code to your `scripts/hello.js` file:
```js
// Store a reference to the <h1> in a variable:
const myHeading = document.querySelector("h1");
// Update the text content of the <h1>
myHeading.textContent = "Hello world!";
````

We used JavaScript to change the heading text to `Hello world!`.

Adding an image changer
-----------------------

In this section, you will use JavaScript and DOM API features to alternate the
display between two images. This change will happen when a user clicks the
displayed image.

Add the following JavaScript code to your `main.js` file:

```js
const myImage = document.querySelector("img");

myImage.addEventListener("click", () => {
  const mySrc = myImage.getAttribute("src");
  if (mySrc == "images/firefox-icon.png") {
    myImage.setAttribute("src", "images/firefox-icon-bw.png");
  } else {
    myImage.setAttribute("src", "images/firefox-icon.png");
  }
});
```

Save all files and load `index-js.html` in the browser. Now when you click the
image, it should change to the other one.

Some key concepts:
- API: A set of features that allows a developer to interact with a programming
  environment. Web APIs (such as the DOM API features we used above) are built
  on top of the JavaScript language and allow you to manipulate various parts of
  the browser and the web pages it displays.
- Events: Things that happen in the browser. They're key to making websites
  interactive. You can run code in response to events using __event handler
  functions__ — these are code blocks that run whenever an event occurs. The
  most common example is the click event, which is fired by the browser when a
  user clicks on something.
- Functions: A way of packaging code that you wish to reuse. You can define your
  code inside a function once and then run it as many times as you like, which
  helps you avoid writing the same code over and over. 

Adding a personalized welcome message
-------------------------------------

Next, let's change the page heading to show a personalized welcome message when
the user first visits the site. This welcome message will be saved in the browser
using the Web Storage API, so if the user leaves the site and returns later, 
their personalized data will still be there.

In `index-js.html`, add the following line just before the closing `</body>` tag:
```html
<button>Change user</button>
```

Update `main.js` to set the personalized greeting.

The `setUserName()` function contains a `prompt()` function, which asks the user
to enter data and stores it in a variable after they click _OK_. The code also
uses the Web Storage API, which allows us to store data in the browser and
retrieve it later. 

A user name of null?
--------------------

When you run the example and get the dialog box that prompts you to enter your
name, try pressing the _Cancel_ button. You should end up with a title that
reads _Mozilla is coo, null_. This happens because the value is set to `null`
when you cancel the prompt. In JavaScript, _null_ is a special value that
represents the absence of a value.

To avoid these problems, you can add another conditional to check that the user
hasn't entered a blank name. Update your `setUserName()` function to the 
following:
```js
function setUserName() {
  const myName = prompt("Please enter your name.");
  if (!myName) {
    setUserName();
  } else {
    localStorage.setItem("name", myName);
    myHeading.textContent = `Mozilla is cool, ${myName}`;
  }
}
````
