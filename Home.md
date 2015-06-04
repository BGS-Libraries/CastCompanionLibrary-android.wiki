Welcome to the CastCompanionLibrary-android wiki!

If you've made a change to the library and need to get those changes up to Artifactory, change the `version` in build.gradle:

```groovy
publishing {
    publications {
        ccl(MavenPublication) {
            groupId 'com.brightcove'
            artifactId 'ccl'
            version 'YOUR.NEW.VERISON.HERE'
            artifact("$buildDir/outputs/aar/BARC-CCL-JOB1-release.aar")
        }
    }
}
```