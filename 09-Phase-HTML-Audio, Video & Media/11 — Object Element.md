# 11. HTML Object Element

## 1. What is the Object Element?

The HTML `<object>` element embeds an external resource into a webpage.

It can also contain fallback content that appears when the embedded resource cannot be displayed.

### সহজ বাংলা Explanation

`<object>` দিয়ে external resource যেমন PDF document embed করা যায়।

এর একটি সুবিধা হলো embedded resource display না হলে fallback content দেখানো যায়।

## 2. Syntax

```html
<object
  data="document.pdf"
  type="application/pdf"
  width="600"
  height="400">

  <p>
    Your browser cannot display this PDF.
    <a href="document.pdf">Download PDF</a>
  </p>

</object>
```

## 3. Important Attributes

| Attribute | Purpose |
|---|---|
| `data` | Specifies the resource URL |
| `type` | Specifies the MIME type |
| `width` | Sets the width |
| `height` | Sets the height |
| `name` | Gives the embedded object a name |
| `form` | Associates the object with a form |

## 4. PDF Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Object Example</title>
</head>
<body>

  <h1>PDF Preview</h1>

  <object
    data="notes.pdf"
    type="application/pdf"
    width="600"
    height="500">

    <p>
      PDF preview is not available.
      <a href="notes.pdf">Download the PDF</a>
    </p>

  </object>

</body>
</html>
```

## 5. Understanding Fallback Content

The content placed between `<object>` and `</object>` can act as fallback content when the external resource cannot be rendered.

Example:

```html
<object data="file.pdf" type="application/pdf">

  <p>
    Unable to display this document.
    <a href="file.pdf">Open or download it here.</a>
  </p>

</object>
```

## 6. Object vs Embed

| Object | Embed |
|---|---|
| Uses `data` for the resource URL | Uses `src` for the resource URL |
| Has opening and closing tags | Is an empty element |
| Can contain fallback content | Does not provide the same child fallback pattern |
| Supports additional attributes such as `form` | Has a simpler attribute set |

## 7. Expected Output

The browser attempts to display the PDF inside the webpage.

If it cannot display the resource, fallback content may be shown.

## 8. Real-Life Use Cases

- PDF document previews.
- External document embedding.
- Supported external resources.
- Legacy multimedia content.

## 9. Common Mistakes

- Using `src` instead of `data`.
- Forgetting the MIME type.
- Using an incorrect resource path.
- Forgetting fallback content.
- Assuming every browser supports every embedded format.

## 10. Interview Questions

1. What is the `<object>` element?
2. What is the purpose of the `data` attribute?
3. How does fallback content work?
4. What is the difference between object and embed?
5. Can object embed a PDF?

## 11. Practice Problems

1. Embed a PDF using object.
2. Add fallback text.
3. Add a download link.
4. Set width and height.
5. Compare object and embed using the same PDF.

## 12. Quick Revision

- `<object>` embeds external resources.
- `data` specifies the resource URL.
- `type` specifies the MIME type.
- Fallback content can be placed inside the element.
