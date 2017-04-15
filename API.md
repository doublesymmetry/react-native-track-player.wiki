## Getting Started
First of all, you need to wait for the API to become ready.
```javascript
import TrackPlayer from 'react-native-track-player';

TrackPlayer.onReady(function() {
    // The API is ready
});
```
This usually takes less than a second.

In Android, this is required to wait until the service is started. If it's already started, the callback is called immediately.

## Creating a Player
This function creates a player internally and gives you an ID to reference it in further calls.

```javascript
TrackPlayer.createPlayer().then(function(id) {
    // The player is created. Feel free to store this ID
});
// It does not reject the promise for local players yet.
```

## Controlling the Player
![States](https://i.imgur.com/1gluokw.png)

### Loading/Adding a Track
Using the ID which was created for the player, you can load/add a remote or local media file.

First of all, you need to create a [track structure](https://github.com/Guichaguri/react-native-track-player/wiki/Documentation#track) to provide all the information for the player

```javascript
var mediaInfo = {
    id: 'unique track id',
    url: 'http://example.com/avaritia.mp3', // Load remote media
    url: require('./avaritia.mp4'), // Load local media

    title: 'Avaritia',
    artist: 'deadmau5',
    album: 'while(1<2)',
    genre: 'Progressive House, Electro House',
    date: '2014-05-20T07:00:00+00:00', // RFC 3339
    artwork: 'http://example.com/avaritia.png', // Load remote artwork
    artwork: require('./avaritia.jpg'), // Load local artwork
    
    // Set cache to "null" or "undefined" to disable it
    cache: {
        maxFiles: 10, // The maximum amount of files
        maxSize: 1024 // The maximum total size in kilobytes
    }
};
```
[Check the documentation](https://github.com/Guichaguri/react-native-track-player/wiki/Documentation#track) for more information about the properties you can have in a track structure.

After creating it, you can either [load](https://github.com/Guichaguri/react-native-track-player/wiki/Documentation#loadid-track) it or [add](https://github.com/Guichaguri/react-native-track-player/wiki/Documentation#addid-insertbeforeid-tracks) it to the queue

```javascript
// Loading as the current track
TrackPlayer.load(id, mediaInfo).then(function() {
    // Loaded! It's now ready to play
}, function(err) {
    // An error ocurred while loading the track
});

// Adding to the queue
// You can provide multiple items in one single call
// You can also insert the items before another track
TrackPlayer.add(id, insertBeforeId, [mediaInfo, mediaInfo2]).then(function() {
    // The tracks were added
});
```

### Player Information
After a media file has been loaded, you can get information about it (such as retrieving the [state](https://github.com/Guichaguri/react-native-track-player/wiki/Documentation#state))

```javascript
// State is one of STATE_NONE, STATE_PLAYING, STATE_PAUSED, STATE_STOPPED, STATE_BUFFERING
TrackPlayer.getState(id, (state) => { });

TrackPlayer.getCurrentTrack(id, (trackId) => { });

TrackPlayer.getPosition(id, (seconds) => { });
TrackPlayer.getBufferedPosition(id, (seconds) => { });
TrackPlayer.getDuration(id, (seconds) => { });
```

### Changing the State

```javascript
TrackPlayer.play(id);
TrackPlayer.pause(id);
TrackPlayer.stop(id);
TrackPlayer.reset(id);
```

### Changing position and volume

```javascript
// Seeks to a position in seconds. Can only be called after the player has been loaded
TrackPlayer.seekTo(id, seconds);

// The volume must be a number from 0 to 1.
TrackPlayer.setVolume(id, volume);
```

### Controlling the queue
```javascript
// Skipping
TrackPlayer.skip(id, trackId);
TrackPlayer.skipToNext(id);
TrackPlayer.skipToPrevious(id);

// Removing from the queue
TrackPlayer.remove(id, [trackId1, trackId2]);
```

## Metadata and Background
If you're using the player in background, it's important to set the metadata for the notification/lockscreen.

In Android, not only it shows the metadata in a notification and in the lockscreen, but it also prevents the service from being killed and making all players stop.

### Main Player
This function sets the player which will be used to display information. It's required for background and media buttons.

```javascript
TrackPlayer.setMain(id);
```

## Receiving Events
![Handling Media Buttons](https://i.imgur.com/1Nqh8o6.png)

Events are sent directly to a headless task

```javascript
// This must be register in the same place that you've registered the main component (AppRegistry.registerComponent)
AppRegistry.registerHeadlessTask('TrackPlayer', () => require('./player-handler.js'));
```

```javascript
// player-handler.js
module.exports = async (data) => {
    // Handles the player event
};
```

The data that you'll receive is an object with the event type (`type`), the player that fired the event (`player`) and other parameters based on the event.

For a list of event types, [check the documentation](https://github.com/Guichaguri/react-native-track-player/wiki/Documentation#events).

The media controls events are only fired by the main player and only when the capabilities allow them to.

#### Examples
```javascript
module.exports = async (data) {
    if(data.type == 'player-state') {
        // Update the UI with the new state
    } else if(data.type == 'play') {
        // The play button was pressed, we can forward this command to the player using
        // TrackPlayer.play(data.player)
    } else if(data.type == 'seekTo') {
        // Again, we can forward this command to the player using
        // TrackPlayer.seekTo(data.player, data.position);
    }
    // ...
};
```

## Remote Devices
You can enable support for Chromecast and other remote devices.

### Scanning
First of all, you need to start scanning for devices. If you want to know whether there are devices available to show an icon, you should start scanning as soon as your app starts passively.
When the user opens the UI to choose a device, you should start scanning actively.

When you are done, you can just stop scanning.
```javascript
TrackPlayer.startScan(active);
TrackPlayer.stopScan();
```

After you have started scanning, you can listen to [remote events](https://github.com/Guichaguri/react-native-track-player/wiki/Documentation#remote) which will provide you with devices that you can store in a list.

### Connecting

After the user chooses the device to connect, you can connect to the device, pause the local player and start playing on the device.

```javascript
TrackPlayer.connect(routeId).then(function(id) {
    // The device is now connected and a player was created to control the device
}, function(err) {
    // An error occurred while connecting to the device
});
```

## Options
You can define the rating type, capabilities, icons, chromecast options, etc.
Every parameter is optional, you don't have to set all of them.

It's recommended to set the options right before using any other function (other than `onReady`)

For more information about the properties you can set, [check the documentation](https://github.com/Guichaguri/react-native-track-player/wiki/Documentation#setoptionsdata).
```javascript
TrackPlayer.setOptions({
    // One of RATING_HEART, RATING_THUMBS_UP_DOWN, RATING_3_STARS, RATING_4_STARS, RATING_5_STARS, RATING_PERCENTAGE
    ratingType: TrackPlayer.RATING_5_STARS,

    // The maximum height or width that the artwork must have. It will be resized when necessary.
    maxArtworkSize: 1500,

    // An array of media controls capabilities
    // Can contain CAPABILITY_PLAY, CAPABILITY_PAUSE, CAPABILITY_STOP, CAPABILITY_SEEK_TO,
    // CAPABILITY_SKIP_TO_NEXT, CAPABILITY_SKIP_TO_PREVIOUS, CAPABILITY_SET_RATING
    capabilities: [
        TrackPlayer.CAPABILITY_PLAY,
        TrackPlayer.CAPABILITY_PAUSE
    ],

    // Icons for the notification (if you don't like the default ones)
    playIcon: require('./play-icon.png'),
    pauseIcon: require('./pause-icon.png'),
    stopIcon: require('./stop-icon.png'),
    previousIcon: require('./previous-icon.png'),
    nextIcon: require('./next-icon.png'),
    icon: require('./notification-icon.png'), // The notification icon

    // Notification Color (Must be an ARGB Hexadecimal number)
    color: 0x2ecc71,
    
    // Chromecast application id
    // Set it to null to use the default media receiver
    castAppId: 'chromecast application id'
});
```