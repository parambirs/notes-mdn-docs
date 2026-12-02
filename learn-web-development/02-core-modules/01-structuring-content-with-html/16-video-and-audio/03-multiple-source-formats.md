Using multiple source formats to improve compatibility
======================================================

It's possible that a video might not play for you, because different browsers
support different video (and audio) formats. There are things you can do to help
prevent this from being an issue.

Contents of a media file
------------------------

Formats like OGG, WAV, MP4 and WebM are called [container formats](https://developer.mozilla.org/en-US/docs/Web/Media/Guides/Formats/Containers). They 
define a structure in which the audio and/or video tracks that make up the media
are stored, along with metadata describing the media, what codecs are used to
encode its channels, and so forth.

A WebM file containing a movie which has a main video track and one alternate
angle track, plus audio for both English and Spanish, in addition to audio for
an English commentary track can be conceptualized as shown in the diagram below.
Also included are text tracks containing closed captions for the feature film,
Spanish subtitles for the film, and English captions for the commentary.

![containersandtracks.png](containersandtracks.png)

The audio and video tracks within the container hold data in the appropriate
format for the codec used to encode that media. Different formats are used for
audio tracks versus video tracks. Each audio track is encoded using an audio
codec, while video tracks are encoded using a video codec. Different browsers
support different video and audio formats, and different container formats
(like OGG, MP4, and WebM, which in turn can contain different types of video
and audio).

For example:
- A WebM container typically packages Vorbis or Opus audio with VP8/VP9 video.
  This is supported in all modern browsers, though older versions may not work.
- An MP4 container often packages AAC or MP3 audio with H.264 video. This is also
  supported in all modern browsers.
- The OGG container tends to use Vorbis audio and Theora video. This is best
  supported in Firefox and Chrome, but has basically been suspended by the better
  quality WebM format.

There are some special cases. For example, for some types of audio, a codec's
data is often stored without a container, or with a simplified container. One
such instance is the FLAC codec, which is stored most commonly in FLAC files,
which are just raw FLAC tracks.

Another example is the "MP3 file". An "MP3 file" is an audio file encoded using
MPEG-1 Audio Layer III compression. While it can include metadata, it is not
encapsulated within a separate MPEG or MPEG-2 container. Its widespread support
in the `<audio>` and `<video>` elements is largely a testament to its enduring
popularity.

An audio player will tend to play an audio track directly, e.g., an MP3 or OGG
file. These don't need containers.

Media file support in browsers
------------------------------

Note: Several popular formats, such as MP3 and MP4/H.264, are excellent but are
encumbered by patents; that is, there are patents covering some or all of the
technology that they're based upon. In the United States, patents covered MP3
until 2017, and H.264 is encumbered by patents through at least 2027. Because of 
those patents, browsers that wish to implement support for those codecs must pay 
typically enormous license fees. In addition, some people prefer to avoid 
restricted software and prefer to use only open formats. Due to these legal and
preferential reasons, web developers find themselves having to support multiple
formats to provide a video experience to their entire audience.

The codecs described in the previous section exist to compress video and audio
into manageable files, since raw audio and video are both exceedingly large.
Each web browser supports an assortment of codecs, like Vorbis or H.264, which
are used to convert the compressed audio and video into binary data and back.
Each codec offers its own advantages and drawbacks, and each container may also
offer its own positive and negative features.

Things become slightly more complicated because not only does each browser 
support a different set of container file formats, they also each support a
different selection of codecs. In order to maximize the likelihood that your
website or app will work on a user's browser, you may need to provide each media
file you use in multiple formats. 

One additional thing to keep in mind: mobile browsers may support additional
formats not supported by their desktop equivalents, just like they may not 
support all the same formats the desktop version does. On top of that, both
desktop and mobile browsers _may_ be designed to offload handling of media
playback (either for all media or only for specific types it can't handle 
internally). This means media support is partly dependent on what software the
user has installed.

So how do we do this?
```html
<video controls>
  <source src="rabbit320.mp4" type="video/mp4" />
  <source src="rabbit320.webm" type="video/webm" />
  <p>
    Your browser doesn't support this video. Here is a
    <a href="rabbit320.mp4">link to the video</a> instead.
  </p>
</video>
```

In this case the browser will go through the `<source>` elements and play the
first one that it has the codec to support. Including WebM and MP4 sources
should be enough to play your video on most platforms and browsers these days.

Each `<source>` element also has a `type` attribute. This is optional, but it is
advisable that you include it. The `type` attribute contains the MIME type of 
the file specified by the `<source>`, and browsers can use the `type` to 
immediately skip videos they don't understand. If `type` isn't included, browsers
will load and try to play each file until they find one that works, which 
obviously takes time and is an unnecessary use of resources.
