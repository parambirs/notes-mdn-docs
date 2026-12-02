The `<audio>` element
=====================

The `<audio>` element works just like the `<video>` element. A typical example might
look like so:

```html
<audio controls>
  <source src="viper.mp3" type="audio/mp3" />
  <source src="viper.ogg" type="audio/ogg" />
  <p>
    Your browser doesn't support this audio file. Here is a
    <a href="viper.mp3">link to the audio</a> instead.
  </p>
</audio>
```

This takes up less space than a video player, as there is no visual component —
you just need to display controls to play the audio. Other differences from HTML
video are as follows:
- The `<audio>` element doesn't support the `width`/`height` attributes — there
  is no visual component to assign a width or height to.
- It also doesn't support the `poster` attribute.

Other than this, `<audio>` supports all the same features as `<video>`.
