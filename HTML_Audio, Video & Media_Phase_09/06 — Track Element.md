# 06. HTML Track Element

## 1. What is the Track Element?

The HTML `<track>` element is used to add timed text tracks to audio and video elements.

These tracks can provide subtitles, captions, descriptions, chapters, and metadata.

### সহজ বাংলা Explanation

Video বা audio-এর সাথে subtitle, caption বা অন্য timed text যুক্ত করতে `<track>` ব্যবহার করা হয়।

## 2. Syntax

```html
<track
  src="subtitles.vtt"
  kind="subtitles"
  srclang="en"
  label="English"
>
```

## 3. Important Attributes

| Attribute | Purpose |
|---|---|
| `src` | Specifies the WebVTT file |
| `kind` | Defines the type of track |
| `srclang` | Specifies the language |
| `label` | Displays a readable track name |
| `default` | Marks a track as the default |

## 4. Track Kind Values

| Kind | Purpose |
|---|---|
| `subtitles` | Translated or additional dialogue text |
| `captions` | Dialogue and relevant sound information |
| `descriptions` | Text descriptions of visual content |
| `chapters` | Navigation chapter information |
| `metadata` | Data for scripts or other processing |

## 5. Video Example

```html
<video controls width="640">

  <source src="lesson.mp4" type="video/mp4">

  <track
    src="subtitles-en.vtt"
    kind="subtitles"
    srclang="en"
    label="English"
    default
  >

</video>
```

## 6. WebVTT File Example

Create a file named `subtitles-en.vtt`.

```vtt
WEBVTT

00:00:00.000 --> 00:00:03.000
Welcome to HTML Media Learning.

00:00:03.000 --> 00:00:06.000
Today we will learn the video element.
```

The first line must be `WEBVTT`.

## 7. Expected Output

The video player can offer an English subtitle track when the browser supports and loads it successfully.

## 8. Real-Life Use Cases

- Online course videos.
- Multilingual video platforms.
- Accessibility support.
- Educational websites.
- Video documentation.

## 9. Common Mistakes

- Using an incorrect VTT file path.
- Forgetting the `WEBVTT` header.
- Using incorrect timestamp formatting.
- Forgetting `srclang`.
- Using an unsupported `kind` value.

## 10. Interview Questions

1. What is the `<track>` element?
2. Why do we use WebVTT?
3. What is the purpose of `kind`?
4. What does `srclang` mean?
5. What does the `default` attribute do?
6. What is the difference between subtitles and captions?

## 11. Practice Problems

1. Add English subtitles to a video.
2. Create a Bengali subtitle file.
3. Add two subtitle languages.
4. Mark one subtitle track as default.
5. Create a video lesson with captions.

## 12. Quick Revision

- `<track>` adds timed text.
- `.vtt` is a common subtitle file format.
- `kind` defines the track type.
- `srclang` defines the language.
- `default` marks the default track.
