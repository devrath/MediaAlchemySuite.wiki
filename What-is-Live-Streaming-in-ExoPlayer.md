
## 📼 `What is a Progressive Stream?`
* A progressive stream refers to a `video` or `audio` stream where the media is delivered as a continuous file from start to finish over HTTP. * It does not support adaptive bitrate and lacks a live window, unlike adaptive live streams.
* `Example`: A direct .mp4 file hosted on a server and played via `MediaItem.fromUri("https://example.com/video.mp4")` is a progressive stream.


## 🔑 Characteristics of Progressive Streams:

Feature | Description
-- | --
📁 Format | Typically MP4, MP3, or similar
🔁 Delivery | File is streamed sequentially (start to end)
🚫 No Adaptation | No bitrate/resolution switching
🧭 Seek | Can seek to any part that's already buffered (if server supports it)
🕓 Live Support | No support for dynamic live playback (no live window)
⚙️ Use Case | On-demand media or simple live feeds without adaptive playback


## 🎥 `What is Live Streaming in ExoPlayer?`
* Exoplayer supports adaptive live streaming like `HLS` and `DASH`, where the content is being produced in real-time.

## 🔁 `Understanding the Live Window`
* Live streams have a `live window`, A moving time window of available content.
* Think of it like a rolling video buffer.
* You'll be able to seek within this window only, not before it.
* The current time is near the "live edge" (the latest point in the stream).
* Live window is not present in `progressive streams`.

## 🆚 `Progressive vs Adaptive Streaming`

Feature | Progressive Streaming | Adaptive Streaming (e.g., HLS, DASH)
-- | -- | --
Bitrate Switching | ❌ Not supported | ✅ Supported (based on network)
Media Format | MP4, MP3 | HLS (.m3u8), DASH (.mpd)
Network Adaptability | ❌ No | ✅ Dynamic
Live Window Support | ❌ No live window | ✅ Yes
Latency Optimization | ❌ Static latency | ✅ Configurable via offset & speed
Best For | Simple VOD or basic streams | Live, low-latency, or adaptive VOD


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
