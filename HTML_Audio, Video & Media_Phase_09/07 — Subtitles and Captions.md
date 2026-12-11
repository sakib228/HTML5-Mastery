# 07. Subtitles and Captions in HTML

## 1. What are Subtitles?

Subtitles display spoken dialogue as text, often translating speech into another language.

## 2. What are Captions?

Captions provide dialogue and relevant non-speech audio information.

Example:

```text
[Music playing]
Welcome to the lesson.
[Door closes]
```

### সহজ বাংলা Explanation

- **Subtitles:** সাধারণত কথাবার্তা text আকারে দেখায়, অনেক সময় অন্য ভাষায়।
- **Captions:** কথাবার্তার পাশাপাশি গুরুত্বপূর্ণ sound information-ও দেখায়।

## 3. Why Are They Important?

- Improve accessibility.
- Help viewers understand dialogue.
- Support different languages.
- Help users watch videos without sound.
- Improve learning experiences.

## 4. WebVTT Format

WebVTT means Web Video Text Tracks.

It is a text-based format commonly used for subtitles and captions in HTML.

File extension: `.vtt`

## 5. WebVTT Example

```vtt
WEBVTT

00:00:00.000 --> 00:00:03.000
Welcome to our website.

00:00:03.000 --> 00:00:06.000
Let's learn HTML5.
```

## 6. Adding Subtitles to Video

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

  <track
    src="bangla.vtt"
    kind="subtitles"
    srclang="bn"
    label="Bangla"
  >

</video>
```

## 7. Subtitles vs Captions

| Subtitles | Captions |
|---|---|
| Focus on spoken dialogue | Include dialogue and relevant sound information |
| Often translate dialogue | Often represent sounds in the original language |
| Help language understanding | Help accessibility |
| May omit sound effects | Include meaningful sound effects |

## 8. Real-Life Use Cases

- YouTube videos.
- Online courses.
- Movies and documentaries.
- Language learning platforms.
- Accessibility-focused websites.

## 9. Common Mistakes

- Incorrect timestamp format.
- Missing `WEBVTT` header.
- Wrong subtitle file path.
- Incorrect language code.
- Confusing subtitles and captions.

## 10. Interview Questions

1. What are subtitles?
2. What are captions?
3. What is WebVTT?
4. Which HTML element adds subtitles?
5. Why are captions important for accessibility?

## 11. Practice Problems

1. Create an English subtitle file.
2. Create a Bangla subtitle file.
3. Add both tracks to one video.
4. Create captions that include sound effects.
5. Build a multilingual video player.

## 12. Quick Revision

- Subtitles represent spoken dialogue.
- Captions include dialogue and relevant sound information.
- WebVTT is a common timed-text format.
- `<track>` connects text tracks to media.
