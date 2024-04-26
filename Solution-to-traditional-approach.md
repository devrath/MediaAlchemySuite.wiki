<div align="center">
<img width="700" alt="overview" src="https://github.com/devrath/MediaAlchemySuite/assets/1456191/47448b82-f5f4-451a-ace4-17eeb19654ad">
</div>

## Adding a Media Session
Connecting your player to a media session allows you 
  * To expose what you are currently playing.
  * Allows you to control your player from outside your app.

## What benefits of other integration this provides

_**Basically to control your playback from many different contexts**_

<div align="center">
<img width="500" alt="overview" src="https://github.com/devrath/MediaAlchemySuite/assets/1456191/0060afce-f8f2-4a7b-b674-34881dbf36ab">
</div>

* After `Android-11` your media will be reflected on the notification bar as `media control box`.
* It can display `metadata` and `playback controls` in the quick settings panel.
* Users can control their media using `wear-os using notification`, `voice-enabled commands using google assistant`, `etc`.
* Basically to control your playback from many different contexts.
 
## Challenge involved in interaction
There were a lot of libraries involved 

<div align="center">

| `androidx-media2` | `com.google.android.exoplayer` |
| ----------------- | ------------------------------ |
| `media2-player`   |   `media2-core`                |
| `media2-widget`   |   `media2-ui`                  |
| `media2-session`  |   `media2-mediasession`        |
| `media2-common`   |   `media2-common`              |
|                   |   `media2-dash`                |

</div>

* Observe there are 2-players, 2-widgets, `2-sessions`, `2-common` libraries.
* Lot of duplicated code.
* Each with limitations and advantages makes it difficult to know what to use when it comes to compatibility issues.


## Solution to Challenge involved in interaction

<div align="center">

| `androidx-media3` | 
| ----------------- |
| `media3-exoplayer`| 
| `media3-ui`       |
| `media3-session`  | 
| `media3-common`   |
| `media2-dash`     |

</div>

* As a result one cohesive block of libraries is provided to avoid confusion, compatibility, and a simpler approach.