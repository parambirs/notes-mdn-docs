Other `<video>` features
========================

There are a number of other features you can include when displaying an HTML
video:

```html
<video
  controls
  width="400"
  height="400"
  autoplay
  loop
  muted
  preload="auto"
  poster="poster.png">
  <source src="rabbit320.mp4" type="video/mp4" />
  <source src="rabbit320.webm" type="video/webm" />
  <p>
    Your browser doesn't support this video. Here is a
    <a href="rabbit320.mp4">link to the video</a> instead.
  </p>
</video>
```

Features include:

- `width` and `height`
  You can control the video size either with these attributes or with CSS. In
  both cases, videos maintain their native width-height ratio — known as the
  aspect ratio. If the aspect ratio is not maintained by the sizes you set, the
  video will grow to fill the space horizontally, and the unfilled space will 
  just be given a solid background color by default.

- `autoplay`
  Makes the audio or video start playing right away, while the rest of the page
  is loading. You are advised not to use autoplaying video (or audio) on your
  sites, because users can find it really annoying.

- `loop`
  Makes the video (or audio) start playing again whenever it finishes. This can
  also be annoying, so only use if really necessary.

- `muted`
  Causes the media to play with the sound turned off by default.

- `poster`
  The URL of an image which will be displayed before the video is played. It is
  intended to be used for a splash screen or advertising screen.

- `preload`
  Used for buffering large files; it can take one of three values:
    - `none` does not buffer the file
    - `auto` buffers the media file
    - `metadata` buffers only the metadata for the file
