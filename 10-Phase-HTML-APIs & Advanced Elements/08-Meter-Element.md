# 🎚️ HTML Meter Element

- **Phase:** 10 — HTML5 APIs & Advanced Elements
- **File:** `08-Meter-Element.md`

---

## Table of Contents

1. [What is the Meter Element?](#1-what-is-the-meter-element)
2. [Why Do We Use It?](#2-why-do-we-use-it)
3. [Syntax](#3-syntax)
4. [Important Attributes](#4-important-attributes)
5. [Example](#5-example)
6. [Meter vs Progress](#6-meter-vs-progress)
7. [Important Notes](#7-important-notes)
8. [Real-Life Use Cases](#8-real-life-use-cases)
9. [Common Mistakes](#9-common-mistakes)
10. [Interview Questions](#10-interview-questions)
11. [Practice Problems](#11-practice-problems)

---

## 1. What is the Meter Element?

- **English:** The `<meter>` element represents a scalar measurement within a known range, or a fractional value.
- **বাংলা:** নির্দিষ্ট সীমার (known range) ভেতরে কোনো পরিমাপ বা মাত্রা দেখানোর জন্য `<meter>` ব্যবহার করা হয়।

---

## 2. Why Do We Use It?

- Display disk or storage usage.
- Show battery charge levels.
- Represent quiz or exam scores.
- Indicate resource consumption or ratings within a fixed range.

---

## 3. Syntax

```html
<meter value="75" min="0" max="100"></meter>
```

---

## 4. Important Attributes

| Attribute | Purpose |
| :--- | :--- |
| `value` | Current measurement |
| `min` | Minimum value |
| `max` | Maximum value |
| `low` | Defines a low threshold |
| `high` | Defines a high threshold |
| `optimum` | Defines the optimal value |

---

## 5. Example

```html
<label for="storage">Storage Usage:</label>

<meter
  id="storage"
  min="0"
  max="100"
  low="30"
  high="80"
  optimum="20"
  value="65">
</meter>
```

---

## 6. Meter vs Progress

| Progress | Meter |
| :--- | :--- |
| Shows task completion | Shows a measurement |
| Example: Upload progress | Example: Storage usage |
| Represents work progress | Represents a value in a range |

---

## 7. Important Notes

- `<meter>` is not designed to represent task completion.
- Use `<progress>` for task progress.
- Use `<meter>` for measurements with known ranges.
- Always provide a meaningful label.

---

## 8. Real-Life Use Cases

- Storage usage.
- Battery level.
- Rating indicators.
- Test scores.
- Resource usage.

---

## 9. Common Mistakes

- Using `<meter>` for upload progress.
- Forgetting `min` and `max` when custom ranges are needed.
- Using unclear labels.
- Confusing `low`, `high`, and `optimum`.

---

## 10. Interview Questions

1. What is the `<meter>` element?
2. What is the purpose of `min` and `max`?
3. What does `optimum` mean?
4. What is the difference between `<meter>` and `<progress>`?
5. Can `<meter>` represent storage usage?

---

## 11. Practice Problems

1. Create a storage meter.
2. Create a battery level meter.
3. Create a student score meter.
4. Use `low`, `high`, and `optimum`.
5. Build a dashboard with multiple meters.
