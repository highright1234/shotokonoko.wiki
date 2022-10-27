```kt
PluginMessageUtil.listen(MessageChannel("example:main")) {
  Bukkit.broadcast(text(readUTF()))
}

bytes {
  writeUTF("Hello, World!")
}
```