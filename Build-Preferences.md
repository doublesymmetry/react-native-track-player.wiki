You can change a few properties for building the module in your app, those properties can be set in a JSON file in the root folder of your app (the same folder where `index.android.js` and `node_modules` are stored). The file should be named `track-player.json`, and it should look like this:

```json
{
  "exoplayer": false,
  "cache": false,
  "dash": false,
  "hls": false,
  "smoothstreaming": false,
  "castApplicationId": null,
  "auto": false
}
```

#### `exoplayer` (Android Only)
Whether it will use of ExoPlayer instead of the native player. This option changes the app size.

ExoPlayer is much more stable than the native player, as the native player implementation changes from each Android version.

The only reason to use the native player is to reduce the application size.

#### `cache` (Android Only)
Whether caching support will be enabled. This option only changes the app size if ExoPlayer is not being used.

#### `dash` (Android Only)
Whether it will add support for DASH streams. This option changes the app size.

As DASH requires ExoPlayer, enabling this option will also enable ExoPlayer.

#### `hls` (Android Only)
Whether it will add support for HLS streams. This option changes the app size.

As HLS requires ExoPlayer, enabling this option will also enable ExoPlayer.

#### `smoothstreaming` (Android Only)
Whether it will add support for SmoothStreaming streams. This option changes the app size.

As SmoothStreaming requires ExoPlayer, enabling this option will also enable ExoPlayer.

#### `castApplicationId` (Android Only)
The receiver application ID. If you want to use the Default Media Receiver, leave this option `null` or don't specify it.

#### `auto` (Android Only)
Whether the Android Auto support will be enabled. This option does **not** change the app size.