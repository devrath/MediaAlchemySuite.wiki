### `What we did in previous APIs`
* Earlier we had `MediaBrowserService`.
* It was used to expose `MediaSession` and `ContentLibrary`.

### `In the Media3 API`
<div align ="center">
<img width="150" height="300" alt="overview" src="https://github.com/user-attachments/assets/08b2ae51-4057-4725-9cb3-2879d8050ea2">
</div>

* We have the `MediaSession` Service, which exposes the `MediaSession` to other apps.
* We also have the `MediaLibrary` Service, which exposes the `ContentLibrary` to other apps.
* `MediaLibrary Service` extends from `MediaSession Service`.

#### `Controlling the playback of your apps from outside in media-3`
<div align ="center">
<img width="550" height="300" alt="overview" src="https://github.com/user-attachments/assets/26dd59b3-5ff4-4f54-a546-df4a58dafe50">
</div>


* By providing access to media session from your other apps or devices you can control the playback in `media-3-API`.
