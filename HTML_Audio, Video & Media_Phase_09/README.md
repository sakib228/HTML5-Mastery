# 🎵 Phase 09 — Audio, Video & Media

> **HTML5 Mastery | Intermediate Level**

Learn how to add audio, video, subtitles, captions, and external media content to modern websites using HTML5.

---

## 📌 Overview

HTML5 provides built-in elements that allow developers to embed and control multimedia content directly inside web pages.

In this phase, we will learn:

- How to add audio to a webpage.
- How to embed videos using HTML5.
- How to use audio and video attributes.
- How to provide multiple media sources.
- How to add subtitles and captions.
- How to embed YouTube videos.
- How to use iframe, embed, and object elements.
- How to build real-world multimedia webpages.

---

## 📂 Table of Contents

### 01. Audio Element

- [01. Audio Element](./01-Audio-Element.md)
- [02. Audio Attributes](./02-Audio-Attributes.md)

### 02. Video Element

- [03. Video Element](./03-Video-Element.md)
- [04. Video Attributes](./04-Video-Attributes.md)

### 03. Media Sources & Captions

- [05. Source Element](./05-Source-Element.md)
- [06. Track Element](./06-Track-Element.md)
- [07. Subtitles and Captions](./07-Subtitles-and-Captions.md)

### 04. External Media & Embedding

- [08. Embedding YouTube Videos](./08-Embedding-YouTube.md)
- [09. Iframe Element](./09-Iframe-Element.md)
- [10. Embed Element](./10-Embed-Element.md)
- [11. Object Element](./11-Object-Element.md)

---

## 🎯 Learning Objectives

After completing this phase, you will be able to:

- Understand HTML5 multimedia elements.
- Add audio players to websites.
- Add video players to webpages.
- Control media playback using HTML attributes.
- Use multiple media formats with `<source>`.
- Add subtitles and captions using `<track>`.
- Embed YouTube videos using iframe.
- Understand the differences between iframe, embed, and object.
- Build an educational media webpage.

---

## 🧠 Important HTML Media Elements

| Element | Purpose |
|---|---|
| `<audio>` | Embeds audio content |
| `<video>` | Embeds video content |
| `<source>` | Provides alternative media sources |
| `<track>` | Adds subtitles, captions, and other timed text |
| `<iframe>` | Embeds another webpage or external content |
| `<embed>` | Embeds external content |
| `<object>` | Embeds an external resource |

---

## ⚙️ Important Media Attributes

| Attribute | Purpose |
|---|---|
| `controls` | Displays media controls |
| `autoplay` | Attempts to start playback automatically |
| `muted` | Starts media without sound |
| `loop` | Repeats media after completion |
| `poster` | Displays a preview image before video playback |
| `preload` | Provides a hint about loading media |
| `width` | Sets the width |
| `height` | Sets the height |
| `src` | Specifies the media URL |
| `type` | Specifies the media MIME type |
| `kind` | Defines the type of text track |
| `srclang` | Specifies the language of a text track |
| `label` | Provides a readable track name |

---

## 📁 Recommended Media Project Structure

```text
media-project/
│
├── index.html
│
├── assets/
│   ├── audio/
│   │   └── background-music.mp3
│   │
│   ├── video/
│   │   └── tutorial.mp4
│   │
│   ├── images/
│   │   └── video-thumbnail.jpg
│   │
│   └── subtitles/
│       └── tutorial-en.vtt
│
└── README.md
```

---

## 🛠️ Practice Projects

Complete these projects after learning all topics.

### 01. Music Player Layout

Build a simple music player webpage.

Requirements:

- Add an audio player.
- Display song title and artist name.
- Add album cover image.
- Use `controls`.
- Organize multiple songs.

### 02. Video Tutorial Page

Build a video tutorial webpage.

Requirements:

- Add a video using `<video>`.
- Use `controls`.
- Add a poster image.
- Provide multiple video sources.
- Add subtitles.

### 03. YouTube Video Gallery

Build a YouTube video gallery.

Requirements:

- Embed multiple YouTube videos.
- Use `<iframe>`.
- Create a responsive video layout.
- Display video titles and descriptions.

### 04. Educational Media Webpage

Build a complete educational media webpage.

Requirements:

- Header and navigation.
- Course introduction.
- Video tutorial section.
- Audio lesson section.
- YouTube video gallery.
- Subtitles and captions.
- Footer section.

---

## 💡 Important Notes

### Audio Formats

Common audio formats:

- MP3
- WAV
- OGG

### Video Formats

Common video formats:

- MP4
- WebM
- Ogg

**Note:** Browser support depends on the codec used inside the media file, not only the file extension.

### Subtitle Format

HTML `<track>` commonly uses WebVTT (`.vtt`) files.

Example:

```html
<track
  src="subtitles/tutorial-en.vtt"
  kind="subtitles"
  srclang="en"
  label="English"
>
```

### Autoplay Restrictions

Modern browsers commonly block autoplay when audio is enabled.

For autoplay video, browsers generally require the video to be muted.

---

## ❌ Common Mistakes

- Forgetting the `controls` attribute.
- Using incorrect media file paths.
- Providing unsupported media formats.
- Using autoplay without considering browser restrictions.
- Forgetting to add alternative text for important media.
- Using `<iframe>` without a descriptive `title`.
- Forgetting to make embedded videos responsive.
- Using an incorrect WebVTT file path.
- Forgetting to test media in different browsers.

---

## 🎤 Interview Questions

1. What is HTML5 multimedia?
2. What is the purpose of the `<audio>` element?
3. What is the difference between `<audio>` and `<video>`?
4. What is the purpose of the `<source>` element?
5. What is the difference between `controls` and `autoplay`?
6. What does the `muted` attribute do?
7. What is the purpose of the `poster` attribute?
8. What is the difference between `preload="none"` and `preload="auto"`?
9. What is the purpose of the `<track>` element?
10. What is the difference between subtitles and captions?
11. What is a WebVTT file?
12. How can you embed a YouTube video?
13. What is the purpose of an iframe?
14. What is the difference between iframe, embed, and object?
15. Why should iframe elements have a descriptive title?

---

## ✅ Phase 09 Completion Checklist

- [ ] Understand HTML5 multimedia.
- [ ] Learn the `<audio>` element.
- [ ] Understand audio attributes.
- [ ] Learn the `<video>` element.
- [ ] Understand video attributes.
- [ ] Learn the `<source>` element.
- [ ] Learn the `<track>` element.
- [ ] Understand subtitles and captions.
- [ ] Embed YouTube videos.
- [ ] Understand the `<iframe>` element.
- [ ] Learn the `<embed>` element.
- [ ] Learn the `<object>` element.
- [ ] Complete the Music Player Layout.
- [ ] Complete the Video Tutorial Page.
- [ ] Complete the YouTube Video Gallery.
- [ ] Complete the Educational Media Webpage.

---

## 🏁 Final Goal

By completing Phase 09, you should be able to create multimedia-rich webpages using HTML5.

**Next Phase:** Continue to the next HTML5 learning phase.
