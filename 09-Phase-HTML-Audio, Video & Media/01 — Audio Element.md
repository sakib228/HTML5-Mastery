# 01. HTML Audio Element

## 1. What is the Audio Element?

The HTML `<audio>` element is used to embed sound content into a webpage.

It allows users to listen to music, podcasts, voice recordings, and other audio files directly in the browser.

### সহজ বাংলা Explanation

HTML-এর `<audio>` element ব্যবহার করে website-এর মধ্যে audio বা sound play করানো যায়।

যেমন:
- Music player
- Podcast website
- Online audio lessons
- Voice recording player

## 2. Why Do We Use the Audio Element?

- To play music on websites.
- To add podcast episodes.
- To provide audio lessons.
- To play voice recordings.
- To make websites more interactive.

## 3. Syntax

```html
<audio controls>
  <source src="audio/song.mp3" type="audio/mpeg">
  Your browser does not support the audio element.
</audio>
```

## 4. Basic Example

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Audio Example</title>
</head>
<body>

  <h1>My Audio Player</h1>

  <audio controls>
    <source src="music.mp3" type="audio/mpeg">
    Your browser does not support audio playback.
  </audio>

</body>
</html>
```

## 5. Expected Output

A browser audio player will appear with playback controls.

Users can:
- Play audio.
- Pause audio.
- Adjust volume.
- Seek through the audio.

The exact player design depends on the browser.

## 6. Real-Life Use Cases

- Spotify-style music interfaces.
- Podcast platforms.
- Online learning platforms.
- Audio books.
- Language learning websites.

## 7. Common Mistakes

- Forgetting the `controls` attribute.
- Using an incorrect audio file path.
- Using an unsupported audio codec.
- Forgetting fallback text.
- Assuming that every browser supports every audio format.

## 8. Interview Questions

1. What is the HTML audio element?
2. Why do we use `<audio>`?
3. Can we play audio without JavaScript?
4. What is the purpose of the `controls` attribute?
5. Which audio formats are commonly used in HTML?

## 9. Practice Problems

1. Create a webpage with one audio player.
2. Add three different audio files.
3. Display the title of each audio.
4. Create a simple podcast webpage.
5. Build a music player layout using HTML and CSS.

## 10. Quick Revision

- `<audio>` embeds audio content.
- `controls` displays the browser's audio controls.
- `<source>` specifies the audio file.
- MP3, WAV, and OGG are common audio formats.
