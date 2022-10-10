```kt
private val coolDownAttribute = CoolDownAttribute<Player>(5000L)
fun on(event: PlayerInteractAtEntityEvent) {
  if (event.rightClicked.name != "NPC") return
  coolDownAttribute.withCoolDown(player) {
    player.sendMessage("${it}ms left")
  }
  ...
}
```

Yup