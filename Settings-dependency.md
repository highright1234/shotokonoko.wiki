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