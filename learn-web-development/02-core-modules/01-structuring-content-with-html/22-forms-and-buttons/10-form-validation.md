Form validation
===============

The `required` attribute is used to specify that a field must be filled out 
before the form can be submitted; it also checks the correct value type is 
entered for specific value types like email addresses, URLs, numbers, etc.

There are two types of form validation:
- Client-side validation, which happens in the browser, is implemented using a
  combination of form validation attributes (like `required`) and JavaScript.
  Client-side validation is useful for giving users instant hints when they have
  entered the wrong data, but is not so effective at stopping malicious data
  from getting through. It is too easy to turn off JavaScript or alter client-
  side code so that the validation no longer works.
- Server-side validation, which happens on the server, is implemented using
  whatever language the server is using. Conventional wisdom is to make sure 
  that your server doesn't trust anything a client is sending to avoid bugs or
  security issues caused by malformed messages. Server-side validation is great
  for stopping malicious messages, as it's harder to tamper with the code 
  running on the server. 

In short, don't decide between using either client-side or server-side 
validation — you will need both. You need client-side validation to give users
feedback on their input and server-side validation to make sure messages are in
a format your server can safely handle.
