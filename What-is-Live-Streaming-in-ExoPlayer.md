## 🎥 `What is Live Streaming in ExoPlayer?`
* Exoplayer supports adaptive live streaming like `HLS` and `DASH`, where the content is being produced in real-time.

## 🔁 `Understanding the Live Window`
* Live streams have a `live window`, A moving time window of available content.
* Think of it like a rolling video buffer.
* You'll be able to seek within this window only, not before it.
* The current time is near the "live edge" (the latest point in the stream).
* Live window is not present in `progressive streams`.

## 💡 `In Simple Terms:`
* A Live Window is a sliding time range that contains the portion of a live stream that is available for playback.
* It moves forward in real time.
* You'll be able to seek within this window, but not before its start.

## 📺 `Example`
Suppose you're watching a news livestream that started at 10:00 AM:

Real Time | Live Window Start | Live Window End | What You Can Do
-- | -- | -- | --
10:05 AM | 10:00 AM | 10:05 AM | Can seek within this 5 min window
10:10 AM | 10:05 AM | 10:10 AM | Now window has moved forward
10:20 AM | 10:15 AM | 10:20 AM | You can't seek before 10:15 AM anymore

⛔ You cannot go back and watch the first 5 minutes anymore (unless it's DVR-enabled or recorded).

## 🧠 `Why Live Window?`
* Adaptive live streams (e.g., HLS, DASH) don’t retain the entire live event history.
* Only a sliding window (e.g., last 5 mins or 30 secs) is kept to minimize latency and save bandwidth.
* Your playback is somewhere in that window — ideally near the live edge (latest point).

## 📌 `Terms to Remember`

Term | Meaning
-- | --
Live Edge | The latest point in the stream (real-time end)
Live Offset | How far behind the live edge you're watching
Default Position | Where playback starts in the live window (usually near live edge)

## 🧭 `Visual Timeline`
```kotlin
Real-Time:              10:00 ------ 10:05 ------ 10:10 ------ 10:15 ------ 10:20
Live Window (at 10:20):                    [10:15 -------- 10:20]
You Can Seek:                             ^ Within this 5-minute range
```




## 📏 `Live Offset`
* This is the delay between the live edge (real-time) and the current playback position.

## 📺 `How to Detect and Monitor Live Playback`
You can use ExoPlayer’s APIs to monitor the live status:

| Property                                          | Description                                      |
| ------------------------------------------------- | ------------------------------------------------ |
| `player.isCurrentWindowLive`                      | Indicates if the current media item is a live stream. |
| `player.isCurrentWindowDynamic`                   | Checks if the stream is still being updated (i.e., not ended). |
| `player.getCurrentLiveOffset()`                   | Returns how far behind the real-time playback is (live offset). |
| `player.getDuration()`                            | Gets the duration of the current live window.    |
| `player.getCurrentPosition()`                     | Gets the current playback position within the live window. |
| `player.getCurrentMediaItem().liveConfiguration`  | Retrieves target live offset settings configured via the app. |
| `player.getCurrentTimeline()` → `Timeline.Window` | Accesses full live stream timing metadata including offsets, default position, etc. |

## ⏩ `Seeking in Live Streams`
* You can call the `player.seekTo(positionInMs)` — but only within the live window.
* To go to the live edge, use `player.seekToDefaultPosition()`.
