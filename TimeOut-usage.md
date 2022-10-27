```kt
withSafeTimeout(5000L) {
  player.listen<EntityDamageByEntityEvent> { it.damager == player }.await()
}.onFailture { return }.getOrThrow().onSuccess { event ->
  event.entity.sendMessage("You've been hit by, you've been struck by a smooth criminal")
}

```
