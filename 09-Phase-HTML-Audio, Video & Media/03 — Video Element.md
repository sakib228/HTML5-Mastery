# 03. HTML Video Element

## 1. What is the Video Element?

The HTML `<video>` element is used to embed video content into a webpage.

It allows users to watch videos directly in a browser without requiring an external video player.

### সহজ বাংলা Explanation

`<video>` element দিয়ে website-এর মধ্যে video দেখানো যায়।

যেমন:
- Online tutorials
- Course videos
- Product demonstrations
- Educational videos
- Video galleries

## 2. Why Do We Use Video?

- To display video lessons.
- To create educational websites.
- To show product demonstrations.
- To build video galleries.
- To provide visual information.

## 3. Syntax

```html
<video controls width="640">
  <source src="video.mp4" type="video/mp4">
  Your browser does not support video playback.
</video>
```

## 4. Basic Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Video Example</title>
</head>
<body>

  <h1>My First Video</h1>

  <video controls width="640">
    <source src="tutorial.mp4" type="video/mp4">
    Your browser does not support the video element.
  </video>

</body>
</html>
```

## 5. Expected Output

A video player appears on the webpage.

Users can:
- Play and pause.
- Adjust volume.
- Change playback position.
- Enter fullscreen mode.

Available controls depend on the browser.

## 6. Video Formats

| Format | Description |
|---|---|
| MP4 | Common video container |
| WebM | Web-friendly media container |
| Ogg | Open multimedia container |

**Important:** Actual browser compatibility depends on the codecs used inside the video file.

## 7. Real-Life Use Cases

- Online course websites.
- Video tutorial platforms.
- Product demo pages.
- Personal portfolio websites.
- Educational websites.

## 8. Common Mistakes

- Forgetting the `controls` attribute.
- Using incorrect video paths.
- Forgetting fallback text.
- Using unsupported codecs.
- Not making the video responsive.

## 9. Interview Questions

1. What is the HTML video element?
2. Why do we use `<video>`?
3. What is the difference between `<audio>` and `<video>`?
4. Which video formats are commonly used?
5. Can we embed multiple video sources?

## 10. Practice Problems

1. Create a webpage with a video player.
2. Add a tutorial video.
3. Display a video with a specific width.
4. Create a video gallery.
5. Build a course video section.

## 11. Quick Revision

- `<video>` embeds video content.
- `controls` displays playback controls.
- `<source>` provides video file information.
- MP4 and WebM are commonly used formats.
