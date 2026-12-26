# 05. HTML Source Element

## 1. What is the Source Element?

The HTML `<source>` element specifies alternative media resources for `<audio>` and `<video>` elements.

It is an empty element, meaning it does not need a closing tag.

### সহজ বাংলা Explanation

একই audio বা video-এর একাধিক format থাকলে `<source>` ব্যবহার করে browser-কে alternative file দেওয়া যায়।

Browser supported source নির্বাচন করার চেষ্টা করে।

## 2. Why Do We Use Source?

- To provide multiple media formats.
- To improve browser compatibility.
- To give browsers alternative media files.
- To specify media types.

## 3. Syntax

```html
<source src="media-file.mp4" type="video/mp4">
```

## 4. Important Attributes

| Attribute | Purpose |
|---|---|
| `src` | Specifies the media URL |
| `type` | Specifies the MIME type |
| `media` | Specifies media conditions for responsive sources |

## 5. Video Example

```html
<video controls width="640">

  <source src="video.mp4" type="video/mp4">
  <source src="video.webm" type="video/webm">

  Your browser does not support video playback.

</video>
```

The browser tries the available sources in order.

## 6. Audio Example

```html
<audio controls>

  <source src="music.mp3" type="audio/mpeg">
  <source src="music.ogg" type="audio/ogg">

  Your browser does not support audio playback.

</audio>
```

## 7. Expected Output

The browser selects a supported media source and displays the audio or video player.

## 8. Real-Life Use Cases

- Cross-browser media compatibility.
- Video streaming websites.
- Music platforms.
- Educational media websites.

## 9. Common Mistakes

- Forgetting the `src` attribute.
- Using incorrect MIME types.
- Placing `<source>` outside its supported parent element.
- Assuming multiple sources are played together.

## 10. Interview Questions

1. What is the `<source>` element?
2. Why do we use multiple source elements?
3. What is the purpose of the `type` attribute?
4. Is `<source>` an empty element?
5. Can `<source>` be used with `<picture>`?

## 11. Practice Problems

1. Add two video sources.
2. Add two audio sources.
3. Use correct MIME types.
4. Create a video player with fallback text.
5. Experiment with the source order.

## 12. Quick Revision

- `<source>` provides alternative media resources.
- `src` defines the resource location.
- `type` defines the MIME type.
- It is an empty element.
- It is commonly used inside `<audio>`, `<video>`, and `<picture>`.
