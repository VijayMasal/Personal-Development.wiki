<html><head></head><body><hr><h2>1️⃣ <strong>Why do we need Keys in Flutter?</strong></h2><p><strong>Answer:</strong><br>Keys help Flutter <strong>identify widgets uniquely</strong> during rebuilds so it can <strong>preserve the correct widget state</strong> when widgets are reordered, added, or removed.</p><p>Without keys, Flutter matches widgets <strong>by position</strong>. With keys, it matches them <strong>by identity</strong>.</p><hr><h2>2️⃣ <strong>What problem do Keys solve? Give a real example.</strong></h2><p><strong>Answer:</strong><br>When a list is reordered, Flutter may reuse the wrong widget and attach incorrect state.</p><p><strong>Example problem:</strong></p><pre><code class="language-dart">ListView(
  children: [
    TextField(),
    TextField(),
  ],
);
</code></pre><p>If reordered, the text values may jump between fields.</p><p><strong>Solution:</strong></p><pre><code class="language-dart">TextField(key: ValueKey('field1')),
TextField(key: ValueKey('field2')),
</code></pre><hr><h2>3️⃣ <strong>What happens if you don’t use Keys in a ListView?</strong></h2><p><strong>Answer:</strong><br>Flutter reuses widgets based on <strong>index position</strong>, which can cause:</p><ul><li><p>Incorrect UI state</p></li><li><p>Broken animations</p></li><li><p>Wrong data shown in items</p></li></ul><p>This is especially risky with <strong>StatefulWidgets</strong>.</p><hr><h2>4️⃣ <strong>Explain the types of Keys in Flutter.</strong></h2><p><strong>Answer:</strong></p><ul><li><p><code inline="">ValueKey</code> → Uses a value (most common)</p></li><li><p><code inline="">ObjectKey</code> → Uses object identity</p></li><li><p><code inline="">UniqueKey</code> → Always unique</p></li><li><p><code inline="">GlobalKey</code> → Unique across the app, allows state access</p></li></ul><hr><h2>5️⃣ <strong>What is the difference between ValueKey and ObjectKey?</strong></h2><p><strong>Answer:</strong></p>
ValueKey | ObjectKey
-- | --
Uses == on values | Uses object identity
Good for IDs | Good for model instances
Lightweight | Slightly heavier

<pre><code class="language-dart">ValueKey(user.id);
ObjectKey(user);
</code></pre><hr><h2>6️⃣ <strong>What is UniqueKey? When would you use it?</strong></h2><p><strong>Answer:</strong><br><code inline="">UniqueKey</code> generates a new key every time, forcing Flutter to <strong>destroy and recreate</strong> the widget.</p><p><strong>Use case:</strong></p><ul><li><p>Restarting animations</p></li><li><p>Resetting widget state intentionally</p></li></ul><p>❌ Not for preserving state.</p><hr><h2>7️⃣ <strong>What is GlobalKey? Why should it be used carefully?</strong></h2><p><strong>Answer:</strong><br><code inline="">GlobalKey</code> uniquely identifies a widget <strong>across the entire app</strong> and allows access to its state.</p><pre><code class="language-dart">GlobalKey&lt;FormState&gt; formKey = GlobalKey&lt;FormState&gt;();
</code></pre><p>⚠️ Downsides:</p><ul><li><p>Performance cost</p></li><li><p>Breaks widget tree optimizations</p></li><li><p>Should not be used in lists</p></li></ul><hr><h2>8️⃣ <strong>When would you prefer ValueKey over GlobalKey?</strong></h2><p><strong>Answer:</strong><br>Always prefer <code inline="">ValueKey</code> <strong>unless you explicitly need access to widget state</strong>.</p><p>ValueKeys:</p><ul><li><p>Are lightweight</p></li><li><p>Scale well in lists</p></li><li><p>Preserve state safely</p></li></ul><hr><h2>9️⃣ <strong>How do Keys affect Flutter’s widget tree diffing?</strong></h2><p><strong>Answer:</strong><br>During rebuilds:</p><ul><li><p>Without keys → Flutter compares widgets by <strong>runtimeType + position</strong></p></li><li><p>With keys → Flutter compares widgets by <strong>key + runtimeType</strong></p></li></ul><p>Keys allow Flutter to <strong>move widgets instead of recreating them</strong>.</p><hr><h2>🔟 <strong>Can two widgets have the same Key?</strong></h2><p><strong>Answer:</strong></p><ul><li><p><strong>Local keys</strong> → Must be unique among siblings</p></li><li><p><strong>GlobalKey</strong> → Must be unique across the entire app</p></li></ul><p>Duplicate keys cause runtime errors.</p><hr><h2>1️⃣1️⃣ <strong>Explain a common mistake with Keys.</strong></h2><p><strong>Answer:</strong><br>Using <code inline="">UniqueKey()</code> in a list:</p><pre><code class="language-dart">ListTile(key: UniqueKey());
</code></pre><p>This forces every item to rebuild on every frame, <strong>destroying performance and state</strong>.</p><hr><h2>1️⃣2️⃣ <strong>Which key would you use in animations like AnimatedSwitcher?</strong></h2><p><strong>Answer:</strong><br>Use <code inline="">ValueKey</code> to differentiate widgets:</p><pre><code class="language-dart">AnimatedSwitcher(
  child: Text(
    isDark ? "Dark" : "Light",
    key: ValueKey(isDark),
  ),
);
</code></pre></body></html>