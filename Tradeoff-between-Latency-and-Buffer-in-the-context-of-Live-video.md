## `Why It’s a Tradeoff between Latency and Buffer in the context of Live video`
* More Buffer = Smooth Playback but Higher Latency
* Less Buffer = Low Latency but Higher Risk of Rebuffering


## 🎯 `Example in Live Streaming`
```kotlin
        Live Camera Capture Time: 10:00:00
                   │
                   ▼
            Streamer encodes video
                   │
                   ▼
       ┌──────────────────────────────┐
       │   Player Buffers 10 seconds  │  ← High buffer
       └──────────────────────────────┘
                   │
                   ▼
         Viewer sees video at 10:00:10  ← 10s latency
```
**Now reduce buffer:**
```kotlin
       ┌──────────────────────────────┐
       │   Player Buffers 2 seconds   │  ← Low buffer
       └──────────────────────────────┘
                   │
                   ▼
         Viewer sees video at 10:00:02  ← 2s latency
```

## `Latency vs Buffer`
```kotlin
    ┌──────────────┐         ┌──────────────┐
    │    Buffer    │         │   Latency    │
    └────┬─────────┘         └────┬─────────┘
         │                            │
         ▼                            ▼

 More Buffering                 Less Latency
 (Safe but Late)               (Fast but Risky)

         ▲                            ▲
         │                            │
    ┌────┴─────────┐         ┌────────┴─────┐
    │ Rebuffer Rare│         │ Rebuffer Risk│
    └──────────────┘         └──────────────┘
```

## `🧪 In ExoPlayer (Media3)`
* Buffer size affects startup time and resilience
* You can tune this using LoadControl or MediaItem.LiveConfiguration
```kotlin
    val mediaItem = MediaItem.Builder()
    .setUri("https://live.example.com/stream.m3u8")
    .setLiveConfiguration(
        MediaItem.LiveConfiguration.Builder()
            .setTargetOffsetMs(3000) // ~3 seconds behind live edge
            .build()
    )
    .build()
```

## `Summary`
Feature | More Buffer | Less Buffer
-- | -- | --
Latency | High (5–30s) | Low (1–3s)
Smoothness | Very smooth | May stutter
Use Case | VOD, casual live | Live events, sports
Tradeoff | Delayed viewing | Risk of rebuffering