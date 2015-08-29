```
    androidTestCompile 'org.codehaus.groovy:groovy:2.4.3:grooid'
    androidTestCompile('org.spockframework:spock-core:1.0-groovy-2.4') {
        exclude group: 'org.codehaus.groovy'
    }
```
