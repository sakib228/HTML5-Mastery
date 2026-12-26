# 02. HTML Audio Attributes

## 1. What are Audio Attributes?

Audio attributes control how an audio file behaves inside an HTML webpage.

### সহজ বাংলা Explanation

Audio attributes দিয়ে audio কীভাবে play হবে, control দেখাবে কি না, automatically play করার চেষ্টা করবে কি না—এসব নির্ধারণ করা যায়।

## 2. Important Audio Attributes

| Attribute | Explanation |
|---|---|
| `controls` | Displays audio controls |
| `autoplay` | Attempts automatic playback |
| `muted` | Mutes the audio |
| `loop` | Repeats audio |
| `preload` | Gives the browser a loading hint |
| `src` | Specifies the audio file URL |

## 3. controls

Displays built-in audio controls.

```html
<audio controls>
  <source src="song.mp3" type="audio/mpeg">
</audio>
```

## 4. autoplay

Attempts to play audio automatically.

```html
<audio autoplay>
  <source src="song.mp3" type="audio/mpeg">
</audio>
```

**Important:** Browsers commonly block autoplay when audio is not muted or playback has not been initiated by the user.

## 5. muted

Starts the audio in a muted state.

```html
<audio controls muted>
  <source src="song.mp3" type="audio/mpeg">
</audio>
```

## 6. loop

Plays the audio again after it finishes.

```html
<audio controls loop>
  <source src="song.mp3" type="audio/mpeg">
</audio>
```

## 7. preload

Provides a hint about how much audio data the browser should load before playback.

Three common values:

| Value | Meaning |
|---|---|
| `none` | Do not preload audio data |
| `metadata` | Load metadata only |
| `auto` | Browser may preload the audio |

```html
<audio controls preload="metadata">
  <source src="song.mp3" type="audio/mpeg">
</audio>
```

**Note:** `preload` is a browser hint, not a strict loading command. It may be ignored when autoplay is used.

## 8. Combined Example

```html
<audio controls loop preload="metadata">
  <source src="music.mp3" type="audio/mpeg">
  Your browser does not support audio.
</audio>
```

## 9. Expected Output

A player appears with controls. The audio metadata may load before playback, and the audio repeats after finishing.

## 10. Real-Life Use Cases

- Background music controls.
- Podcast players.
- Audio learning platforms.
- Repeating meditation sounds.
- Music streaming interfaces.

## 11. Common Mistakes

- Assuming autoplay always works.
- Using `muted` when sound is expected.
- Confusing `preload` with autoplay.
- Forgetting that `loop` repeats the audio.
- Writing invalid preload values.

## 12. Interview Questions

1. What does `controls` do?
2. What is the purpose of `autoplay`?
3. Why do browsers restrict autoplay?
4. What does `muted` do?
5. What is the difference between `preload="none"` and `preload="metadata"`?
6. How does the `loop` attribute work?

## 13. Practice Problems

1. Create an audio player with controls.
2. Add a muted audio player.
3. Create a looping audio player.
4. Use `preload="metadata"`.
5. Experiment with different audio attributes.

## 14. Quick Revision

- `controls` = Show player controls.
- `autoplay` = Attempt automatic playback.
- `muted` = Start without sound.
- `loop` = Repeat playback.
- `preload` = Give loading instructions to the browser.
