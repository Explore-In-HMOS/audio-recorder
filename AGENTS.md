# Audio Recorder For Smart Wearables

Smart wearable (HarmonyOS watch) voice recorder. A two-page `Swiper` holds the Recorder page (one button to start and stop, elapsed seconds) and the Recordings page (list of saved files with size and date, play/stop and delete). Audio is captured with `AudioCapturer` as raw 16 kHz mono 16-bit PCM, written straight to a `.wav` file whose 44-byte RIFF header is filled in on stop, and played back with `AVPlayer`. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single `@Entry` page with a `Swiper` of two views |
| SDK | HarmonyOS 6.1.1(24), target and compatible (`build-profile.json5`) |
| Kits | Audio Kit (`audio.AudioCapturer`, interrupt events), Media Kit (`media.AVPlayer`), Core File Kit (`fileIo`), Ability Kit (`abilityAccessCtrl`), Basic Services Kit |
| Permissions | `ohos.permission.MICROPHONE` (`when: inuse`), requested at runtime in `common/Permissions.ets` |
| Bundle name | `com.hmosdemos.wearable.audio_recorder` |
| Tested on | Huawei Watch 5 |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | Title, `Swiper`, owns the `RecordingStore` and the `items` list; refreshes when the Recordings page is shown or a file is saved or deleted |
| `entry/src/main/ets/view/RecordView.ets` | Start/stop button and timer, drives `RecorderEngine` |
| `entry/src/main/ets/view/RecordingsView.ets` | List, playback toggle, delete |
| `entry/src/main/ets/common/RecorderEngine.ets` | Capturer setup, `readData` to `fileIo.writeSync`, WAV header in `buildWavHeader` |
| `entry/src/main/ets/common/PlayerEngine.ets` | `AVPlayer` with `url = fd://<fd>`, state, time, interrupt and output device events |
| `entry/src/main/ets/common/RecordingStore.ets` | `filesDir/recordings/rec_<timestamp>.wav`: create path, list (newest first), delete |
| `entry/src/main/ets/common/Permissions.ets` | `requestMicPermission` |

## How recording works

- `start()` opens the file before the microphone, writes 44 placeholder bytes, then appends each `readData` buffer synchronously to keep frames in order.
- `stop()` releases the capturer, writes the real header at offset 0 and closes the file. Duration is computed from the byte count (32,000 bytes per second), not stored.
- The format constants (`SAMPLE_RATE`, `CHANNELS`, `BITS_PER_SAMPLE`) and `STREAM_INFO` must change together, or the header lies about the data.
- Creation time comes from the file name; keep the `rec_<ms>.wav` pattern.

## Build and run

1. Open the repository root in DevEco Studio 6.1 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default`.
4. Run on a physical watch; the emulator has no microphone. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Assign a new array to `items` after list changes; ArkUI compares by reference.
- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS".
- The first line of `README.md` is the catalog index note; keep it first.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
