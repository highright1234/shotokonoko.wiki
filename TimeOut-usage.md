```kt
val timeOutData = withTimeOut(5000L) {
  player.sendMessage("timedOut")
}
player.listen<EntityDamageByEntityEvent> { it.damager == player }.await().onSuccess { event ->
  event.entity.sendMessage("You've been hit by, you've been struck by a smooth criminal")
}
timeOutData.complete()
```
you don't have to complete   
actually you can do this without shotokonoko   
but that isn't clean   