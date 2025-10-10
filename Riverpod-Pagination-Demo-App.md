# Riverpod Pagination Demo App — Detailed Documentation

## Overview
This demo app fetches posts from a fake online API [jsonplaceholder.typicode.com](https://jsonplaceholder.typicode.com/posts), showing them in a list with pagination (loading more items as the user scrolls). It uses Flutter Riverpod [flutter_riverpod package v3](https://pub.dev/packages/flutter_riverpod) for state management and async data handling.

You will learn how to:

- Model API data in Dart
- Create an API service to fetch paginated data
- Manage complex async state with Riverpod’s `AsyncNotifier`
- Implement pagination logic safely (avoid duplicate calls, track loading states)
- Build a UI that reacts to state changes and supports infinite scroll

***

### Step 1: Setup Flutter Project & Dependencies
1. Create a new Flutter project:

```bash
flutter create riverpod_pagination_demo
cd riverpod_pagination_demo

```
2. Open pubspec.yaml and add these dependencies:

```yaml
dependencies:
  flutter:
    sdk: flutter

  # The following adds the Cupertino Icons font to your application.
  # Use with the CupertinoIcons class for iOS style icons.
  cupertino_icons: ^1.0.8
  http: ^1.5.0
  flutter_riverpod: ^3.0.3
```

3. Run `flutter pub get` .

**Why:**

- `flutter_riverpod` is the recommended way to do state management in Flutter with provider-based reactive approach and great tooling.
- `http` lets us make HTTP requests.

***

### Step 2: Define Data Model

Create `lib/models/post.dart`:

```dart
class Post {
  final int userId;
  final int id;
  final String title;
  final String body;

  Post({
    required this.userId,
    required this.id,
    required this.title,
    required this.body,
  });
  
  factory Post.fromJson(Map<String, dynamic> json) {
    return Post(
      userId: json['userId'],
      id: json['id'],
      title: json['title'],
      body: json['body'],
    );
  }

  Map<String, dynamic> toJson() {
    return {
      'userId': userId,
      'id': id,
      'title': title,
      'body': body,
    };
  }
}
```

**Why:**

- We construct the URL with _start and _limit query parameters for pagination (JSONPlaceholder API supports this).
- We calculate start offset based on page and limit to fetch the correct slice of posts.
- We decode the JSON list and map each entry to a Post object.
- We throw an exception if the HTTP request fails to handle errors cleanly.


***

### Step 4: Define Pagination State

Create `lib/providers/paginated_post_provider.dart` and add:

```dart

/// State object for paginated posts
class PaginatedPostsState {
  final List<Post> posts;
  final bool hasNext;
  final bool isLoadingMore; // whether we are loading more (next page)
  final bool isInitialLoading; // whether the initial load is happening
  final String? error;

  PaginatedPostsState({
    required this.posts,
    required this.hasNext,
    required this.isLoadingMore,
    required this.isInitialLoading,
    this.error,
  });

  PaginatedPostsState copyWith({
    List<Post>? posts,
    bool? hasNext,
    bool? isLoadingMore,
    bool? isInitialLoading,
    String? error,
  }) {
    return PaginatedPostsState(
      posts: posts ?? this.posts,
      hasNext: hasNext ?? this.hasNext,
      isLoadingMore: isLoadingMore ?? this.isLoadingMore,
      isInitialLoading: isInitialLoading ?? this.isInitialLoading,
      error: error,
    );
  }

  factory PaginatedPostsState.initial() {
    return PaginatedPostsState(
      posts: [],
      hasNext: true,
      isLoadingMore: false,
      isInitialLoading: false,
      error: null,
    );
  }
}

```

**Why:**

- This state class tracks everything we need for pagination UI:
- `posts`: List of loaded posts so far.
- `hasNext`: Whether more posts are available from the API (controls if we should fetch more).
- `isLoadingMore`: Whether a "load next page" request is running (used for showing bottom loading spinners).
- `isInitialLoading`: Whether the initial page load is running (used for showing full screen loader).
- `error`: Holds error message, if any.
- `copyWith` lets us update some fields immutably without recreating everything manually.
- `initial` factory creates an empty default state.


***

### Step 5: Create Pagination Notifier Using Riverpod

In the same file: (`lib/providers/paginated_post_provider.dart`)

```dart
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:riverpod_demo/riverpod_demo.dart';


/// AsyncNotifier to handle paginated fetching
class PaginatedPostsNotifier extends AsyncNotifier<PaginatedPostsState> {
  static const int _limit = 10;
  int _page = 1;
  bool _isFetching = false;

  late final ApiService _api;

  @override
  Future<PaginatedPostsState> build() async {
    // This is called when the notifier is first created
    _api = ApiService();

    // Mark initial loading
    state = AsyncValue.data(
      PaginatedPostsState.initial().copyWith(isInitialLoading: true),
    );

    try {
      final posts = await _api.fetchPaginatedPosts(page: _page, limit: _limit);
      final hasMore = posts.length == _limit;
      _page++;

      return PaginatedPostsState(
        posts: posts,
        hasNext: hasMore,
        isLoadingMore: false,
        isInitialLoading: false,
        error: null,
      );
    } catch (e) {
      return PaginatedPostsState.initial().copyWith(error: e.toString());
    }
  }

  /// Fetch next page (append more)
  Future<void> fetchNext() async {
    final current = state.value;

    if (current == null) {
      // If there's no current data (maybe error or not built), rebuild initial state
      final newState = await build(); // Triggers initial fetch
      state = AsyncValue.data(newState);
      return;
    }

    if (_isFetching || !current.hasNext) {
      return; // Prevent duplicate loads or loading when there's no more data
    }

    _isFetching = true;

    // Indicate loading more (bottom loader)
    state = AsyncValue.data(current.copyWith(isLoadingMore: true, error: null));

    try {
      final more = await _api.fetchPaginatedPosts(page: _page, limit: _limit);

      final hasMore = more.length == _limit;
      _page++;

      final updatedList = [...current.posts, ...more];

      state = AsyncValue.data(
        current.copyWith(
          posts: updatedList,
          hasNext: hasMore,
          isLoadingMore: false,
        ),
      );
    } catch (e) {
      state = AsyncValue.data(
        current.copyWith(isLoadingMore: false, error: e.toString()),
      );
    }

    _isFetching = false;
  }


  /// Reset and reload from scratch
  Future<void> reset() async {
    _page = 1;
    state = AsyncValue.data(PaginatedPostsState.initial());
    final fresh = await build();
    state = AsyncValue.data(fresh);
  }
}

/// Provider exposing the notifier
final paginatedPostsProvider =
    AsyncNotifierProvider<PaginatedPostsNotifier, PaginatedPostsState>(
      PaginatedPostsNotifier.new,
    );
```

**Why:**

- `AsyncNotifier` from Riverpod helps manage async loading/error/data states in a unified way.
- `build()` is called once at the beginning to load the initial page.
- `_page` tracks which page to load next; _limit is fixed per API.
- `_isFetching` flag avoids duplicate concurrent fetches.
- `fetchNext()` loads more posts and appends them.
- `reset()` allows reloading from scratch (useful for pull-to-refresh or retry).
- All state updates are done immutably with copyWith inside AsyncValue.data wrapper, so UI reacts properly.

***

### Step 6: Build UI with Infinite Scroll
Create `lib/pages/post_page.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';

import 'package:riverpod_demo/riverpod_demo.dart';



class PostsPage extends ConsumerStatefulWidget {
  const PostsPage({super.key});

  @override
  ConsumerState<PostsPage> createState() => _PostsPageState();
}

class _PostsPageState extends ConsumerState<PostsPage> {
  final ScrollController _scrollController = ScrollController();

  @override
  void initState() {
    super.initState();

    // Trigger initial load
    ref.read(paginatedPostsProvider.notifier).build();

    _scrollController.addListener(() {
      final notifier = ref.read(paginatedPostsProvider.notifier);
      final asyncVal = ref.watch(paginatedPostsProvider);

      // Only fetch more when close to the bottom and not already loading
      if (_scrollController.position.pixels >=
              _scrollController.position.maxScrollExtent - 200 &&
          asyncVal.asData != null &&
          !asyncVal.value!.isLoadingMore) {
        notifier.fetchNext();
      }
    });
  }

  @override
  void dispose() {
    _scrollController.dispose();
    super.dispose();
  }

  @override
  Widget build(BuildContext context) {
    final asyncVal = ref.watch(paginatedPostsProvider);

    return Scaffold(
      appBar: AppBar(title: const Text('Paginated Posts (v3)')),
      body: asyncVal.when(
        data: (state) {
          final posts = state.posts;

          if (posts.isEmpty && state.error != null) {
            // initial load error
            return Center(child: Text('Error: ${state.error}'));
          }

          return ListView.builder(
            controller: _scrollController,
            itemCount: posts.length + 1,
            itemBuilder: (context, index) {
              if (index < posts.length) {
                final post = posts[index];
                return ListTile(
                  title: Text(post.title),
                  subtitle: Text(post.body),
                  leading: CircleAvatar(child: Text(post.id.toString())),
                );
              } else {
                // bottom widget
                if (state.isLoadingMore) {
                  return const Padding(
                    padding: EdgeInsets.all(16),
                    child: Center(child: CircularProgressIndicator()),
                  );
                } else if (!state.hasNext) {
                  return const Padding(
                    padding: EdgeInsets.all(16),
                    child: Center(child: Text('No more posts')),
                  );
                } else {
                  return const SizedBox.shrink();
                }
              }
            },
          );
        },
        loading: () {
          return const Center(child: CircularProgressIndicator());
        },
        error: (err, _) {
          return Center(child: Text('Error: $err'));
        },
      ),
    );
  }
}

```

**Why:**

- We watch `paginatedPostsProvider` to get current async state.
- Show a full screen loader on initial load, error message if loading failed.
- Show posts in a `ListView.builder` with an extra item at the bottom if more pages exist, to display the loading spinner when fetching more.
- Use a `ScrollController` listener to detect when user scrolls near the bottom (90%) and call `fetchNext()` to load the next page automatically.
- Keep UI reactive to Riverpod state changes so it rebuilds accordingly.

***

### Step 7: Setup App Entry Point

Update `lib/main.dart`:

```dart
import 'package:flutter/material.dart';
import 'package:flutter_riverpod/flutter_riverpod.dart';
import 'package:riverpod_demo/riverpod_demo.dart';

void main() {
  runApp(ProviderScope(child: const MyApp()));
}

class MyApp extends StatelessWidget {
  const MyApp({super.key});

  // This widget is the root of your application.
  @override
  Widget build(BuildContext context) {
    return MaterialApp(
      debugShowCheckedModeBanner: false,
      title: 'Flutter Demo',
      theme: ThemeData(
        colorScheme: ColorScheme.fromSeed(seedColor: Colors.deepPurple),
      ),
      home: PostsPage(),
    );
  }
}

```

**Why:**

- Wrap root widget with `ProviderScope` to enable Riverpod providers.
- Use `PostsScreen` as the home page to display paginated posts.


***

### Summary of Flow

- On app start, `PaginatedPostsNotifier.build()` runs, fetching page 1 posts and setting state.
- UI shows loading spinner until data arrives.
- Posts display in a list.
- Scrolling near bottom triggers `fetchNext()` which loads next page (page 2, then 3, etc.)
- Loading more spinner shows at list bottom while fetching.
- When API returns less than limit, `hasNext` is false — no more fetches.
- Errors during fetches update state and display messages.
- You can reset pagination (not wired in UI yet) for refreshing.


***

### Optional Enhancements

- **Pull-to-refresh:** Wrap list with `RefreshIndicator`, call notifier’s reset().
- **Retry button:** Show button when error state happens, call `reset()`.
- **Use `Freezed` package:** To generate immutable classes and reduce boilerplate.
- **Unit tests:** Test `PaginatedPostsNotifier` logic with mocked API.
- **Caching:** Persist loaded posts locally.