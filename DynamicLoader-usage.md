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
