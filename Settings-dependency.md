### 사용법
build.gradle.kts
```kts
repositories {
    mavenCentral()
}

dependencies {
    compileOnly("io.github.highright1234:shotokonoko:VERSION")
}
```
plugin.yml
```yaml
libraries:
  - io.github.highright1234:shotokonoko:VERSION
```

Shotokonoko requires [MCCoroutine](https://github.com/Shynixn/MCCoroutine)   
Shotokonoko doesn't support [HeartbeatCoroutines](https://github.com/monun/heartbeat-coroutines)   
also it won't support that