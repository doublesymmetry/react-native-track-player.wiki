## Summary

* [Constants](#constants)
  * [State](#state)
  * [Rating](#rating)
  * [Capability](#capability)
* [Functions](#functions)
  * [Basics](#basics)
  * [Player](#player-functions)
  * [Remote](#remote-functions)
* [Events](#events)
  * [Media Controls](#media-controls)
  * [Player](#player)
  * [Remote](#remote)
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
#### `CAPABILITY_PAUSE`
Capability indicating the ability to pause
#### `CAPABILITY_STOP`
Capability indicating the ability to stop
#### `CAPABILITY_SEEK_TO`
Capability indicating the ability to seek to a position in the timeline
#### `CAPABILITY_SKIP_TO_NEXT`
Capability indicating the ability to skip to the next track
#### `CAPABILITY_SKIP_TO_PREVIOUS`
Capability indicating the ability to skip to the previous track
#### `CAPABILITY_SET_RATING`
Capability indicating the ability to set the rating value based on the rating type

## Functions
### Basics
#### `onReady(callback)`
Waits for the module to prepare and initialize

| Param     | Type       | Description          |
| --------- | ---------- | -------------------- |
| callback  | `function` | The callback which will be called when the module is ready |

#### `setOptions(data)`
Sets the configuration for the components

| Param     | Type       | Description          |
| --------- | ---------- | -------------------- |
| data      | `object`   | The data |
| data.ratingType | [Rating Constant](#rating) | The rating type |
| data.maxArtworkSize | `number` | The maximum width or height that the artwork must have |
| data.capabilities | `array` of [Capability Constants](#capability) | The media controls that will be enabled |
| data.icon | [Resource Object](#resource-object) | The notification icon |
| data.playIcon | [Resource Object](#resource-object) | The play icon |
| data.pauseIcon | [Resource Object](#resource-object) | The pause icon |
| data.stopIcon | [Resource Object](#resource-object) | The stop icon |
| data.previousIcon | [Resource Object](#resource-object) | The previous icon |
| data.nextIcon | [Resource Object](#resource-object) | The next icon |
| data.color | `number` | The notification color in ARGB hex |
| data.castAppId | `string` | Chromecast application id, set to null to use the default media receiver |

### Player Functions
#### `createPlayer()`
Creates a local player

**Returns:** `Promise<number>` The player ID

#### `setMain(id)`
Sets the main player. This player will be used to display information and will be the target of media buttons.
Setting the main player is only required for background mode.

| Param   | Type     | Description   |
| ------- | -------- | ------------- |
| id      | `number` | The player id |

#### `destroy(id)`
Destroys a player, cleaning up its components. After executing this function, you won't be able to use this player anymore.

| Param   | Type     | Description   |
| ------- | -------- | ------------- |
| id      | `number` | The player id |

#### `load(id, track)`
Loads a track as the current track.

**Returns:** `Promise`

| Param | Type     | Description   |
| ----- | -------- | ------------- |
| id    | `number` | The player id |
| track | [Track Structure](#track-structure) | The track that will be loaded |

#### `add(id, insertBeforeId, tracks)`
Adds an array of tracks to the queue.

**Returns:** `Promise`

| Param          | Type     | Description   |
| -------------- | -------- | ------------- |
| id             | `number` | The player id |
| insertBeforeId | `string` | The ID of the track that will be located immediately after the inserted tracks |
| tracks         | `array` of [Track Structures](#track-structure) | The tracks that will be added |

#### `remove(id, tracks)`
Removes an array of tracks from the queue

**Returns:** `Promise`

| Param  | Type     | Description   |
| ------ | -------- | ------------- |
| id     | `number` | The player id |
| tracks | `array` of track IDs | The tracks that will be removed |

#### `skip(id, track)`
Skips to a track in the queue

**Returns:** `Promise`

| Param  | Type     | Description   |
| ------ | -------- | ------------- |
| id     | `number` | The player id |
| track  | `string` | The track id  |

#### `skipToNext(id)`
Skips to the next track in the queue

**Returns:** `Promise`

| Param  | Type     | Description   |
| ------ | -------- | ------------- |
| id     | `number` | The player id |


#### `skipToPrevious(id)`
Skips to the previous track in the queue

**Returns:** `Promise`

| Param  | Type     | Description   |
| ------ | -------- | ------------- |
| id     | `number` | The player id |

#### `reset(id)`
Resets the player unloading the current track and clearing the queue.

| Param  | Type     | Description   |
| ------ | -------- | ------------- |
| id     | `number` | The player id |

#### `play(id)`
Plays or resumes the current track.

| Param  | Type     | Description   |
| ------ | -------- | ------------- |
| id     | `number` | The player id |

#### `pause(id)`
Pauses the current track.

| Param  | Type     | Description   |
| ------ | -------- | ------------- |
| id     | `number` | The player id |

#### `stop(id)`
Stops the current track.

| Param  | Type     | Description   |
| ------ | -------- | ------------- |
| id     | `number` | The player id |

#### `seekTo(id, seconds)`
Seeks to a specified time position

| Param   | Type     | Description   |
| ------- | -------- | ------------- |
| id      | `number` | The player id |
| seconds | `number` | The position in seconds |

#### `setVolume(id, volume)`
Sets the volume of the player

| Param  | Type     | Description   |
| ------ | -------- | ------------- |
| id     | `number` | The player id |
| volume | `number` | The volume in a range from 0 to 1 |

#### `getCurrentTrack(id, callback)`
Gets the current track of the player

| Param    | Type       | Description   |
| -------- | ---------- | ------------- |
| id       | `number`   | The player id |
| callback | `function(string)` | The callback that will receive the track ID |

#### `getDuration(id, callback)`
Gets the duration of the current track

| Param    | Type       | Description   |
| -------- | ---------- | ------------- |
| id       | `number`   | The player id |
| callback | `function(number)` | The callback that will receive the duration in seconds |


#### `getPosition(id, callback)`
Gets the position of the player

| Param    | Type       | Description   |
| -------- | ---------- | ------------- |
| id       | `number`   | The player id |
| callback | `function(number)` | The callback that will receive the position in seconds |

#### `getBufferedPosition(id, callback)`
Gets the buffered position of the player

| Param    | Type       | Description   |
| -------- | ---------- | ------------- |
| id       | `number`   | The player id |
| callback | `function(number)` | The callback that will receive the position in seconds |


#### `getState(id, callback)`
Gets the state of the player

| Param    | Type       | Description   |
| -------- | ---------- | ------------- |
| id       | `number`   | The player id |
| callback | `function(`[State Constant](#state)`)` | The callback that will receive the state |

### Remote Functions
#### `startScan(active)`
Starts scanning for remote devices. It can scan passively or actively, you should only scan actively when the device selection UI is open.

**Returns:** `Promise`

| Param  | Type      | Description   |
| ------ | --------- | ------------- |
| active | `boolean` | Whether it will actively scan for devices |

#### `stopScan()`
Stops scanning for remote devices

#### `connect(route)`
Connects to a device, creating a player to control it

**Returns:** `Promise<number>` The player ID

| Param | Type     | Description  |
| ----- | -------- | ------------ |
| route | `string` | The route id |

#### `copyQueue(fromId, toId, insertBeforeId)`
Copies the queue from one player to another one. Useful for switching between a remote player and a local one.

Be careful, player-dependent information from the track structure will be lost. If you don't want that to happen, add the tracks manually.

**Returns:** `Promise`

| Param          | Type     | Description   |
| -------------- | -------- | ------------- |
| fromId         | `number` | The player that will have its queue copied |
| toId           | `number` | The player that will have tracks added to its queue |
| insertBeforeId | `string` | The ID of the track that will be located immediately after the inserted tracks |

## Events
Parameters applied to every event:

| Param    | Type      | Description    |
| -------- | --------- | -------------- |
| type     | `string`  | The event type |
| player   | `number`  | The player id  |

### Media Controls
#### `play`
Fired when the user presses the play button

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
Fired when a sound needs all players to lower the volume for a short amount of time.
The original volume can be restored when `ducking` is false. You can also opt to pause the player instead of lowering its volume.

| Param   | Type      | Description   |
| ------- | --------- | ------------- |
| ducking | `boolean` | Whether players should lower their volume |

### Player
#### `player-state`
Fired when the state of a player changes

| Param | Type     | Description   |
| ----- | -------- | ------------- |
| state | [State Constant](#state) | The new state |

#### `player-loaded`
Fired when a track is loaded

#### `player-playing`
Fired when a player starts playing

#### `player-pause`
Fired when a player pauses

#### `player-stopped`
Fired when a player stops

#### `player-ended`
Fired when a track ends

#### `player-error`
Fired when an error occurs

| Param  | Type     | Description   |
| ------ | -------- | ------------- |
| error  | `string` | The error message |

### Remote
#### `device-added`
Fired when a device is found. It can be added to a list

| Param    | Type      | Description  |
| -------- | --------- | ------------ |
| id       | `string`  | The route id |
| deviceId | `string`  | The device id |
| model    | `string`  | The model name of the device |
| version  | `string`  | The version of the device |
| name     | `string`  | The display name of the device |
| ip       | `string`  | The ip of the device |
| port     | `number`  | The port of the device |
| audio    | `boolean` | Whether the device outputs audio |
| video    | `boolean` | Whether the device outputs video |

#### `device-removed`
Fired when a device can't be found anymore. It can be removed from a list

| Param    | Type      | Description  |
| -------- | --------- | ------------ |
| id       | `string`  | The route id |

#### `device-connected`
Fired when a device is connected

#### `device-disconnected`
Fired when a device is disconnected

## Objects
### Track Structure
The track structure is an object that can be used to add or load tracks into players.

#### Basics
Only the `id` and the `url` are required. If you want to set this player as the main one, `title` and `artist` are also required

| Param          | Type                        | Description  |
| -------------- | --------------------------- | ------------ |
| id             | `string`                    | The track id |
| url            | `string` or [Resource Object](#resource-object) | The media url |
| cache          | `object`                    | The cache object |
| cache.maxSize  | `number`                    | The maximum size in kilobytes |
| cache.maxFiles | `number`                    | The maximum amount of files |
| duration       | `number`                    | The duration in seconds |
| title          | `string`                    | The track title |
| artist         | `string`                    | The track artist |
| album          | `string`                    | The track album |
| description    | `string`                    | The track description |
| genre          | `string`                    | The track genre |
| date           | `string`                    | The track release date in [RFC 3339](https://www.ietf.org/rfc/rfc3339.txt) |
| rating         | Depends on the [rating type](#rating)  | The track rating |
| artwork        | `string` or [Resource Object](#resource-object) | The artwork url |

#### ExoPlayer only

| Param          | Type                        | Description  |
| -------------- | --------------------------- | ------------ |
| type      | `string` | Stream type. One of `dash`, `hls`, `smoothstreaming` or `default` |
| useragent | `string` | The user agent |

#### Chromecast only

| Param          | Type                        | Description  |
| -------------- | --------------------------- | ------------ |
| contentType | `string`  | Mime type of the media file |
| sendUrl     | `boolean` | Whether the player will send the URL or the ID to the device |
| customData  | `object`  | Custom data that can be sent to the device |

`sendUrl` and `customData` should only be used if you're using a custom receiver

### Resource Object
Resource objects are the result of `require` for files.

For more information about Resource Objects, read the [Images](https://facebook.github.io/react-native/docs/images.html) section of the React Native documentation