## Android
The background support works right out of the box, and it will keep playing even after the app is closed. If that is not the desired behavior and you only want to play when the app is open, you can disable it with the `stopWithApp` property in `updateOptions`:

```js
TrackPlayer.updateOptions({
    stopWithApp: true
});
```

## iOS
The background support requires you to activate the background capability in Xcode. Without activating it, the audio will only play when the app is in foreground.

![Xcode Background Capability](https://developer.apple.com/library/content/documentation/Audio/Conceptual/AudioSessionProgrammingGuide/Art/background_modes_2x.png)

## Windows
The background support requires you to add the background capability in the app manifest, as [documented by Microsoft](https://docs.microsoft.com/windows/uwp/audio-video-camera/background-audio#background-media-playback-manifest-capability)

```xml
<Capabilities>
    <uap3:Capability Name="backgroundMediaPlayback"/>
</Capabilities>
```