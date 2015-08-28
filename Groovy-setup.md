1. Copy this code snippets to your `gradle.build`
```
buildscript {
    repositories {
        jcenter()
    }

    dependencies {
        classpath 'org.codehaus.groovy:gradle-groovy-android-plugin:0.3.6'
    }
}
```

`apply plugin: 'groovyx.grooid.groovy-android'`

`compile 'org.codehaus.groovy:groovy:2.4.3:grooid'`

2. Your job is done :)