```kt
private val cooldownAttribute = CooldownAttribute<Player>(5000L)
fun on(event: PlayerInteractAtEntityEvent) {
  if (event.rightClicked.name != "NPC") return
  cooldownAttribute.withCooldown(player) {
    player.sendMessage("${it}ms left")
    return
  }
  ...
}
```

Yup