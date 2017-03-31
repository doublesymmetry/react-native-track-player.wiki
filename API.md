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
TrackPlayer.createPlayer(function(id) {
    // The player is created. Feel free to store this ID
});
```

## Controlling the Player
![States](https://i.imgur.com/1gluokw.png)

### Loading a Media
Using the ID which was created for the player, you can load a remote or local media file.

```javascript
TrackPlayer.load(id, {
    url: 'http://example.com/media.mp3', // Load remote media
    url: require('./media.mp4'), // Load local media

    type: 'default', // ExoPlayer only [default, dash, hls, smoothstreaming] (Optional)
    useragent: 'ReactNative', // ExoPlayer only (Optional)
    
    // Set cache to "null" or "undefined" to disable it
    cache: {
        id: 'd268', // The unique ID for this media to be used for cache (Optional)
        maxFiles: 10, // The maximum amount of files (Optional)
        maxSize: 1024 // The maximum total size in megabytes (Optional)
    }
}, function() {
    // Loaded! It's now ready to play
});
```

### Player Information
After a media file has been loaded, you can get information about it.

```javascript
// State is one of STATE_NONE, STATE_PLAYING, STATE_PAUSED, STATE_STOPPED, STATE_BUFFERING
TrackPlayer.getState(id, (state) => { });

TrackPlayer.getPosition(id, (seconds) => { });
TrackPlayer.getBufferedPosition(id, (seconds) => { });
TrackPlayer.getDuration(id, (seconds) => { });
```

### Changing the State
After a media file has been loaded, you can change the state of the player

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
## Metadata and Background
If you're using the player in background, it's important to set the metadata for the notification/lockscreen.

In Android, not only it shows the metadata in a notification and in the lockscreen, but it also prevents the service from being killed and making all players stop.

### Setting Metadata
Information about the media of the main player

```javascript
TrackPlayer.setMetadata({
    title: 'maths',
    artist: 'deadmau5'
    album: 'Album Title Goes Here',
    genre: 'Electro house, complextro',
    date: '2012-02-17T08:00:00+00:00', // RFC 3339
    rating: 4.4, // Depends on the rating type. Set it to null for "unrated"
    duration: 0, // In seconds. Not needed when the main player has discovered it

    artwork: 'http://example.com/artwork.png', // Remote Artwork
    artwork: require('./artwork.jpg') // Local Artwork
});
```

### Main Player
This function sets the player which the metadata belongs to, it will be used to update the state, duration and position of the media controls

```javascript
TrackPlayer.setMain(id);
```

### Receiving Events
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

#### Event types
* `play`: When the play button is pressed
* `pause`: When the pause button is pressed
* `stop`: When the stop button is pressed
* `skipNext`: When the next button is pressed
* `skipPrevious`: When the previous button is pressed
* `seekTo`: When the position in the timeline is changed. Contains the `position` parameter in seconds
* `setRating`: When the user sets the rating. Contains the `rating` parameter which depends in the rating type
* `ended`: When the media finishes playing

The `play`, `pause`, `stop`, `skipNext`, `skipPrevious`, `seekTo` and `setRating` events are only fired by the main player and only when the capabilities allow them to.

#### Examples
```javascript
module.exports = async (data) {
    if(data.type == 'ended') {
        // Loads and plays the next track in the playlist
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

## Options
You can define the rating type, capabilities, etc.

Every parameter is optional, you don't have to set it.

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
    color: 0x2ecc71
});
```

### Rating Type
After you've set the rating type, the value that from the event and for the `setMetadata` also changes type:

* `RATING_HEART`: boolean, whether the it has a heart or not
* `RATING_THUMBS_UP_DOWN`: boolean, true for thumbs up, false for thumbs down
* `RATING_3_STARS`, `RATING_4_STARS`, `RATING_5_STARS`: number, the amount of stars
* `RATING_PERCENTAGE`: number, percentage from 0 to 100