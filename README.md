# Dragon Medical SpeechKit Android SDK

Android SpeechKit SDK package and documentation.
See the following pages for more information:

[Setting up Dragon Medical SpeechKit](https://learn.microsoft.com/en-us/industry/healthcare/speechkit/android-sdk/setup)

[Getting Started with Dragon Medical SpeechKit](https://learn.microsoft.com/en-us/industry/healthcare/speechkit/concepts/getting-started)

[Online documentation](https://learn.microsoft.com/en-us/industry/healthcare/speechkit/android-sdk/)

[End user documentation](https://learn.microsoft.com/en-us/industry/healthcare/speechkit/enduser/end-user-help)

[Samples repository](https://github.com/microsoftconnect/DMSK-Android-Samples)

[Release notes for 2026.4](https://learn.microsoft.com/en-us/industry/healthcare/speechkit/release-notes/android-2026.4)

[Changes since the last version](https://learn.microsoft.com/en-us/industry/healthcare/speechkit/release-notes/android-2026.4#new-in-version-20264)

Release 2026.4 (7.0 R1)

Version 7.0.16.1

## Maven Central

The SDK is available on [Maven Central](https://central.sonatype.com/artifact/com.microsoft/dragon-speechkit-android) as `com.microsoft:dragon-speechkit-android`.

Make sure `mavenCentral()` is listed in your repositories (`settings.gradle`):

```groovy
dependencyResolutionManagement {
    repositories {
        google()
        mavenCentral()
    }
}
```

Add the dependency to your app module's `build.gradle`:

```groovy
dependencies {
    implementation 'com.microsoft:dragon-speechkit-android:7.0.16.1'
}
```

Or with the Kotlin DSL (`build.gradle.kts`):

```kotlin
dependencies {
    implementation("com.microsoft:dragon-speechkit-android:7.0.16.1")
}
```

Transitive dependencies are resolved automatically from the published POM. The AAR is also available in this repository at `NuanceSpeechAnywhere/NuanceSpeechAnywhere.aar`.

## License

Use of this SDK is subject to the [Dragon Medical SpeechKit SDK Integration Terms](LICENSE.md).
