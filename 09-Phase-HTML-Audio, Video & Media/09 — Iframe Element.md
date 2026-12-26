# 09. HTML Iframe Element

## 1. What is an Iframe?

The HTML `<iframe>` element embeds another webpage or external browsing context inside the current webpage.

Iframe means Inline Frame.

### সহজ বাংলা Explanation

`<iframe>` ব্যবহার করে একটি webpage-এর ভিতরে অন্য webpage বা supported external content দেখানো যায়।

## 2. Why Do We Use Iframe?

- To embed YouTube videos.
- To display maps.
- To show external webpages.
- To embed online documents.
- To display third-party content.

## 3. Syntax

```html
<iframe
  src="https://example.com"
  title="Example Website"
  width="600"
  height="400">
</iframe>
```

## 4. Important Attributes

| Attribute | Purpose |
|---|---|
| `src` | Specifies the embedded resource |
| `title` | Provides an accessible description |
| `width` | Sets the width |
| `height` | Sets the height |
| `loading` | Controls loading behavior |
| `allow` | Specifies allowed features |
| `allowfullscreen` | Allows fullscreen presentation |
| `sandbox` | Applies restrictions to embedded content |

## 5. Basic Example

```html
<iframe
  src="https://example.com"
  width="600"
  height="400"
  title="Example Website">
</iframe>
```

Some websites block being embedded in iframes. Therefore, an external page may not always load.

## 6. Lazy Loading Example

```html
<iframe
  src="https://www.youtube.com/embed/VIDEO_ID"
  title="Tutorial Video"
  loading="lazy"
  allowfullscreen>
</iframe>
```

`loading="lazy"` allows the browser to defer loading until the iframe is near the viewport.

## 7. Sandbox Example

```html
<iframe
  src="https://example.com"
  title="Sandboxed Content"
  sandbox>
</iframe>
```

The `sandbox` attribute applies restrictions to the embedded content.

Additional permissions can be granted using specific sandbox tokens. Use only the permissions required.

## 8. Expected Output

The browser displays supported external content inside a rectangular embedded frame.

## 9. Real-Life Use Cases

- YouTube video embedding.
- Google Maps embedding.
- Online document previews.
- Payment provider interfaces.
- Third-party widgets.

## 10. Common Mistakes

- Forgetting the `title` attribute.
- Using an incorrect URL.
- Ignoring iframe security.
- Using fixed dimensions without responsive CSS.
- Assuming all websites allow iframe embedding.
- Granting unnecessary sandbox permissions.

## 11. Interview Questions

1. What is an iframe?
2. What does iframe stand for?
3. What is the purpose of the `src` attribute?
4. Why is `title` important?
5. What does `loading="lazy"` do?
6. What is the purpose of `sandbox`?
7. Can every website be embedded using iframe?

## 12. Practice Problems

1. Embed an external webpage.
2. Embed a YouTube video.
3. Create a responsive iframe.
4. Use lazy loading.
5. Experiment with the sandbox attribute.

## 13. Quick Revision

- `<iframe>` embeds another browsing context.
- `src` defines the resource.
- `title` improves accessibility.
- `loading="lazy"` can defer loading.
- `sandbox` restricts embedded content.
