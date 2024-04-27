<div align="center">

| `Contents` |
| ---------- |
| [`Foreground Playback`](https://github.com/devrath/MediaAlchemySuite/wiki/Implementing-important-playback-use%E2%80%90cases-using-media%E2%80%903#foreground-playback) |
| [`Background Playback`](https://github.com/devrath/MediaAlchemySuite/wiki/Implementing-important-playback-use%E2%80%90cases-using-media%E2%80%903#background-playback) |

</div>

# `Foreground playback`

### `What is the objective`
<div align="center">
<img width="700" alt="overview" src="https://github.com/devrath/MediaAlchemySuite/assets/1456191/af39dc46-7005-4e02-9b73-a2a813bc3d76">
</div>

* Say your app simply plays the `video/audio` when your app is in the foreground, this is a good system.
* All the components like `player`, `media-session`, `UI` are contained within the activity.
* Here the media session facilitates the PIP Mode if involved by communicating from the player to the controls.

### `Problems with the previous API`

<div align="center">
<img width="700" alt="overview" src="https://github.com/devrath/MediaAlchemySuite/assets/1456191/f1f79321-b734-4709-a83a-28967742ed0e">
</div>

* Till now the `media session` could not communicate directly with the `player`.
* Instead there has to be a `connector` that translates the `commands` and `callbacks` between the `session` and the `player`.
* The `session` calls a command say `play-command` which is a call-to-interface method, This implementation is done in the connector which later passes the command to the player. Similarly, the player updates the state to `media-session`.
* This will lead to _**bugs**_ because many of the bugs come with connector integration between `sessions` and the `player`.

### `What changed in Media-3`

<div align="center">
<img width="700" alt="overview" src="https://github.com/devrath/MediaAlchemySuite/assets/1456191/70ccd74f-cabd-4c1d-9006-5738f0361efe">
</div>

* We use the `ExoPlayer` instead of `Player`
* Now by avoiding the need for a connector, the integration bugs were not possibly there.
* So the `UI` will take the `player` and the `Session` will also take the `player`. The `ExoPlayer` will implement the `player` interface.

# `Background playback`

### `What is the objective`
* This involves enabling the player to play even if the activity is not in the foreground.

### `Problems with the previous API`

<div align="center">
<img width="700" alt="overview" src="https://github.com/devrath/MediaAlchemySuite/assets/1456191/1bdd5d0f-2d6b-4376-a1eb-f82280459322">
</div>

* Here also observe we have two connectors
  * Between `Player` and `MediaSession`
  * Between `UI` and `MediaController`
* so communication between the components is more complicated since a lot of code is involved and might lead to bugs

### `What changed in Media-3`

<div align="center">
<img width="700" alt="overview" src="https://github.com/devrath/MediaAlchemySuite/assets/1456191/ead2ae21-3098-491c-9e58-0d8934f108c4">
</div>

* In this way we are passing the player in the `media session` and `media controller`
* This `player` is implemented in the `ExoPlayer` and the `UI`
