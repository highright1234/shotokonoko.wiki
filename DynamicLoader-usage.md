
Actually, it is possible to do same with paper-plugin
but some of libraries(tap, kommand, shotokonoko) are not working on them.
if paperplugin is stable it will be removed

```kt
override fun onLoad() {
    DynamicLoader.load(
        listOf("jitpack" to "https://jitpack.io"),
        listOf("com.github.outstanding1301:donation-alert-api:1.0.0")
    )
}
```

if you wanna use this function   
you should add this flag   
`--add-opens java.base/java.net=ALL-UNNAMED`
