```kt
BungeeUtil.connect(player, BungeeServer("server1"))
BungeeUtil.getServers().await() // List<BungeeServer>
BungeeUtil.message(BungeePlayer("R2turnTrue"), "FALSE")
BungeeUtil.message(BungeePlayer("R2turnTrue"), text("FALSE").color(NamedTextColor.RED))
```
if you wanna use other functions   
just see [this](https://www.spigotmc.org/wiki/bukkit-bungee-plugin-messaging-channel/#what-is-a-plugin-message)   
all methods in BungeeUtil are named by wiki