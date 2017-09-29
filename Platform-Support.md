## Audio Sources
| Feature | Android | iOS | Windows |
| ------- | ------- | --- | ------- |
| App bundle | ✓ | ✓ | ✓ |
| Network | ✓ | ✓ | ✓ |
| File System | ✗ | ✗ | ✗ |

## Stream Types
| Feature | Android | iOS | Windows |
| ------- | ------- | --- | ------- |
| HTTP streams | ✓ | ✓ | ✓ |
| DASH | ✓ | ✗ | ✓ |
| HLS | ✓ | ✗ | ✓ |
| SmoothStreaming | ✓ | ✗ | ✗ |

## Casting
| Feature | Android | iOS | Windows |
| ------- | ------- | --- | ------- |
| Default Media Receiver | ✓ | ✗ | ✗ |
| Custom/Styled Receiver | ✓ | ✗ | ✗ |
| Custom data in tracks | ✓ | ✗ | ✗ |

## Miscellaneous
| Feature | Android | iOS | Windows |
| ------- | ------- | --- | ------- |
| Media Controls | ✓ | ✓ | ✓ |
| Caching | ✓ | ✗ | ✗ |
| Google Cast | ✓ | ✗ | ✗ |
| Background Mode* | ✓ | ✓ | ✓ |

*: Check [[Background Support|background-support]] for more information

## Functions
| Function | Android | iOS | Windows |
| ------- | ------- | --- | ------- |
| `setupPlayer` | ✓ | ✓ | ✓ |
| `updateOptions` | ✓ | ✓ | ✓ |
| `play` | ✓ | ✓ | ✓ |
| `pause` | ✓ | ✓ | ✓ |
| `stop` | ✓ | ✓ | ✓ |
| `reset` | ✓ | ✓ | ✓ |
| `setVolume` | ✓ | ✓ | ✓ |
| `getVolume` | ✓ | ✓ | ✓ |
| `seekTo` | ✓ | ✓ | ✓ |
| `getPosition` | ✓ | ✓ | ✓ |
| `getBufferedPosition` | ✓ | ✓ | ✓ |
| `getDuration` | ✓ | ✓ | ✓ |
| `getState` | ✓ | ✓ | ✓ |
| `getCastState` | ✓ | ✗ | ✗ |
| `getCurrentTrack` | ✓ | ✓ | ✓ |
| `getTrack` | ✓ | ✓ | ✓ |
| `add` | ✓ | ✓ | ✓ |
| `remove` | ✓ | ✓ | ✓ |
| `skip` | ✓ | ✓ | ✓ |
| `skipToPrevious` | ✓ | ✓ | ✓ |
| `skipToNext` | ✓ | ✓ | ✓ |
| `destroy` | ✓ | ✓ | ✓ |

## Events
| Event | Android | iOS | Windows |
| ------- | ------- | --- | ------- |
| `remote-play` | ✓ | ✓ | ✓ |
| `remote-play-id` | ✓ | ✗ | ✗ |
| `remote-play-search` | ✓ | ✗ | ✗ |
| `remote-pause` | ✓ | ✓ | ✓ |
| `remote-stop` | ✓ | ✓ | ✓ |
| `remote-skip` | ✓ | ✗ | ✗ |
| `remote-next` | ✓ | ✓ | ✓ |
| `remote-previous` | ✓ | ✓ | ✓ |
| `remote-seek` | ✓ | ✗ | ✓ |
| `remote-set-rating` | ✓ | ✗ | ✗ |
| `remote-duck` | ✓ | ✗ | ✗ |
| `playback-state` | ✓ | ✓ | ✓ |
| `playback-track-changed` | ✓ | ✓ | ✓ |
| `playback-track-ended` | ✗ | ✓ | ✗ |
| `playback-queue-ended` | ✓ | ✓ | ✗ |
| `playback-progress` | ✗ | ✓ | ✗ |
| `playback-ended` | ✗ | ✓ | ✓ |
| `playback-error` | ✓ | ✓ | ✓ |
| `cast-state` | ✓ | ✗ | ✗ |
| `cast-connecting` | ✓ | ✗ | ✗ |
| `cast-connected` | ✓ | ✗ | ✗ |
| `cast-connection-failed` | ✓ | ✗ | ✗ |
| `cast-disconnecting` | ✓ | ✗ | ✗ |
| `cast-disconnected` | ✓ | ✗ | ✗ |