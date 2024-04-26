
* Using the `Jetpack-media3` we can provide a rich audio and video experience
* The `media-3` offers 
  * Simple Architecture.
  * Powerful Customization.
  * Optimization based on device capabilities.
* The optimizations are provided based on device fragmentation and compatibility scenarios are handled.

## `Playback Components`
<div align="center">

<img width="700" alt="overview" src="https://github.com/devrath/MediaAlchemySuite/assets/1456191/ee57325e-8f08-4cd4-a897-74be026853e5">

</div>

### `Media Controller`
* It is a class that is used to send commands from outside the app.
* Example is `other app` or the `system itself`.
* The commands are sent to the `underlying player` of the associated `media session`.
* `MediaController` class implements the `player` interface.
* When we call a method, The command gets sent to the associated `media-session`.
* Client apps like `google assistant`, use the `media-controller` to control the playback in the media session.

### `Media Browser`
* It allows the user to navigate through the media in the app and select which item to play.
* `MediaBrowser` implements both `Player` and the `MediaController` interfaces.
* Client app such as `AndroidAuto` implements `MediaBrowser`. 

### `Media Session`
![player2](https://github.com/devrath/MediaAlchemySuite/assets/1456191/a3ec92f5-cb1a-4a49-b049-2d27f3b0a135)
* Media session allows your `app` to interact with the `player` whether it's an audio or a video player.
* They advertise the media playback externally and receive commands from external sources.
* In the `media3` we need a `player` to execute commands and retrieve the current state.

### `Media Session Service`
* It holds the `Player` and the `PlayerSession` in a separate service to facilitate background playback.

### `Media Library Service`
* It is similar to `media session service` but instead it will hold the additional API's to serve your content library to media apps.

### `Media Session`

## `Primary Distinction`
* The primary distinction that separates `media3` from the rest of the APIs is that there is no longer the need for connectors between components.
* The media session class takes any class that implements the `player` interface.
* Both the `exo-player` and the `media-controller` implement the `interface`. This facilitates simpler interaction between the components.

## `The Media Player`
* Media player is a component of your app that allows the playback of media files.

![player drawio](https://github.com/devrath/MediaAlchemySuite/assets/1456191/3cc0043b-73bd-48fb-80c7-fa95c4196a70)

### `Player`
* It is an interface that defines the higher-level capabilities of a player.
* Capability includes the ability to `pause`, `play`, and `seek`.
* The `jetpack-media-3` provides a `player` interface. This defines the functionality of `play`, `pause`, `seek`, etc.
* It is implemented by several components like `MediaSession`, and `MedaiController`.
### `ExoPlayer`
* It is the default implementation of the `player` interface in `media3`.
* We know that a media player is an app-level component that allows the playback of audio and video files.
* It adds additional properties like support for `streaming protocols`, default `audio` and `video` renderers.
* It handles media buffering.














