# Stream, StreamBuilder & FutureBuilder in Flutter

In Flutter, **Stream**, **StreamBuilder**, and **FutureBuilder** are used to handle **asynchronous data** in the UI.  
They are **VERY common in interviews and real apps**.

This guide explains them **slowly, clearly, and with examples** 👇

---

## 1️⃣ What is a `Stream`?

A **Stream** is a sequence of asynchronous data events.

### Simple definition

> A `Future` gives **one value once**  
> A `Stream` gives **many values over time**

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
Stream<int> numberStream() async* {
  for (int i = 1; i <= 5; i++) {
    await Future.delayed(Duration(seconds: 1));
    yield i;
  }
}
