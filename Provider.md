# Flutter Provider 

## Overview
In Flutter, `Provider` is a **state management** solution that allows you to efficiently manage and propagate state changes across your application. It is built on top of InheritedWidget, and simplifies how widgets access and respond to changes in shared data.

***

## 🧠 What is State Management in Flutter?

State management is how you **store, manage, and update** data that might change over time (like a counter, user login state, theme mode, etc.) and make your UI react to those changes.

## 🧰 What is Provider?

`Provider` is:
- A **wrapper around InheritedWidget** to make it easier to access and listen to changes in state.
- A **dependency injection system**, letting widgets access objects without tight coupling.
- A way to **share and manage state** efficiently between widgets in a Flutter app.
- It was created by **Remi Rousselet** and is now a recommended package by the Flutter team.

***

## 🧩 How Does Provider Work?
 Provider works in three steps:

1.**Create the data/model** (usually a class that extends `ChangeNotifier`)
2.**Provide the model** to the widget tree using `ChangeNotifierProvider`
3.**Consume the model** in widgets using `Provider.of`, `Consumer`, or `context.watch()` / `context.read()`

***

## 📦 Installation

Add this to `pubspec.yaml`:

```yaml
dependencies:
  provider: ^6.1.5+1

```

Then run `flutter pub get`.

***

## ✅ Real-Time Example: Counter App with Provider

Let’s build a simple counter app using Provider.

### 1. Create a Model (Counter class)

```dart
import 'package:flutter/foundation.dart';

class Counter with ChangeNotifier {
  int _count = 0;

  int get count => _count;

  void increment() {
    _count++;
    notifyListeners(); // notifies widgets listening to this model
  }
}

```

***

### 2. Provide the Model in main.dart

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'counter.dart'; // Assuming Counter class is here
import 'home.dart'; // Your home screen

void main() {
  runApp(
    ChangeNotifierProvider(
      create: (_) => Counter(), // providing the model
      child: MyApp(),
    ),
  );
}

class MyApp extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      title: 'Provider Demo',
      home: HomeScreen(),
    );
  }
}

```

***

### 3. Consume the Provider in UI (home.dart)

```dart
import 'package:flutter/material.dart';
import 'package:provider/provider.dart';
import 'counter.dart';

class HomeScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    final counter = Provider.of<Counter>(context); // listen to changes

    return Scaffold(
      appBar: AppBar(title: Text('Provider Counter')),
      body: Center(
        child: Text(
          'Count: ${counter.count}',
          style: TextStyle(fontSize: 30),
        ),
      ),
      floatingActionButton: FloatingActionButton(
        onPressed: () {
          counter.increment(); // update state
        },
        child: Icon(Icons.add),
      ),
    );
  }
}

```

***

## 🔄 Alternatives to Provider

While Provider is great for many use cases, some alternatives include:

- Riverpod (by the same author, safer and more powerful)
- Bloc
- GetX
- MobX
- Redux

***


## 🏁 Summary

| Feature       | Description                                         |
| ------------- | --------------------------------------------------- |
| Purpose       | State management and dependency injection           |
| Key Class     | `ChangeNotifierProvider`, `Consumer`, `Provider.of` |
| Best Use Case | Medium complexity apps with shared state            |
| Pattern       | MVVM or similar                                     |



***

## 🔍 When to Use Provider?
Use `Provider` when:

- You need to share state between many widgets.
- You want to react to state changes and rebuild UI accordingly.
- You need a clean separation of logic and UI.