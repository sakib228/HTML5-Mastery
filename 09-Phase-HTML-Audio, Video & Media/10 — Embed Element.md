# 10. HTML Embed Element

## 1. What is the Embed Element?

The HTML `<embed>` element embeds external content into a webpage.

It is commonly associated with external resources such as certain media or document formats.

### সহজ বাংলা Explanation

`<embed>` দিয়ে webpage-এর মধ্যে external resource embed করা যায়।

তবে modern web development-এ নির্দিষ্ট content-এর জন্য `<video>`, `<audio>`, বা `<iframe>` অনেক সময় বেশি উপযুক্ত।

## 2. Syntax

```html
<embed
  src="document.pdf"
  type="application/pdf"
  width="600"
  height="400">
```

## 3. Important Attributes

| Attribute | Purpose |
|---|---|
| `src` | Specifies the external resource |
| `type` | Specifies the MIME type |
| `width` | Sets the width |
| `height` | Sets the height |

## 4. PDF Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Embed PDF</title>
</head>
<body>

  <h1>My PDF Document</h1>

  <embed
    src="document.pdf"
    type="application/pdf"
    width="600"
    height="500">

</body>
</html>
```

**Note:** PDF rendering through `<embed>` depends on browser support and settings.

## 5. Expected Output

If the browser supports the embedded resource, it displays the PDF or other supported external content.

## 6. Real-Life Use Cases

- PDF previews.
- External document embedding.
- Supported media resources.
- Legacy embedded content.

## 7. Common Mistakes

- Using an incorrect resource path.
- Forgetting the MIME type.
- Assuming every file format is supported.
- Depending on `<embed>` when a more suitable element exists.
- Not providing an alternative way to access important documents.

## 8. Interview Questions

1. What is the `<embed>` element?
2. What is the purpose of the `src` attribute?
3. What is a MIME type?
4. Can we use embed for PDFs?
5. What is the difference between iframe and embed?

## 9. Practice Problems

1. Embed a PDF document.
2. Set width and height.
3. Experiment with different MIME types.
4. Create a document preview page.
5. Provide a normal link as an alternative to the embedded PDF.

## 10. Quick Revision

- `<embed>` embeds external content.
- `src` defines the resource.
- `type` specifies its MIME type.
- Browser support varies by resource type.
