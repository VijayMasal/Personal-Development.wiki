<html><head></head><body><p>In Flutter, <strong>Stream</strong>, <strong>StreamBuilder</strong>, and <strong>FutureBuilder</strong> are used to handle <strong>asynchronous data</strong> in the UI.<br>They are VERY common in interviews and real apps.</p><p>I’ll explain <strong>slowly, clearly, and with examples</strong> 👇</p><hr><h1>1️⃣ What is a <code inline="">Stream</code>?</h1><p>A <strong>Stream</strong> is a sequence of asynchronous data events.</p><h3>Simple definition</h3><blockquote><p>A <code inline="">Future</code> gives <strong>one value once</strong><br>A <code inline="">Stream</code> gives <strong>many values over time</strong></p></blockquote><hr><h2>🔹 When do we use Stream?</h2><p>Use Stream when data:</p><ul><li><p>Changes continuously</p></li><li><p>Comes in parts</p></li><li><p>Needs real-time updates</p></li></ul><h3>Common examples</h3><ul><li><p>Live chat messages</p></li><li><p>Firebase realtime database</p></li><li><p>Sensor data</p></li><li><p>Countdown timer</p></li><li><p>WebSocket updates</p></li></ul><hr><h2>🔹 Stream Example (Basic)</h2><pre><code class="language-dart">Stream&lt;int&gt; numberStream() async* {
  for (int i = 1; i &lt;= 5; i++) {
    await Future.delayed(Duration(seconds: 1));
    yield i;
  }
}
</code></pre><h3>What is happening?</h3><ul><li><p><code inline="">async*</code> → creates a stream</p></li><li><p><code inline="">yield</code> → sends values one by one</p></li><li><p>Every second → new value is emitted</p></li></ul><p>Output:</p><pre><code>1 → 2 → 3 → 4 → 5
</code></pre><hr><h1>2️⃣ Difference Between Future and Stream</h1>
Feature | Future | Stream
-- | -- | --
Values | One | Multiple
Duration | Once | Continuous
Example | API call | Live chat
Keyword | async | async*
Result | return | yield

<hr><h1>7️⃣ Common Interview Mistakes ⚠️</h1><p>❌ Calling Future inside <code inline="">build()</code> repeatedly<br>❌ Using FutureBuilder for live data<br>❌ Using StreamBuilder for one-time API call</p><p>✅ Call Future once in <code inline="">initState</code><br>✅ Use Stream for real-time updates</p><hr><h1>8️⃣ Real-Life Analogy 🚍</h1><h3>Bus Stop Example</h3><ul><li><p><strong>Future</strong> → Taxi (comes once)</p></li><li><p><strong>Stream</strong> → Bus route (many buses)</p></li><li><p><strong>FutureBuilder</strong> → Waiting for taxi</p></li><li><p><strong>StreamBuilder</strong> → Watching buses arrive</p></li></ul><hr><h1>9️⃣ One-Line Interview Answers</h1><ul><li><p><strong>Future = single async result</strong></p></li><li><p><strong>Stream = multiple async results</strong></p></li><li><p><strong>FutureBuilder = build UI once</strong></p></li><li><p><strong>StreamBuilder = build UI repeatedly</strong></p></li></ul></body></html>