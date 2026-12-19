# Minutes RingRTC changelog

This file records only changes maintained by the Minutes fork. Signal's
upstream release history remains in `CHANGELOG.md`.

## [Unreleased]

- (add release notes)

## [2.77.0-minutes.1] - 2026-12-19

- Synchronize the Signal RingRTC baseline from 2.74.0 to 2.77.0 (WebRTC 8037h).
- Reach the audio tap through `CallManager::endpoint()`: upstream moved the
  peer connection factory out of the Electron `CallEndpoint`.
- Map the new upstream `ubuntu-24.04-4-cores` CI runner label to `ubuntu-24.04`.
- Keep the recording-tap constants out of the iOS FFI header and extract protoc
  with 7-Zip on Windows runners.

## [2.74.0-minutes.1] - 2026-11-22

- Synchronize the Signal RingRTC baseline from 2.71.0 to 2.74.0.
- Rebase the post-APM audio tap WebRTC patch onto WebRTC 8037b; the tap
  callbacks now live in the RingRTC-owned `audio_device_intf.h`.
- Build Windows native addons with Windows SDK 10.0.28000 on `windows-2022`
  as required by WebRTC 8037b.
- Publish prebuilds from `zmitko-uni/minutes-ringrtc`.

- (add release notes)

## [2.71.0-minutes.1] - 2026-10-11

- Synchronize the Signal RingRTC baseline from 2.70.2 to 2.71.0.

- (add release notes)

## [2.70.2-minutes.3] - 2026-08-20

- Rebuild WebRTC with production settings after running the post-APM audio tap
  test so published native addons match upstream release configuration.

## [2.70.2-minutes.2] - 2026-08-12

- Make release version tests independent of the live changelog contents and
  explicitly dispatch native addon builds after creating a release tag.

## [2.70.2-minutes.1] - 2026-08-12

- Synchronize the Signal RingRTC baseline from 2.69.7 to 2.70.2.

- Add automated stable-upstream detection, sync pull requests, release versioning,
  and a machine-verified fork patch manifest.
- Add Linux x64 to the checksum-pinned native addon release matrix.
- Keep optional recording-tap failures from blocking mute, leave, disconnect,
  or hangup actions.
- Remove the global audio-device mutex from the post-APM capture hot path and
  preserve buffered PCM across transient tap contention.
- Harden fork workflows by pinning privileged actions and avoiding direct shell
  interpolation of manual inputs.

## [2.69.7-minutes.3] - 2026-07-31

- Capture outgoing local audio after WebRTC audio processing so recordings match
  the signal sent to the remote participant.
- Keep the WebRTC processor modification in a separate, idempotent patch queue.
- Fix the processor's WebRTC GN dependencies.

## [2.69.7-minutes.2] - 2026-07-22

- Add a bounded outgoing screen-share video tap with explicit inactive events.
- Add Node and Rust tests for outgoing video tap lifecycle and frame formats.

## [2.69.7-minutes.1] - 2026-07-22

- Add versioned local-input and remote-playout PCM taps for recording.
- Preserve sample-offset gaps under contention instead of compressing time.
- Publish the `@minutes/ringrtc` compatibility package with checksum-pinned
  macOS ARM64 and Windows x64 native addons.
