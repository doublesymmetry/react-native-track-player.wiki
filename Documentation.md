## Summary

* [Constants](#constants)
  * [State](#state)
  * [Rating](#rating)
  * [Capability](#capability)
  * [Cast State](#cast-state)
* [Functions](#functions)
  * [Basics](#basics)
  * [Player](#player-functions)
  * [Remote](#remote-functions)
* [Events](#events)
  * [Media Controls](#media-controls)
  * [Player](#player)
  * [Cast](#cast)
* [Objects](#objects)
  * [Track Structure](#track-structure)
  * [Resource Object](#resource-object)

## Constants
### State
#### `STATE_NONE`
State indicating that no media is currently loaded
#### `STATE_PLAYING`
State indicating that the player is currently playing
#### `STATE_PAUSED`
State indicating that the player is currently paused
#### `STATE_STOPPED`
State indicating that the player is currently stopped
#### `STATE_BUFFERING`
State indicating that the player is currently buffering

### Rating
#### `RATING_HEART`
Rating type indicating "with heart" or "without heart", its value is a `boolean`.
#### `RATING_THUMBS_UP_DOWN`
Rating type indicating "thumbs up" or "thumbs down", its value is a `boolean`.
#### `RATING_3_STARS`
Rating type indicating 0 to 3 stars, its value is a `number` of stars.
#### `RATING_4_STARS`
Rating type indicating 0 to 4 stars, its value is a `number` of stars.
#### `RATING_5_STARS`
Rating type indicating 0 to 5 stars, its value is a `number` of stars.
#### `RATING_PERCENTAGE`
Rating type indicating percentage, its value is a `number`.

### Capability
#### `CAPABILITY_PLAY`
Capability indicating the ability to play
#### `CAPABILITY_PLAY_FROM_ID`
Capability indicating the ability to play from a track id (Required for Android Auto)
#### `CAPABILITY_PLAY_FROM_SEARCH`
Capability indicating the ability to play from a text/voice search (Required for Android Auto)
#### `CAPABILITY_PAUSE`
Capability indicating the ability to pause
#### `CAPABILITY_STOP`
Capability indicating the ability to stop
#### `CAPABILITY_SEEK_TO`
Capability indicating the ability to seek to a position in the timeline
#### `CAPABILITY_SKIP`
Capability indicating the ability to skip to any song in the queue
#### `CAPABILITY_SKIP_TO_NEXT`
Capability indicating the ability to skip to the next track
#### `CAPABILITY_SKIP_TO_PREVIOUS`
Capability indicating the ability to skip to the previous track
#### `CAPABILITY_SET_RATING`
Capability indicating the ability to set the rating value based on the rating type

### Cast State
#### `CAST_NO_DEVICES_AVAILABLE`
State indicating that there are no cast devices found
#### `CAST_NOT_CONNECTED`
State indicating that there are devices, but it's not connect to any of them
#### `CAST_CONNECTING`
State indicating that a device connecting
#### `CAST_CONNECTED`
State indicating that a device is connected

## Functions
### Lifecycle Functions
#### `setupPlayer(options)`
Initializes the player with the specified options. If the player is already initialized, the promise will resolve instantly.

You should always call this function (even without any options set) before using the player to make sure everything is initialized

**Returns:** `Promise`

| Param   | Type     | Description   |
| ------- | -------- | ------------- |
| options | `object` | The options   |
| options.minBuffer | `number` | Minimum time in seconds that needs to be buffered |
| options.maxBuffer | `number` | Maximum time in seconds that needs to be buffered |
| options.playBuffer | `number` | Minimum time in seconds that needs to be buffered to start playing |
| options.maxCacheFiles | `number` | Maximum amount of files cached |
| options.maxCacheSize | `number` | Maximum cache size in kilobytes |

#### `destroy()`
Destroys the player, cleaning up its components. After executing this function, you won't be able to use the player anymore, unless you call `setupPlayer()` again.

In Android, this is not required when the player is stopped as it'll destroy itself after the app is closed.

### Player Functions
#### `updateOptions(data)`
Sets the configuration for the components

| Param     | Type       | Description          |
| --------- | ---------- | -------------------- |
| data      | `object`   | The data |
| data.ratingType | [Rating Constant](#rating) | The rating type |
| data.maxArtworkSize | `number` | The maximum width or height that the artwork must have |
| data.capabilities | `array` of [Capability Constants](#capability) | The media controls that will be enabled |
| data.compactCapabilities | `array` of [Capability Constants](#capability) | The buttons that it will show in the compact notification |
| data.icon | [Resource Object](#resource-object) | The notification icon |
| data.playIcon | [Resource Object](#resource-object) | The play icon |
| data.pauseIcon | [Resource Object](#resource-object) | The pause icon |
| data.stopIcon | [Resource Object](#resource-object) | The stop icon |
| data.previousIcon | [Resource Object](#resource-object) | The previous icon |
| data.nextIcon | [Resource Object](#resource-object) | The next icon |
| data.color | `number` | The notification color in ARGB hex |

#### `add(tracks, insertBeforeId)`
Adds an array of tracks to the queue.

**Returns:** `Promise`

| Param          | Type     | Description   |
| -------------- | -------- | ------------- |
| tracks         | `array` or a single [Track Structure](#track-structure) | The tracks that will be added |
| insertBeforeId | `string` | The ID of the track that will be located immediately after the inserted tracks. Set it to `null` to add it at the end of the queue |

#### `remove(tracks)`
Removes an array of tracks from the queue

**Returns:** `Promise`

| Param  | Type     | Description   |
| ------ | -------- | ------------- |
| tracks | `array` or a single track ID | The tracks that will be removed |

#### `skip(track)`
Skips to a track in the queue

**Returns:** `Promise`

| Param  | Type     | Description   |
| ------ | -------- | ------------- |
| track  | `string` | The track id  |

#### `skipToNext()`
Skips to the next track in the queue

**Returns:** `Promise`

#### `skipToPrevious()`
Skips to the previous track in the queue

**Returns:** `Promise`

#### `reset()`
Resets the player stopping the current track and clearing the queue.

#### `play()`
Plays or resumes the current track.

#### `pause()`
Pauses the current track.

#### `stop()`
Stops the current track.

#### `seekTo(seconds)`
Seeks to a specified time position

| Param   | Type     | Description             |
| ------- | -------- | ----------------------- |
| seconds | `number` | The position in seconds |

#### `setVolume(volume)`
Sets the volume of the player (a number between 0 and 1)

| Param  | Type     | Description                       |
| ------ | -------- | --------------------------------- |
| volume | `number` | The volume in a range from 0 to 1 |

#### `getTrack(id)`
Gets a track structure from the queue

**Returns:** `Promise<`[Track Structure](#track-structure)`>`

| Param    | Type       | Description   |
| -------- | ---------- | ------------- |
| id       | `string`   | The track ID  |

#### `getCurrentTrack()`
Gets the current track ID of the player

**Returns:** `Promise<string>`

#### `getVolume()`
Gets the current volume of the player (a number between 0 and 1)

**Returns:** `Promise<number>`

#### `getDuration()`
Gets the duration of the current track in seconds

**Returns:** `Promise<number>`

#### `getPosition()`
Gets the position of the player in seconds

**Returns:** `Promise<number>`

#### `getBufferedPosition()`
Gets the buffered position of the player in seconds

**Returns:** `Promise<number>`

#### `getState()`
Gets the state of the player

**Returns:** `Promise<`[State Constant](#state)`>`

#### `on(type, callback)`
Registers an event listener

| Param    | Type     | Description            |
| -------- | -------- | ---------------------- |
| type     | `string` | The event type         |
| callback | `function(object)` | The callback |

#### `off(type, callback)`
Removes an event listener

| Param    | Type     | Description            |
| -------- | -------- | ---------------------- |
| type     | `string` | The event type         |
| callback | `function(object)` | The callback |

## Events

### Media Controls
#### `load`
Fired when the user presses the load button

#### `play`
Fired when the user presses the play button

#### `playFromId`
Fired when the user selects a track from an external device. Required for Android Auto support.

| Param | Type     | Description   |
| ----- | -------- | ------------- |
| id    | `string` | The track id  |

#### `playFromSearch`
Fired when the user searches for a track (usually voice search). Required for Android Auto support.

Every parameter except `query` may or may not be provided.
In the case where `query` is empty, feel free to select any track to play.

| Param    | Type     | Description   |
| -------- | -------- | ------------- |
| query    | `string` | The search query |
| focus    | `string` | The focus of the search. One of `artist`, `album`, `playlist` or `genre` |
| title    | `string` | The track title |
| artist   | `string` | The track artist |
| album    | `string` | The track album |
| genre    | `string` | The track genre |
| playlist | `string` | The track playlist |

#### `pause`
Fired when the user presses the pause button

#### `stop`
Fired when the user presses the stop button

#### `skip`
Fired when the user skips to a track in the queue

| Param | Type     | Description   |
| ----- | -------- | ------------- |
| id    | `string` | The track id  |

#### `skipToNext`
Fired when the user presses the next track button

#### `skipToPrevious`
Fired when the user presses the previous track button

#### `seekTo`
Fired when the user changes the position of the timeline

| Param    | Type     | Description   |
| -------- | -------- | ------------- |
| position | `number` | The position in seconds |

#### `setRating`
Fired when the user changes the rating for the track

| Param  | Type     | Description   |
| ------ | -------- | ------------- |
| rating | Depends on the [rating type](#rating) | The rating that was set |

#### `duck`
Fired when the device needs the player to lower the volume for a short amount of time.
The original volume can be restored when `ducking` is false. You can also opt to pause the player instead of lowering its volume.

| Param   | Type      | Description   |
| ------- | --------- | ------------- |
| ducking | `boolean` | Whether the player should lower their volume |

### Player
#### `playback-state`
Fired when the state of the player changes

| Param | Type     | Description   |
| ----- | -------- | ------------- |
| state | [State Constant](#state) | The new state |

#### `playback-loaded`
Fired when a track is loaded

#### `playback-ended`
Fired when a track ends

#### `playback-error`
Fired when an error occurs

| Param  | Type     | Description   |
| ------ | -------- | ------------- |
| error  | `string` | The error message |

### Cast
#### `cast-state`
Fired when the state of the Google Cast integration changes

| Param | Type     | Description   |
| ----- | -------- | ------------- |
| state | [Cast State Constant](#cast-state) | The new state |

#### `cast-connecting`
Fired when a device is selected by the user and starts connecting

| Param    | Type      | Description  |
| -------- | --------- | ------------ |
| id       | `string`  | The device id |
| version  | `string`  | The device version |
| name     | `string`  | The friendly name of the device |
| model    | `string`  | The model name of the device |
| ip       | `string`  | The ip of the device |
| port     | `number`  | The port of the device |

#### `cast-connected`
Fired when the device is connected. At this point, the local playback stops and all player-related functions are sent directly to the cast application.

#### `cast-connection-failed`
Fired when the connection fails

| Param    | Type     | Description  |
| -------- | -------- | ------------ |
| code     | `number` | The status code |
| reason   | `string` | The reason why the connection failed |

#### `cast-disconnecting`
Fired when the connected device is disconnecting

#### `cast-disconnected`
Fired when the device is disconnected. At this point, all player-related functions will target the local playback.

## Objects
### Track Structure
The track structure is an object that can be used to add or load tracks into players.

Only the `id`, `url`, `title` and `artist` are required for basic playback

| Param          | Type                        | Description  |
| -------------- | --------------------------- | ------------ |
| id             | `string`                    | The track ID |
| url            | `string` or [Resource Object](#resource-object) | The media URL |
| type           | `string`                    | Stream type. One of `dash`, `hls`, `smoothstreaming` or `default` |
| contentType    | `string`                    | Mime type of the media file |
| duration       | `number`                    | The duration in seconds |
| title          | `string`                    | The track title |
| artist         | `string`                    | The track artist |
| album          | `string`                    | The track album |
| description    | `string`                    | The track description |
| genre          | `string`                    | The track genre |
| date           | `string`                    | The track release date in [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt) |
| rating         | Depends on the [rating type](#rating)  | The track rating |
| artwork        | `string` or [Resource Object](#resource-object) | The artwork url |
| sendUrl        | `boolean`                   | Whether the player will send the URL instead of the track ID to a cast device |
| customData     | `object`                    | Custom data that can be sent to a cast device |

`sendUrl` and `customData` should only be specified if you're using a custom receiver

### Resource Object
Resource objects are the result of `require` for files.

For more information about Resource Objects, read the [Images](https://facebook.github.io/react-native/docs/images.html) section of the React Native documentation