# Build Issues Troubleshooting Guide

If you're having issues building or running the Math Masters app, this guide will help you resolve common problems.

## 1. Navigation and ViewModel dependencies

If you see errors like "Unresolved reference 'navigation'" or "Unresolved reference 'viewModel'", make sure you have added the required dependencies:

1. First, make sure your `gradle/libs.versions.toml` includes these version definitions:
```toml
navigationCompose = "2.7.7"
lifecycleViewmodelCompose = "2.6.2"
```

2. And these library definitions:
```toml
androidx-navigation-compose = { group = "androidx.navigation", name = "navigation-compose", version.ref = "navigationCompose" }
androidx-lifecycle-viewmodel-compose = { group = "androidx.lifecycle", name = "lifecycle-viewmodel-compose", version.ref = "lifecycleViewmodelCompose" }
```

3. In your app's `build.gradle.kts`, add these dependencies:
```kotlin
// Navigation
implementation(libs.androidx.navigation.compose)
    
// ViewModel
implementation(libs.androidx.lifecycle.viewmodel.compose)
```

4. Sync your Gradle project after making these changes.

## 2. Sound File Issues

If you're using placeholder text files for sounds, the SoundHelper needs to be modified to avoid trying to create MediaPlayer instances:

1. Open `SoundHelper.kt`
2. Comment out or modify the MediaPlayer creation code
3. Replace actual sound playback with logging

## 3. Resource Naming Issues

Android resource file names must follow specific rules:
- Only lowercase letters (a-z)
- Numbers (0-9)
- Underscore (_)

If you have files with uppercase letters (like README.txt), rename them to follow this convention (readme.txt).

## 4. JDK Configuration Issues

If you see errors like "No Java compiler found" when running Gradle commands:

1. Make sure you have a JDK installed (JDK 11 or newer)
2. Configure Android Studio to use the correct JDK:
   - Go to File > Project Structure
   - Under SDK Location, set the JDK location
   - Click Apply and OK

3. Alternatively, open the project in Android Studio and let it handle the build

## 5. General Build Troubleshooting

1. Clean and rebuild the project
2. Invalidate caches and restart Android Studio
3. Check the build.gradle.kts files for syntax errors
4. Ensure all referenced drawables and strings exist

## Running the Project

For the best experience:
1. Open in Android Studio
2. Sync the project with Gradle files
3. Run on a physical device or emulator

If you're using placeholders for sound files, remember to replace them with actual sound files (.mp3, .wav, etc.) before final testing. 