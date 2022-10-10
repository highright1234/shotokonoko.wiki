
```kt
val event: EntityDamageEvent = listen<EntityDamageEvent> { it.entity is Player && it.entity.health == 20 }.await()
```
```kt
player.listen<PlayerDeathEvent>().onSuccess { event ->
  event.player.sendMessage("Congratulations!")
}.onFailure {
  ...
}
```
return value is Reuslt<T>
throwable is PlayerQuitException
```kt
events<PlayerJoinEvent>()
```
events return value is Flow   
so just see the usage of Flow 

