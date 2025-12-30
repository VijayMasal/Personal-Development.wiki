<html><head></head><body><p>Here is <strong>everything as a single, ready-to-use <code inline="">.md</code> file</strong>.<br>You can <strong>copy–paste this entire content</strong> into a file like:</p><pre><code>flutter-streams.md
</code></pre><p>or directly into a <strong>GitHub Wiki page</strong>.</p><hr><pre><code class="language-md"># Stream, StreamBuilder &amp; FutureBuilder in Flutter

In Flutter, **Stream**, **StreamBuilder**, and **FutureBuilder** are used to handle **asynchronous data** in the UI.  
They are **VERY common in interviews and real apps**.

This document explains them **slowly, clearly, and with examples** 👇

---

## 1️⃣ What is a `Stream`?

A **Stream** is a sequence of asynchronous data events.

### Simple definition

&gt; A `Future` gives **one value once**  
&gt; A `Stream` gives **many values over time**

---

### 🔹 When do we use Stream?

Use a Stream when data:

- Changes continuously
- Comes in parts
- Needs real-time updates

#### Common examples

- Live chat messages
- Firebase Realtime Database / Firestore
- Sensor data
- Countdown timer
- WebSocket updates

---

### 🔹 Stream Example (Basic)

```dart
Stream&lt;int&gt; numberStream() async* {
  for (int i = 1; i &lt;= 5; i++) {
    await Future.delayed(Duration(seconds: 1));
    yield i;
  }
}
</code></pre><h4>What is happening?</h4><ul><li><p><code inline="">async*</code> → creates a stream</p></li><li><p><code inline="">yield</code> → sends values one by one</p></li><li><p>Every second → new value is emitted</p></li></ul><p><strong>Output:</strong></p><pre><code>1 → 2 → 3 → 4 → 5
</code></pre><hr><h2>2️⃣ Difference Between Future and Stream</h2>
Feature | Future | Stream
-- | -- | --
Values | One | Multiple
Duration | Once | Continuous
Example | API call | Live chat
Keyword | async | async*
Result | return | yield

<hr><h2>7️⃣ Common Interview Mistakes ⚠️</h2><p>❌ Calling Future inside <code inline="">build()</code> repeatedly<br>❌ Using FutureBuilder for live data<br>❌ Using StreamBuilder for one-time API call</p><p>✅ Call Future once in <code inline="">initState</code><br>✅ Use Stream for real-time updates</p><hr><h2>8️⃣ Real-Life Analogy 🚍</h2><h3>Bus Stop Example</h3><ul><li><p><strong>Future</strong> → Taxi (comes once)</p></li><li><p><strong>Stream</strong> → Bus route (many buses)</p></li><li><p><strong>FutureBuilder</strong> → Waiting for taxi</p></li><li><p><strong>StreamBuilder</strong> → Watching buses arrive</p></li></ul><hr><h2>9️⃣ One-Line Interview Answers</h2><ul><li><p><strong>Future = single async result</strong></p></li><li><p><strong>Stream = multiple async results</strong></p></li><li><p><strong>FutureBuilder = build UI once</strong></p></li><li><p><strong>StreamBuilder = build UI repeatedly</strong></p></li></ul><pre><code>
---

</body></html>