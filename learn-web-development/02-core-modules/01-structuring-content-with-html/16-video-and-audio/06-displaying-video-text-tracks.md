Displaying video text tracks
============================

Many people can't or don't want to hear the audio/video content they find on the
Web, at least certain times. For example:
- Many people have auditory impairments (such as being hard of hearing or deaf)
  so can't hear the audio clearly if at all.
- Others may not be able to hear the audio because they are in noisy 
  environments.
- Similarly, in environments where having the audio playing would be a 
  distraction or disruption (such as in a library or when a partner is trying to
  sleep), having captions can be very useful.
- People who don't speak the language of the video might want a text transcript
  or even translation to help them understand the media content.

To provide these people with a transcript of the words being spoken in the 
audio/video, we use the WebVTT file format and the `<track>` element.

Note: "Transcribe" means "to write down spoken words as text". The resulting
text is a "transcript". 

WebVTT is a format for writing text files containing multiple strings of text
along with metadata such as the time in the video at which each text string
should be displayed, and even limited styling/positioning information. These
text strings are called __cues__, and there are several kinds of cues which are
used for different purposes. The most common cues are:
  - subtitles
      Translations of foreign material, for people who don't understand the 
      words spoken in the audio.
  - captions
      Synchronized transcriptions of dialog or descriptions of significant
      sounds, to let people who can't hear the audio understand what is going on.
  - timed descriptions
      Text which should be spoken by the media player in order to describe
      important visuals to blind or otherwise visually impaired users.

A typical WebVTT file will look something like this:
```
WEBVTT

1
00:00:22.230 --> 00:00:24.606
This is the first subtitle.

2
00:00:30.739 --> 00:00:34.074
This is the second.

…
```

To get this displayed along with the HTML media playback, you need to:
1. Save it as a `.vtt` file somewhere the server can serve, such as in the same
   directory as the HTML file.
2. Link to the `.vtt` file with the `<track>` element. `<track>` should be 
   placed within `<audio>` or `<video>`, but after all `<source>` elements. Use
   the `kind` attribute to specify whether the cues are `subtitles`, `captions`,
   or `descriptions`. Further, use `srclang` to tell the browser what language
   you have written the subtitles in. Finally, add `label` to help readers
   identify the language they are searching for.

```html
<video controls>
  <source src="example.mp4" type="video/mp4" />
  <source src="example.webm" type="video/webm" />
  <track kind="subtitles" src="subtitles_es.vtt" srclang="es" label="Spanish" />
</video>
```

Note: Text tracks also help you with SEO, since search engines especially thrive
on text. Text tracks even allow search engines to link directly to a spot partway
through the video.
