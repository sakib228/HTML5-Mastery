<h1 align="center">🎬 Phase 09 — Audio, Video & Media</h1>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-Mastery-orange?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/Phase-09-blue?style=for-the-badge" alt="Phase 09">
  <img src="https://img.shields.io/badge/Level-Intermediate-purple?style=for-the-badge" alt="Intermediate">
</p>

<p align="center">
   <b>Learn to Build Multimedia-Rich Websites with HTML5</b><br>
   <b> Level : Beginner & Intermediate </b><br>
   <b>Category : HTML Fundamentals</b><br>
   <b>Goal : Understand semantic HTML elements and learn how to build meaningful, accessible, and well-structured webpages.</b>
</p>

---

## 📖 About This Phase

Welcome to **Phase 09 — Audio, Video & Media** of **HTML5 Mastery**.

In this phase, we will explore how to integrate audio, video, subtitles, captions, YouTube videos, and external media resources into modern webpages using HTML5.

HTML5 provides powerful native multimedia elements that allow developers to display media content directly in browsers without depending on traditional external plugins.

### 🎯 Learning Goals

By completing this phase, you will learn how to:

- Embed audio and video into webpages.
- Control media playback using HTML attributes.
- Provide multiple media sources for cross-browser compatibility.
- Add accessible subtitles and captions.
- Embed YouTube videos cleanly.
- Display external webpages using `<iframe>`.
- Understand `<embed>` and `<object>` elements.
- Build real-world multimedia websites.

---

# 📚 Table of Contents

### 01. Audio Elements

Learn how to add and control audio content in HTML5.

| No. | Topic | Note |
|:---:|---|---|
| 01 | Audio Element | [📄 Read Note](./01%20%E2%80%94%20Audio%20Element.md) |
| 02 | Audio Attributes | [📄 Read Note](./02%20%E2%80%94%20Audio%20Attributes.md) |

### 02. Video Elements

Learn how to embed videos and control video playback.

| No. | Topic | Note |
|:---:|---|---|
| 03 | Video Element | [📄 Read Note](./03%20%E2%80%94%20Video%20Element.md) |
| 04 | Video Attributes | [📄 Read Note](./04%20%E2%80%94%20Video%20Attributes.md) |
### 03. Media Sources & Captions

Learn how to provide alternative media files and add subtitles or captions.

| No. | Topic | Note |
|:---:|---|---|
| 05 | Source Element | [📄 Read Note](./05%20%E2%80%94%20Source%20Element.md) |
| 06 | Track Element | [📄 Read Note](./06%20%E2%80%94%20Track%20Element.md) |
| 07 | Subtitles and Captions | [📄 Read Note](./07%20%E2%80%94%20Subtitles%20and%20Captions.md) |

### 04. External Media & Embedding

Learn how to embed YouTube videos, external webpages, and other resources.

| No. | Topic | Note |
|:---:|---|---|
| 08 | Embedding YouTube | [📄 Read Note](./08%20%E2%80%94%20Embedding%20YouTube.md) |
| 09 | Iframe Element | [📄 Read Note](./09%20%E2%80%94%20Iframe%20Element.md) |
| 10 | Embed Element | [📄 Read Note](./10%20%E2%80%94%20Embed%20Element.md) |
| 11 | Object Element | [📄 Read Note](./11%20%E2%80%94%20Object%20Element.md) |

---

## 🧩 HTML5 Media Elements

HTML provides several built-in elements for working with multimedia content.

| Element | Description | Main Purpose |
|:---:|---|---|
| `<audio>` | Audio content | Play sound and music |
| `<video>` | Video content | Display videos |
| `<source>` | Alternative media source | Provide multiple media formats |
| `<track>` | Timed text track | Add subtitles and captions |
| `<iframe>` | Inline frame | Embed external webpages |
| `<embed>` | External resource | Embed supported external content |
| `<object>` | External resource | Embed content with fallback support |

---

## ⚙️ Important Media Attributes

Understanding media attributes is essential for controlling multimedia behavior.

| Attribute | Description |
|---|---|
| `src` | Specifies the media file URL |
| `controls` | Displays built-in media playback controls |
| `autoplay` | Attempts automatic playback |
| `muted` | Starts media without sound |
| `loop` | Repeats media after completion |
| `poster` | Displays a video preview thumbnail image |
| `preload` | Provides a media loading hint (`none`, `metadata`, `auto`) |
| `width` | Sets the media width |
| `height` | Sets the media height |
| `type` | Specifies the media MIME type |
| `kind` | Defines the type of text track |
| `srclang` | Specifies the subtitle language code |
| `label` | Provides a readable track name |
| `default` | Marks a track as enabled by default |

### 💡 Important Notes

- `autoplay` with sound is restricted by modern browsers to improve user experience.
- Muted autoplay (`autoplay muted`) is generally more likely to work across browsers.
- `preload` is only a browser hint, not a strict loading instruction.
- The `poster` attribute works with `<video>`, not `<audio>`.
- Browser compatibility depends on the **media codec** inside the container, not just the file extension.

---

## 🎧 Common Media Formats

### Audio Formats

| Format | Description |
|---|---|
| **MP3** | Widely used compressed audio format |
| **WAV** | Common uncompressed audio format |
| **OGG** | Open multimedia container |

### Video Formats

| Format | Description |
|---|---|
| **MP4** | Widely used video container |
| **WebM** | Web-friendly multimedia container |
| **Ogg** | Open multimedia container |

> **Note:** Actual playback support depends on the codecs inside the media container and browser compatibility.

### Subtitle Format

| Format | Description |
|---|---|
| **WebVTT (`.vtt`)** | Standard format for HTML5 video subtitles and captions |

---

## 💻 Code Examples

### 01. Audio Player

```html
<audio controls>
  <source src="music.mp3" type="audio/mpeg">
  Your browser does not support audio playback.
</audio>
```

### 02. Video Player

```html
<video controls width="640" poster="thumbnail.jpg">
  <source src="tutorial.mp4" type="video/mp4">
  Your browser does not support video playback.
</video>
```

### 03. Video with Subtitles

```html
<video controls width="640">

  <source src="lesson.mp4" type="video/mp4">

  <track
    src="english.vtt"
    kind="subtitles"
    srclang="en"
    label="English"
    default
  >

</video>
```

### 04. YouTube Video

```html
<iframe
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="HTML Tutorial"
  width="560"
  height="315"
  allowfullscreen>
</iframe>
```

---

## 📁 Recommended Project Structure

Organize your media files properly when building real-world projects.

```text
media-project/
│
├── index.html
│
├── css/
│   └── style.css
│
├── assets/
│   ├── audio/
│   │   ├── song.mp3
│   │   └── lesson.mp3
│   │
│   ├── video/
│   │   ├── tutorial.mp4
│   │   └── introduction.webm
│   │
│   ├── images/
│   │   └── thumbnail.jpg
│   │
│   └── subtitles/
│       ├── english.vtt
│       └── bangla.vtt
│
└── README.md
```

---

# 🚀 Practice Projects

Theory is important, but practical implementation makes your HTML skills stronger.

Complete these projects after studying all 11 topics.

### 🟢 Project 01 — Music Player Layout

**Level:** Beginner

**Requirements:**

- Create a music player interface.
- Add an album cover.
- Display song title and artist name.
- Add an audio player using the `controls` attribute.
- Add multiple songs.

**Goal:** Understand audio embedding and audio attributes.

### 🟡 Project 02 — Video Tutorial Page

**Level:** Intermediate

**Requirements:**

- Create a video tutorial webpage.
- Embed a video using `<video>` with a `poster` image.
- Use multiple video sources (`<source>`).
- Add English and Bangla subtitles (`<track>`).
- Make the video responsive.

**Goal:** Understand video, source, track, and subtitle elements.

### 🔵 Project 03 — YouTube Video Gallery

**Level:** Intermediate

**Requirements:**

- Create a YouTube video gallery.
- Embed multiple videos using `<iframe>`.
- Display video titles and descriptions.
- Use responsive layouts.
- Add descriptive `title` attributes on iframes.

**Goal:** Understand `<iframe>` and external video embedding.

### 🔴 Project 04 — Educational Media Website

**Level:** Intermediate

**Requirements:**

- Build a complete educational media webpage with header and navigation.
- Include a course introduction.
- Create an audio lesson section.
- Create a video tutorial section.
- Add a YouTube video gallery.
- Integrate subtitles and captions.
- Embed or link PDF course notes.
- Ensure a responsive layout and a clean footer section.

**Goal:** Combine all Phase 09 concepts into one practical project.

---

## 🧠 Interview Preparation

Practice answering these questions without looking at your notes.

1. What is HTML5 multimedia?
2. What is the purpose of the `<audio>` element?
3. What is the difference between `<audio>` and `<video>`?
4. What is the purpose of the `<source>` element?
5. What is the difference between `controls` and `autoplay`?
6. Why do modern browsers restrict `autoplay`?
7. What is the purpose of the `muted` attribute?
8. What does the `poster` attribute do?
9. What are the values of the `preload` attribute?
10. What is the purpose of the `<track>` element?
11. What is WebVTT?
12. What is the difference between subtitles and captions?
13. How can you embed a YouTube video?
14. What is an `<iframe>`?
15. What is the purpose of the `<iframe>` `title` attribute?
16. What is the difference between `<iframe>` and `<embed>`?
17. What is the difference between `<embed>` and `<object>`?
18. What is the purpose of the `sandbox` attribute?

---

## ⚠️ Common Mistakes to Avoid

- Forgetting the `controls` attribute, leaving users unable to play or pause media.
- Using incorrect relative media file paths.
- Providing unsupported media formats or codecs.
- Expecting `autoplay` with sound to work automatically.
- Forgetting subtitles or captions for accessibility.
- Using an invalid WebVTT (`.vtt`) file structure.
- Using a standard YouTube `watch?v=` URL instead of an `/embed/` URL inside an `<iframe>`.
- Forgetting the `title` attribute on `<iframe>` elements.
- Not making embedded videos responsive across screen sizes.
- Ignoring media loading performance (`preload` / `loading="lazy"`).
- Forgetting fallback text or content for embedded resources.

---

## ♿ Accessibility & Best Practices

Follow these practices when creating multimedia websites.

- Provide **captions** for prerecorded videos, including relevant sound effects and speaker cues.
- Provide **subtitles** for multilingual audiences.
- Always include descriptive `title` attributes on `<iframe>` elements.
- Give users full access to media controls.
- Avoid unexpected audio playback.
- Provide alternative download links for important embedded documents, such as PDFs.
- Use `loading="lazy"` for off-screen iframes to improve initial page load speed.
- Compress and optimize media files to reduce bandwidth usage.
- Make media containers responsive.

---

## ✅ Phase 09 — Completion Checklist

Track your learning progress.

### 🎧 Audio

- [ ] Understand the `<audio>` element.
- [ ] Learn audio attributes.
- [ ] Build a Music Player Layout.

### 🎬 Video

- [ ] Understand the `<video>` element.
- [ ] Learn video attributes.
- [ ] Understand the `poster` attribute.
- [ ] Build a Video Tutorial Page.

### 📂 Media Sources & Captions

- [ ] Understand the `<source>` element.
- [ ] Understand the `<track>` element.
- [ ] Learn the difference between subtitles and captions.
- [ ] Create a valid WebVTT (`.vtt`) file.
- [ ] Add English and Bangla subtitles.

### 🌐 External Media

- [ ] Learn YouTube embedding.
- [ ] Understand the `<iframe>` element.
- [ ] Learn the `<embed>` element.
- [ ] Learn the `<object>` element.
- [ ] Build a YouTube Video Gallery.

### 🛠️ Final Practice

- [ ] Complete the Music Player Layout.
- [ ] Complete the Video Tutorial Page.
- [ ] Complete the YouTube Video Gallery.
- [ ] Complete the Educational Media Website.
- [ ] Push all practice code to GitHub.

---

## 🏆 Final Learning Outcome

After completing **Phase 09**, you should be able to:

- Integrate audio and video cleanly into HTML5 webpages.
- Control multimedia playback behavior with standard attributes.
- Provide multiple media formats for cross-browser compatibility.
- Add accessible subtitles and captions using WebVTT.
- Embed YouTube videos and external content safely.
- Differentiate between `<iframe>`, `<embed>`, and `<object>`.
- Build complete, responsive multimedia-rich webpages.

> **Keep Learning. Keep Practicing. Keep Building.**

---

<p align="center">
  <b>HTML5 Mastery — Phase 09 Completed 🎉</b>
  <br>
  <i>One Step Closer to Becoming a Better Web Developer.</i>
</p>
