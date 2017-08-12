## Installing
Install the module from NPM
```
npm install --save react-native-track-player
```

After installing it, you will need to link it.

## Automatic Link
Run the command below and the module will be automatically linked
```
react-native link
```

This is the easiest way to link, but if it doesn't work, follow the manual instructions below

## Manual Link
### Android

**android/app/build.gradle**
```diff
dependencies {
    ...
    compile "com.facebook.react:react-native:+"  // From node_modules
+   compile project(':react-native-track-player')
}
```

**android/settings.gradle**
```diff
...
include ':app'
+include ':react-native-track-player'
+project(':react-native-track-player').projectDir = new File(rootProject.projectDir, '../node_modules/react-native-track-player/android')
```

**android/app/src/main/java/** *your app's package* **/MainApplication.java**
```diff
// ...

+import guichaguri.trackplayer.TrackPlayer;

public class MainApplication extends Application implements ReactApplication {
    // ...

    @Override
    protected List<ReactPackage> getPackages() {
        return Arrays.<ReactPackage>asList(
+           new TrackPlayer(),
            new MainReactPackage()
        );
    }

    // ...
  }
```

## Building
### Android
To build your app on Android, you will need to make sure the Google Play Services SDK is installed.

Open the Android SDK Manager, go to the "Extras" section and install "Google Play services"

## Next
You can choose the build preferences for your app using `track-player.json`. See more [[here|build-preferences]].