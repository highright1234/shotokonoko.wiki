```kt
val result: Result<Component> = ChatScanner(player, 5000L).await()
```
throwable types:
- PlayerQuitException
- TimeoutCancellationException