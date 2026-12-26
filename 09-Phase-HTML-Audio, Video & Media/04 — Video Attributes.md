# 04. HTML Video Attributes

## 1. What are Video Attributes?

Video attributes control the appearance, loading, and playback behavior of HTML video elements.

## 2. Important Video Attributes

| Attribute | Purpose |
|---|---|
| `controls` | Displays video controls |
| `autoplay` | Attempts automatic playback |
| `muted` | Starts video without sound |
| `loop` | Repeats the video |
| `poster` | Displays a preview image |
| `preload` | Provides a loading hint |
| `width` | Sets video width |
| `height` | Sets video height |

## 3. controls

```html
<video controls>
  <source src="video.mp4" type="video/mp4">
</video>
```

Displays built-in playback controls.

## 4. autoplay

```html
<video autoplay muted>
  <source src="video.mp4" type="video/mp4">
</video>
```

Attempts to start the video automatically.

Muted autoplay is generally more likely to be allowed by modern browsers.

## 5. muted

```html
<video controls muted>
  <source src="video.mp4" type="video/mp4">
</video>
```

Starts the video without sound.

## 6. loop

```html
<video controls loop>
  <source src="video.mp4" type="video/mp4">
</video>
```

Repeats the video after it finishes.

## 7. poster

Displays an image before the video starts playing.

```html
<video controls poster="thumbnail.jpg" width="640">
  <source src="video.mp4" type="video/mp4">
</video>
```

## 8. preload

| Value | Meaning |
|---|---|
| `none` | No preloading hint |
| `metadata` | Load metadata |
| `auto` | Browser may preload the video |

```html
<video controls preload="metadata">
  <source src="video.mp4" type="video/mp4">
</video>
```

## 9. width and height

```html
<video controls width="640" height="360">
  <source src="video.mp4" type="video/mp4">
</video>
```

Sets the displayed dimensions of the video.

## 10. Combined Example

```html
<video
  controls
  muted
  loop
  poster="thumbnail.jpg"
  preload="metadata"
  width="640"
  height="360"
>
  <source src="tutorial.mp4" type="video/mp4">
  Your browser does not support video playback.
</video>
```

## 11. Expected Output

A video player appears with a thumbnail. The player has controls, starts muted, and repeats playback after completion.

## 12. Real-Life Use Cases

- Video tutorial websites.
- Course platforms.
- Product demonstration pages.
- Background video sections.
- Video portfolio projects.

## 13. Common Mistakes

- Using `poster` with an audio element.
- Expecting autoplay to work with sound.
- Setting incorrect width and height.
- Using a large video without considering loading performance.
- Forgetting responsive CSS.

## 14. Interview Questions

1. What is the purpose of the `poster` attribute?
2. What does `muted` do?
3. What is the difference between `loop` and `autoplay`?
4. What are the possible values of `preload`?
5. Why is muted autoplay commonly used?
6. What is the purpose of width and height?

## 15. Practice Problems

1. Create a video player with controls.
2. Add a poster image.
3. Create a muted autoplay video.
4. Create a looping video.
5. Build a responsive video section.

## 16. Quick Revision

- `controls` = Display controls.
- `autoplay` = Attempt automatic playback.
- `muted` = Disable sound initially.
- `loop` = Repeat playback.
- `poster` = Preview image.
- `preload` = Loading hint.
- `width` and `height` = Video dimensions.
