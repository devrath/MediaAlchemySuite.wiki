### `Step-1` `-` `Connect the player with the session`
<div align ="center">
<img width="300" alt="overview" src="https://github.com/user-attachments/assets/26aaeb42-8b2d-403f-9a88-01609b844339">
</div>

* Here we prepare the `Exoplayer` instance
* Pass its instance to the `MediaSession` and create a session instance
* There is no need to handle the callbacks using the `connector` since it is taken care of by the library internally
```kotlin
// Prepare the player instance
player = Exoplayer.Builder(context).build()
// Prepare the media session
mediaSession = MediaSession.Builder(context,player).build()
```

### `Step-2` `-` `Connect MediaController in the UI into the MediaSession Service`

* In the `Activity` where we will display the `UI`, We need to establish the link to the `session` in the `onStart()` method.
```kotlin
val sessionToken = SessionToken(/* ... */ PlayerService.class::java)
mediaControllerFuture = MediaController.Builder(context, sessionToken).buildAsync()
```
