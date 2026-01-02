<html><head></head><body><hr><h1>🔄 Flutter Widget Lifecycle (StatefulWidget) — Detailed Explanation</h1><blockquote><p><strong>Important:</strong><br>Only <strong>StatefulWidget</strong> has a lifecycle.<br><code inline="">StatelessWidget</code> only has <code inline="">build()</code>.</p></blockquote><hr><h2>🧠 Big Picture</h2><p>Flutter separates:</p><ul><li><p><strong>Widget</strong> → immutable configuration</p></li><li><p><strong>State</strong> → mutable data + lifecycle</p></li></ul><p>Flutter <strong>creates the State once</strong> and <strong>reuses it across rebuilds</strong>.</p><hr><h2>📌 Complete Lifecycle Flow</h2><pre><code>createState()
   ↓
initState()
   ↓
didChangeDependencies()
   ↓
build()
   ↓
didUpdateWidget()
   ↓
build()
   ↓
deactivate()
   ↓
dispose()
</code></pre><hr><h1>1️⃣ <code inline="">createState()</code></h1><h3>📍 Where?</h3><p>Inside the <code inline="">StatefulWidget</code></p><pre><code class="language-dart">@override
State&lt;MyWidget&gt; createState() =&gt; _MyWidgetState();
</code></pre><h3>🔍 What it does</h3><ul><li><p>Creates the <strong>State object</strong></p></li><li><p>Called <strong>only once</strong></p></li></ul><h3>🧠 Key points</h3><p>✔ Widget is immutable<br>✔ State object lives longer than widget<br>✔ Runs before any lifecycle method of <code inline="">State</code></p><hr><h1>2️⃣ <code inline="">initState()</code></h1><h3>📍 When?</h3><ul><li><p>Called <strong>once</strong> when State is inserted into the tree</p></li></ul><pre><code class="language-dart">@override
void initState() {
  super.initState();
}
</code></pre><h3>🔍 What to do here</h3><p>✔ Initialize:</p><ul><li><p>Controllers (<code inline="">TextEditingController</code>)</p></li><li><p>Animations (<code inline="">AnimationController</code>)</p></li><li><p>Streams</p></li><li><p>Timers</p></li><li><p>API calls (initial fetch)</p></li></ul><h3>❌ What NOT to do</h3><ul><li><p>Access <code inline="">InheritedWidget</code></p></li><li><p>Use <code inline="">Provider.of(context)</code> (without <code inline="">listen: false</code>)</p></li></ul><h3>🧠 Why?</h3><p>Because widget is <strong>not fully attached</strong> to the tree yet.</p><hr><h1>3️⃣ <code inline="">didChangeDependencies()</code></h1><h3>📍 When?</h3><ul><li><p>After <code inline="">initState()</code></p></li><li><p>Whenever an <strong>InheritedWidget</strong> changes</p></li></ul><pre><code class="language-dart">@override
void didChangeDependencies() {
  super.didChangeDependencies();
}
</code></pre><h3>🔍 Used for</h3><p>✔ Theme changes<br>✔ Localization<br>✔ MediaQuery<br>✔ Provider / Riverpod (with listening)</p><h3>🧠 Difference from <code inline="">initState()</code></h3>
initState | didChangeDependencies
-- | --
Runs once | Can run multiple times
No inherited widgets | Safe for inherited widgets

<hr><h1>4️⃣ <code inline="">build()</code></h1><h3>📍 When?</h3><ul><li><p>After <code inline="">initState()</code></p></li><li><p>After <code inline="">setState()</code></p></li><li><p>Parent rebuild</p></li><li><p>Dependency change</p></li></ul><pre><code class="language-dart">@override
Widget build(BuildContext context) {
  return Container();
}
</code></pre><h3>🔍 What it does</h3><p>✔ Builds UI<br>✔ Should be <strong>pure &amp; fast</strong></p><h3>❌ Avoid</h3><ul><li><p>API calls</p></li><li><p>Heavy computation</p></li><li><p>State mutation</p></li></ul><hr><h1>5️⃣ <code inline="">didUpdateWidget()</code></h1><h3>📍 When?</h3><ul><li><p>Parent widget rebuilds with <strong>new configuration</strong></p></li></ul><pre><code class="language-dart">@override
void didUpdateWidget(covariant MyWidget oldWidget) {
  super.didUpdateWidget(oldWidget);
}
</code></pre><h3>🔍 Used for</h3><p>✔ Comparing old and new widget values<br>✔ Updating state based on new inputs</p><h3>🧠 Example</h3><pre><code class="language-dart">if (oldWidget.userId != widget.userId) {
  fetchData();
}
</code></pre><hr><h1>6️⃣ <code inline="">setState()</code></h1><h3>📍 What it does</h3><pre><code class="language-dart">setState(() {
  counter++;
});
</code></pre><p>✔ Marks widget dirty<br>✔ Triggers <code inline="">build()</code><br>✔ Updates only affected subtree</p><p>❌ Does NOT rebuild entire app</p><hr><h1>7️⃣ <code inline="">deactivate()</code></h1><h3>📍 When?</h3><ul><li><p>Widget is <strong>temporarily removed</strong></p></li><li><p>May reinsert later</p></li></ul><pre><code class="language-dart">@override
void deactivate() {
  super.deactivate();
}
</code></pre><h3>🔍 Rare use cases</h3><ul><li><p>Cleanup temporary resources</p></li><li><p>Debugging</p></li></ul><p>⚠️ Widget may come back, so don’t dispose here</p><hr><h1>8️⃣ <code inline="">dispose()</code></h1><h3>📍 When?</h3><ul><li><p>Widget is <strong>permanently removed</strong></p></li></ul><pre><code class="language-dart">@override
void dispose() {
  controller.dispose();
  super.dispose();
}
</code></pre><h3>🔍 Used for</h3><p>✔ Dispose:</p><ul><li><p>Controllers</p></li><li><p>Streams</p></li><li><p>Focus nodes</p></li><li><p>Animation controllers</p></li></ul><p>❌ No <code inline="">setState()</code> allowed</p><hr><h1>🧠 StatelessWidget Lifecycle (Interview Trick)</h1><pre><code class="language-dart">build()
</code></pre><p>✔ No state<br>✔ Rebuilt when parent rebuilds</p><hr><h1>🔥 Common Interview Questions</h1><h3>❓ Why does Flutter separate Widget &amp; State?</h3><p>✔ Widget is immutable<br>✔ State is mutable<br>✔ Enables efficient rebuilds</p><hr><h3>❓ Why is <code inline="">build()</code> called multiple times?</h3><p>✔ UI is declarative<br>✔ Flutter redraws on state change</p><hr><h3>❓ Why should we call <code inline="">super.initState()</code> first?</h3><p>✔ Ensures proper framework initialization</p><hr><h3>❓ What happens if <code inline="">dispose()</code> is not called?</h3><p>✔ Memory leaks<br>✔ App performance issues</p><hr><h1>⚠️ Common Mistakes</h1><p>❌ Logic in <code inline="">build()</code><br>❌ Forgetting <code inline="">dispose()</code><br>❌ Using context incorrectly in <code inline="">initState()</code><br>❌ Calling <code inline="">setState()</code> after dispose</p><hr><h1>🎯 Interview One-Line Summary</h1><blockquote><p><strong>Flutter widget lifecycle defines how a StatefulWidget is created, updated, rebuilt, temporarily removed, and destroyed.</strong></p></blockquote><hr><p>If you want next, I can explain:</p><ul><li><p><strong>AppLifecycleState vs Widget lifecycle</strong></p></li><li><p><strong>Lifecycle with Provider / Bloc</strong></p></li><li><p><strong>Lifecycle diagram with real flow</strong></p></li></ul><p>Just tell me 👍</p></body></html>