# 08. Embedding YouTube Videos in HTML

## 1. What is YouTube Embedding?

YouTube embedding allows developers to display YouTube videos directly inside their webpages.

It is commonly done using the HTML `<iframe>` element.

### সহজ বাংলা Explanation

YouTube-এর video নিজের website-এর মধ্যে দেখাতে চাইলে YouTube embed code ব্যবহার করা যায়।

এতে visitor website না ছেড়েই video দেখতে পারে।

## 2. Why Do We Use YouTube Embedding?

- To display tutorials.
- To create video galleries.
- To build educational websites.
- To show product demonstrations.
- To avoid hosting every video file ourselves.

## 3. How to Get YouTube Embed Code

1. Open a YouTube video.
2. Click the Share button.
3. Select Embed.
4. Copy the iframe code.
5. Paste it into your HTML.

## 4. Basic Syntax

```html
<iframe
  width="560"
  height="315"
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="YouTube video player"
  allowfullscreen>
</iframe>
```

Replace `VIDEO_ID` with the actual YouTube video ID.

## 5. Complete Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>YouTube Embed</title>
</head>
<body>

  <h1>HTML Tutorial</h1>

  <iframe
    width="560"
    height="315"
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="HTML Tutorial Video"
    allowfullscreen>
  </iframe>

</body>
</html>
```

## 6. Responsive YouTube Embed

HTML:

```html
<div class="video-container">
  <iframe
    src="https://www.youtube.com/embed/VIDEO_ID"
    title="HTML Tutorial"
    allowfullscreen>
  </iframe>
</div>
```

CSS:

```css
.video-container {
  width: 100%;
  aspect-ratio: 16 / 9;
}

.video-container iframe {
  width: 100%;
  height: 100%;
  border: none;
}
```

## 7. Expected Output

A YouTube video player appears inside the webpage.

The responsive version adjusts to the width of its container while maintaining a 16:9 aspect ratio.

## 8. Real-Life Use Cases

- Educational websites.
- Online course platforms.
- Portfolio websites.
- Video galleries.
- Product review websites.

## 9. Common Mistakes

- Using the normal YouTube watch URL instead of the embed URL.
- Forgetting the video ID.
- Forgetting the iframe title.
- Not making the iframe responsive.
- Assuming every video allows embedding.

## 10. Interview Questions

1. What is YouTube embedding?
2. Which HTML element is used to embed YouTube videos?
3. What is a YouTube video ID?
4. What is the difference between a watch URL and an embed URL?
5. How can you make an embedded YouTube video responsive?

## 11. Practice Problems

1. Embed one YouTube video.
2. Create a page with three YouTube videos.
3. Build a responsive video gallery.
4. Add titles and descriptions.
5. Create an educational video webpage.

## 12. Quick Revision

- YouTube videos are commonly embedded using `<iframe>`.
- Use the `/embed/VIDEO_ID` URL format.
- Add a descriptive `title`.
- Use CSS `aspect-ratio` for responsive sizing.
