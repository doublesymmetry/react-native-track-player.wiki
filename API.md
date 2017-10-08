## Getting Started
First of all, you need to initialize the player.
```javascript
import TrackPlayer from 'react-native-track-player';

TrackPlayer.setupPlayer().then(() => {
    // The player is ready to be used
});
```
This usually takes less than a second. If the player is already initialized, the promise is resolved immediately.

## Controlling the Player

### Initializing a Track
Using the ID which was created for the player, you can add a media file from the network or from the app bundle.

First of all, you need to create a [Track Structure](https://github.com/react-native-kit/react-native-track-player/wiki/Documentation#track-structure) to provide all the information for the player

```javascript
var track = {
    id: 'unique track id',
    
    url: 'http://example.com/avaritia.mp3', // Load media from the network
    url: require('./avaritia.mp4'), // Load media from the app bundle

    title: 'Avaritia',
    artist: 'deadmau5',
    album: 'while(1<2)',
    genre: 'Progressive House, Electro House',
    date: '2014-05-20T07:00:00+00:00', // RFC 3339
    
    artwork: 'http://example.com/avaritia.png', // Load artwork from the network
    artwork: require('./avaritia.jpg'), // Load artwork from the app bundle
};
```
[Check the documentation](https://github.com/react-native-kit/react-native-track-player/wiki/Documentation#track-structure) for more information about the properties you can have in a track structure.

After creating it, you can [add](https://github.com/react-native-kit/react-native-track-player/wiki/Documentation#addtracks-insertbeforeid) it to the queue

```javascript
// Adding to the queue
// You can provide multiple items in one single call
TrackPlayer.add([track, track2]).then(function() {
    // The tracks were added
});
```

### Player Information
After a media file has been loaded, you can get information about it (such as retrieving the [state](https://github.com/react-native-kit/react-native-track-player/wiki/Documentation#state))

```javascript
// State is one of STATE_NONE, STATE_PLAYING, STATE_PAUSED, STATE_STOPPED, STATE_BUFFERING
let state = await TrackPlayer.getState();

let trackId = await TrackPlayer.getCurrentTrack();

// Position, buffered position and duration return values in seconds
let position = await TrackPlayer.getPosition();
let buffered = await TrackPlayer.getBufferedPosition();
let duration = await TrackPlayer.getDuration();
```

### Changing the State

```javascript
TrackPlayer.play();
TrackPlayer.pause();
TrackPlayer.stop();
TrackPlayer.reset();
```

### Changing position and volume

```javascript
// Seeks to a position in seconds. Can only be called after the player has been loaded
TrackPlayer.seekTo(12.5);

// The volume must be a number from 0 to 1.
TrackPlayer.setVolume(0.5);
```

### Controlling the queue
```javascript
// Skipping
TrackPlayer.skip(trackId);
TrackPlayer.skipToNext();
TrackPlayer.skipToPrevious();

// Removing from the queue
TrackPlayer.remove([trackId1, trackId2]);
```

## Receiving Events
![Handling Events](https://i.imgur.com/prE9ze6.png)

Events are sent directly to a event handler

```javascript
// This must be register in the same place that you've registered the main component (AppRegistry.registerComponent)
TrackPlayer.registerEventHandler(require('./player-handler.js'));
```

```javascript
// player-handler.js
module.exports = async (data) => {
    // Handles the player event
};
```

The data that you'll receive is an object with the event type (`type`) and other parameters based on the event.

For a list of event types, [check the documentation](https://github.com/react-native-kit/react-native-track-player/wiki/Documentation#events).

The media controls events are only fired by the main player and only when the capabilities allow them to.

#### Examples
```javascript
module.exports = async (data) {
    if(data.type == 'playback-state') {
        // Update the UI with the new state
    } else if(data.type == 'remote-play') {
        // The play button was pressed, we can forward this command to the player using
        //TrackPlayer.play();
    } else if(data.type == 'remote-seek') {
        // Again, we can forward this command to the player using
        //TrackPlayer.seekTo(data.position);
    }
    // ...
};
```

## Progress
Music apps usually need an automated way to update its progress, for that, we created a React Component that updates itself. You can build your own player bar on top of it:

```js
class MyPlayerBar extends TrackPlayer.ProgressComponent {

    render() {
        return (
            <View>
                <Text>{formatTime(this.state.position)}</Text>
                <ProgressBar
                    progress={this.getProgress()}
                    buffered={this.getBufferedProgress()}
                />
            </View>
        );
    }
    
}
```

You can find more information about the ProgressComponent in the [documentation](https://github.com/react-native-kit/react-native-track-player/wiki/Documentation#progresscomponent).

## Google Cast
You can easily enable support for Google Cast devices (Chromecast, Chromecast built-in, Google Home, etc) with just a few steps

### Button
First of all, you'll need to add a cast button. The button manages its visibility automatically, depending whether there are Google Cast devices available.

```javascript
import {CastButton} from 'react-native-track-player'

// ...
render() {
    return <CastButton />
}
```

That's basically it! The button will automatically handle everything for you: device selection, connection, change the player, move the queue, etc.

You can listen to [cast events](https://github.com/Guichaguri/react-native-track-player/wiki/Documentation#cast) which will provide information about device connections.

For more information about Google Cast (such as how to use a custom receiver application), read [[Cast Integration|cast-integration]].

## Options
You can define the rating type, capabilities, icons, etc.
Every parameter is optional, you don't have to set all of them.
You can also call this function multiple times, you don't need to specify all the options, just the ones you want to change.

It's recommended to set the options right before using any other function (other than `setupPlayer`)

For more information about the properties you can set, [check the documentation](https://github.com/react-native-kit/react-native-track-player/wiki/Documentation#updateoptionsdata).
```javascript
TrackPlayer.updateOptions({
    // One of RATING_HEART, RATING_THUMBS_UP_DOWN, RATING_3_STARS, RATING_4_STARS, RATING_5_STARS, RATING_PERCENTAGE
    ratingType: TrackPlayer.RATING_5_STARS,

    // The maximum height or width that the artwork can have. It will be resized when necessary. The lower the number is, the lower is the memory used
    maxArtworkSize: 800,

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