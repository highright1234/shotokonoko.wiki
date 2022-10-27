```kt
PluginMessageUtil.listen(MessageChannel("example:main")) {
  Bukkit.broadcast(text(readUTF()))
}

PluginMessageUtil.bytes {
  writeUTF("Hello, World!")
}
```