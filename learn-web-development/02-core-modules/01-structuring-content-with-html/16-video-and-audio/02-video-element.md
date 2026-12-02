The <video> element
===================

The `<video>` element allows you to embed a video very easily:

```html
<video src="rabbit320.webm" controls>
  <p>
    Your browser doesn't support HTML video. Here is a
    <a href="rabbit320.webm">link to the video</a> instead.
  </p>
</video>
```

The features to note are:
- `src`: the source attribute contains a path to the video you want to embed. It
  works in exactly the same way as for the `<img>` element.
- `controls`: Users must be able to control video and audio playback (it's 
  especially critical for people who have epilepsy). You must either use the
  `controls` attribute to include the browser's own control interface, or build
  your interface using the appropriate JavaScript API. At a minimum, the 
  interface must include a way to start and stop the media, and to adjust the
  volume.
- The paragraph inside the `<video>` tags: This is called __fallback content__ —
  this will be displayed if the browser accessing the page doesn't support the
  `<video>` element, allowing us to provide a fallback for older browsers. This
  can be anything you like.
