# S1 experimental.21

Update the add-on and integration together, then restart Home Assistant after the add-on is running.

| Component | Version |
| --- | --- |
| Add-on | 0.4.1-s1.experimental.21 |
| Bridge | 0.3.1-s1.experimental.21 |
| Home Assistant integration | 0.3.1-s1.experimental.21 |
| SDK | 0.2.1-s1.experimental.21 |

Settings whose first value arrives after startup now get their entities without an integration reload. If startup had temporarily disabled one of those entities, such as Privacy, Home Assistant may reload the integration once, about 30 seconds after it returns.

After a long outage, the bridge reuses known device models following automatic sign-in. Devices that are ready can refresh their light status and other state while the remaining models are prepared in the background. This passed offline tests. Recovery during a natural outage is still unverified.

- **`rtc_renewal_burst_pause`**. When three connection renewals in a row are accepted by the HomeBase but never completed, the bridge skips the next two attempts so the working connection is left alone for longer. On by default.
- **`rtc_outage_retry_cap`**. During an outage, waits at most 120 seconds between reconnect attempts, down from 300. It only has an effect when `rtc_state_refresh_ms` is on and below 300000, and waits are never shorter than that interval. Off by default.

Diagnostics report renewal pauses, connection signaling traffic, and whether the shorter outage retry cap is enabled.

## Known limits

Lens zoom restores the last displayed level. If zoom changed or the camera was power-cycled while Home Assistant was down, the restored display can be out of date. The camera does not provide a separate zoom read-back.

Occasionally a HomeBase stops answering new connections. It may recover on its own. Opening a live view in the Eufy app can also restore connectivity.

Playback remains silent. Some cameras combine both lenses in one live picture, and Home Assistant provides one live stream per camera. On the SoloCam E30 (T8171) paired with a T9000, Image Flip can move pan or tilt without reliably setting picture orientation.

## Rollback

Roll back the add-on and integration together to experimental.20, then restart Home Assistant. Lens zoom and View Mode remain available.

# S1 experimental.20

Update the add-on and integration together, then restart Home Assistant after the add-on is running.

| Component | Version |
| --- | --- |
| Add-on | 0.4.1-s1.experimental.20 |
| Bridge | 0.3.1-s1.experimental.20 |
| Home Assistant integration | 0.3.1-s1.experimental.20 |
| SDK | 0.2.1-s1.experimental.20 |

## Lens zoom

Home Assistant offers a **Lens zoom** select with **1x**, **2x**, and **3x** on supported cameras paired with a T9000 HomeBase S1. The T8425 floodlight camera select is enabled by default. The T8416 and T8170 selects start disabled. Enable them individually in Settings → Devices & services → Entities to try them. If the camera reports a privacy property, zoom commands require it to report that privacy mode is off.

Home Assistant keeps the last displayed level across bridge reconnects, outages, and Home Assistant restarts, including when it saves while the camera is unavailable. The select follows subsequent reports and acknowledged changes. The camera does not provide a separate zoom read-back.

## Camera controls, push thumbnails and settings

- Pan and tilt controls now require hardware evidence. Cameras that showed them based solely on their name lose those controls.
- The SDK accepts a v1 push thumbnail for a camera only when the header names that camera or its HomeBase. The bridge exposes diagnostic counts for those checks.
- The bridge checks whether a recordings settings path is a regular file before testing its link count. An irregular file is reported as invalid, while a hard-linked regular file is reported as linked.

## Rollback

Set **Lens zoom** to **1x**, or to the intended level, before rolling back if you want to leave the camera at that setting. Roll back the add-on and integration together to experimental.19, then restart Home Assistant. The camera may retain the last level applied. Home Assistant lists the Lens zoom entities as no longer provided. You can remove those entries under Settings → Devices & services → Entities. The View Mode selects from experimental.19 remain available.

## Known limits

Occasionally a HomeBase stops answering new connections. It may recover on its own. Opening a live view in the Eufy app can also restore connectivity.

Playback remains silent. Some cameras combine both lenses in one live picture, and Home Assistant provides one live stream per camera. On the SoloCam E30 (T8171) paired with a T9000, Image Flip can move pan or tilt without reliably setting picture orientation.

# S1 experimental.19

Update the add-on and integration together, then restart Home Assistant after the add-on is running.

| Component | Version |
| --- | --- |
| Add-on | 0.4.1-s1.experimental.19 |
| Bridge | 0.3.1-s1.experimental.19 |
| Home Assistant integration | 0.3.1-s1.experimental.19 |
| SDK | 0.2.1-s1.experimental.19 |

## Camera view modes

Home Assistant creates a visible, enabled **View Mode** select for these cameras paired with a T9000 HomeBase S1.

| Camera | Choices |
| --- | --- |
| T8425 | Single View or Dual View |
| T8416 | Single View or Dual View |
| T8214 | Stacked, PiP top-left, PiP top-right, PiP bottom-left or PiP bottom-right |

On the T8425, Dual View was observed as one 960×1080 picture with the wide view above the telephoto view. On the T8416, Dual View combines both lenses in one picture. The Eufy app may still show the previous mode after a change from Home Assistant. In one T8425 test, snapshots resumed about two and a half minutes after the change.

Before rolling back to .18, use Home Assistant to set **Single View** or restore the original PiP layout. The camera keeps the last mode set, even if the Eufy app shows a stale label. After rollback, Home Assistant lists the View Mode selects as no longer provided. You can delete them under Settings → Devices & services → Entities.

## Setup and recordings

- When the bridge falls back to its saved device list, it uses the live model if it is available. This keeps model-specific controls consistent between live and retained lists.
- Home Assistant retries setup if the bridge loses its session while loading device properties. The retry fetches the device list and properties again.
- If the first attempt to load quick responses fails, the integration retries about 30 seconds, 2 minutes, 5 minutes and 10 minutes after that failure. If all retries fail, it logs a warning. You can press **Refresh quick responses** to try again.
- The bridge already logged recordings refresh errors in .18. It now logs them at most once a minute, with one shared limit across the bridge.

## Diagnostics

The bridge has a loopback-only View Mode observation route for the supported cameras. It shows the current camera-reported mode, recent numeric observations and the reason when no mode is available. A separate local read requests fresh station information.

## Known limits

Playback is silent. Supported cameras can combine both lenses in a single live picture in Dual View, Stacked or picture-in-picture, depending on the model. This release provides one live stream per camera. Simultaneous changes in the Eufy app can race with a change in Home Assistant.

On a SoloCam E30 (T8171) behind a T9000, Image Flip can change pan or tilt without reliably setting picture orientation. Avoid using it to correct orientation.

# S1 experimental.18

Update the add-on and integration together, then restart Home Assistant after the add-on is running.

| Component | Version |
| --- | --- |
| Add-on | 0.4.1-s1.experimental.18 |
| Bridge | 0.3.1-s1.experimental.18 |
| Home Assistant integration | 0.3.1-s1.experimental.18 |
| SDK | 0.2.1-s1.experimental.18 |

## Devices and live view

- During a slow Eufy cloud refresh, the bridge can answer from the last complete device list after about eight seconds. The refresh continues in the background. A live check recorded 23 retained replies during a slowdown, with no unavailable entities among the 597 checked.
- T8426 floodlights gain a preset selector. Moving to saved positions 1–4 was verified live on a T8426 paired with a T9000.
- T9000 live view can recover pictures that arrive out of order. The H.264 transcode on bound T9000 routes preserves frame timing instead of padding with duplicate frames and defaults to a 2 Mbit/s bitrate cap. The Home Assistant add-on uses that default. Standalone bridge operators can change it with the `EUFY_T9000_LIVEVIEW_BITRATE` container environment variable.
- During setup, Home Assistant retries the whole integration after three bridge communication failures fetching device properties, or if a property request still has a communication failure on retry.
- Diagnostics add retained device-list counts, live-view timing and picture recovery counters, and late light-confirmation outcomes.

## Entity visibility on upgrade

The integration hides selected controls that the Eufy app omits for exact camera models paired with a T9000. That includes Image Flip for T8134, T8170 and T8214, and Recording Duration, Recording Interval, Working Mode and Auto Stop Recording for T8416, T8425 and T8426.

On an existing installation, the once-only audit hides eligible visible entries and leaves their enablement as it was. It leaves existing user hides and disables in place and preserves earlier audit decisions and releases. The audit deletes no entities.

On T9000 setups, newly registered entries that start hidden and disabled include the app-absent controls above, Recording Mode, Power Source, HomeBase alarm tone, Motion Light Mode, Motion Light Duration on T8425 and T8426, Sound Detection Type, and the Last event refresh button. The same default applies to Sound Detection and its sensitivity on reviewed paired models other than T8416, and to Solar Charging where the audit identifies no solar power.

To bring a control back, find it under Settings → Devices & services → Entities, include hidden or disabled entities in the filters, then make it visible and enable it if needed. An administrator can also run `eufy_sdk.release_audit_hides` for the integration entry to clear audit-owned hides and registration disables in bulk. Set `app_control_absences_only: true` to limit it to app-absent controls.

Rolling back to .17 keeps these visibility and enablement settings. Restore the backup or change them under Entities.

## Known limits

On a SoloCam E30 (T8171) behind a T9000, Image Flip can change the pan/tilt aim without reliably setting picture orientation. Avoid using it to correct orientation.

Playback is silent. Multi-lens cameras show one view. Simultaneous edits in the Eufy app can race shared-setting writes.

# S1 experimental.17

Update the add-on and integration together, then restart Home Assistant after the add-on is running.

On T8416 cameras paired with HomeBase S1, a Privacy switch replaces the read-only Privacy binary sensor. Update automations and dashboards that referenced `binary_sensor.<camera>_privacy` to use the new Privacy switch. Check the switch's entity ID in Home Assistant.

[Runtime release](https://github.com/genomez/ha-eufy-sdk-addon/releases/tag/s1-runtime-0.4.1.experimental.17) · [Integration release](https://github.com/genomez/ha-eufy-sdk/releases/tag/0.3.1-s1.experimental.17)

| Component | Version |
| --- | --- |
| Add-on | 0.4.1-s1.experimental.17 |
| Bridge | 0.3.1-s1.experimental.17 |
| Home Assistant integration | 0.3.1-s1.experimental.17 |
| SDK | 0.2.1-s1.experimental.17 |

## Privacy and state

- The S350 (T8416) on HomeBase S1 gains a writable Privacy switch. A fresh station read-back confirms the requested value, including a write that matches the current state. The integration reports when confirmation is unavailable.
- Bridge snapshots prioritize privacy, guard-mode, and floodlight evidence when they reach the 128-receipt limit. Invalid entries leave room for valid evidence.
- Floodlight switches use fresh device reports to reconcile state. Home Assistant excludes transient floodlight receipt attributes from the recorder.
- The T8214 doorbell spotlight switch is available through HomeBase S1. HomeBase battery health and estimated battery life appear when the station reports them.

## RTC and recordings

- When a replacement RTC connection fails, the SDK can retain the healthy session and retry renewal. Diagnostics retain bounded failed-connection history and link retries.
- The early RTC offer cutoff defaults to off. The overall connection deadline still applies. To opt in, standalone bridge users can set `EUFY_RTC_OFFER_WAIT_MS` and direct SDK users can set `rtc.offerWaitMs` to a positive integer in milliseconds. The cutoff stays off in the add-on.
- The standalone bridge now renews RTC sessions every 270 seconds by default when `BRIDGE_RTC_SESSION_REFRESH_MS` is unset. The add-on image already sets 270,000 ms and keeps that interval.
- Unchanged recording catalogs skip disk rewrites. Catalog pacing survives sidecar write failures.

## Known limits

On SoloCam E30 (T8171) behind a T9000, the write-only image-flip switch can change the pan/tilt aim without reliably setting picture orientation. Avoid using it to correct orientation.

Playback is silent. Multi-lens cameras show one view. Simultaneous edits in the Eufy app can race shared-setting writes.

# S1 experimental.14

Pair: add-on **0.4.1-s1.experimental.14**, integration/bridge **0.3.1-s1.experimental.14**, SDK **0.2.1-s1.experimental.14**.

## Fixed
- S350 (T8416) cameras no longer show a spotlight switch they don't have.
- A push connection that silently stops delivering events is now detected and reconnected.
- Camera settings are no longer overwritten by older values when a startup or refresh overlaps a change.
- Snapshot refreshes are no longer lost when they overlap; queued refreshes stop after a sign-in failure.

## Changed
- Floodlight brightness/spotlight controls that HomeBase S1 can't drive are hidden.
- Number settings use per-model ranges.
- Media → Eufy shows "Playback not yet supported for this camera", "No playable recordings yet" or "No recordings yet" instead of an empty camera folder.
- More playback diagnostics.

## Upgrade
Update the add-on and integration together, then restart Home Assistant after the add-on is running, so removed controls are cleaned up.

## Known limits
Playback is silent; multi-lens cameras show one view; a late update from a camera can still briefly show an old state.

# S1 experimental.13

Pair: add-on **0.4.1-s1.experimental.13**, integration/bridge **0.3.1-s1.experimental.13**, SDK **0.2.1-s1.experimental.13**.

## New

- Browse and play HomeBase S1 event recordings in Home Assistant **Media → Eufy**. Each camera has Today, Yesterday and dated folders, with thumbnail, time and clip length. Rows without usable playback authority are hidden.
- Quick-start playback (progressive HLS) is **on by default**: a clip starts showing while it is still being fetched. Short tests started in about **2–3 seconds**; busy requests can take longer.
- Recorded-event playback has been exercised on **T8425, T8426, T8170, T8171, T8134, T8214 and T8416**. This is seven model families tested in one household, not qualification of every unit, firmware or lens view.
- New add-on option **Extra playback camera models**: add model numbers (for example T8212) to try playback on cameras outside the tested seven. An untested model may fail with an error.
- New add-on option **Cameras to skip for recordings**: camera names (as shown in the Eufy app) that get no recording list, thumbnails or playback.
- Recording times and day folders use **Home Assistant's time zone**.
- Changing any add-on option requires an **add-on restart**.
- Advanced controls can adjust future playback policy, model eligibility and background paging using `progressive.json`, `playback-models.json` and `background-paging.json`. A valid model file replaces the startup model list, including option-provided extras. Live pacing control through `recordings.set_pacing` includes background catalog interval and station query count. These controls are distinct from saved add-on options; in-memory pacing resets on restart.
- Diagnostics add bounded playback-job history, time to playable, conversion/end reasons and connection-establishment evidence.

## Fixed

- Preserve actual frame timing when clips contain pauses or low/variable frame cadence. This addresses shortened/failed floodlight playback and complete low-cadence T8134 clips being rejected. Motion can still look choppy when the camera recorded few frames.
- Correct the HLS media type handed to Home Assistant's browser player, which previously produced an unsupported-media error.
- Send whole-number retry delays and accept the effective station query window. This fixes the fractional `retryAfterMs` validation error that appeared as **Recordings unavailable**, including the diagnostic `number:53` failure.
- Improve playback completion, cancellation, EOF handling and station recovery so trailing media, late fragments and refresh traffic do not incorrectly mark a clip complete or interfere with the next operation.
- Retain a trustworthy paging checkpoint after invalid replies; improve transient catalog/thumbnail retries and cached-cover refresh handling.
- Persist renewed account-key state and coordinate refresh retries with session renewal. These are recovery improvements, not a claim that all connection timeouts are solved.

## Changed

- Background catalog refresh defaults to **60 seconds** and asks for **50 rows** per station query. Busy periods can defer it. Overflow paging can recover additional same-day events, stopping at previously known events or a bounded runaway guard.
- Up to **100 clips on a visible page** can be eligible for thumbnail requests. This does not promise 100 immediate downloads; queuing, caching and station availability still apply.
- Catalog admission can occur every 60 seconds; redundant post-thumbnail metadata waits were removed while cover spacing remains protected.
- Home Assistant retries the local bridge connection with at most a **five-second backoff sleep**. Connection attempts retain their own timeout.
- Optional floodlight-safety phone notices keep retrying while pending, with a **ten-minute final retry interval**, instead of stopping after five failures. Successful service handoff is not proof of phone delivery.
- Debug/event logging can be changed live through the bridge. Selected diagnostic logging/experiment ceilings were removed while validation, expiry and operation accounting remain.

## Known limitations

- Experimental; tested mainly in one household. Recordings require exactly one HomeBase S1 (T9000).
- Playback is silent (no audio).
- The recording list covers recent events; older history may be missing.
- Live view takes priority; a clip may wait or fail while the HomeBase is busy or reconnecting.
- Multi-lens cameras: only one view is guaranteed.
- Models outside the seven tested ones may not play. Add yours under "Extra playback camera models" and report the result.
- Changing floodlight brightness or spotlight settings from Home Assistant currently fails ("command_unsupported").
- One outside tester saw connection failures on experimental.12 that later cleared on their own; the cause is unknown.

Tip: pan-tilt floodlight cameras with Auto-Calibration on turn their light on during the calibration sweep; Home Assistant shows this as the light turning ON.

## Upgrade order

**Install integration 0.3.1-s1.experimental.13 or a later explicitly compatible version, and restart Home Assistant, before starting/upgrading to add-on 0.4.1-s1.experimental.13.** Older integration code rejects the new capability that advertises up to 100 eligible thumbnails and query windows other than 20.

Back up the previous integration and add-on first. Verify the ZIP against its supplied `.sha256`, retain the previous paired versions for rollback, and keep only one bridge using the account. Changing add-on options needs an add-on restart; replacing integration code needs a Home Assistant restart. Do not assume existing runtime files or in-memory overrides become public add-on defaults.

## Historical documentation through experimental.12

# S1 experimental.12

Update the add-on and integration together: add-on `0.4.1-s1.experimental.12`, integration and bridge `0.3.1-s1.experimental.12`, SDK `0.2.1-s1.experimental.12`.

- Push-store save failures are caught and reported through push-connection diagnostics (#539).
- Session and FCM files use an owner-only temporary file and atomic rename where the filesystem permits (#540). On restricted directories or single-file mounts, the existing in-place fallback is non-atomic and retains existing file permissions.
- Stored snapshots recover after a successful re-login, including when an older in-flight download fails afterwards (#545).
- Optional HomeBase S1 storage telemetry also supports firmware 4.4.1.4; it remains off by default.
- After an acknowledged light command, Home Assistant holds the requested display value for up to 45 seconds. A matching boolean report releases it early. The acknowledgement does not confirm the physical light state.
- A registry identity conflict invalidates the affected child-camera status to unknown.
- HomeBase firmware metadata updates from newly received inventory without a Home Assistant restart. A new Firmware version sensor exposes the received version.
- Dated experimental.11 and experimental.12 modification notices are retained, including the restored integration notice.

Defaults are unchanged. Live view and optional floodlight safety remain off by default. Keep battery-camera preload off. Verify the integration ZIP checksum and restart Home Assistant after replacing the integration. Changing live-view opt-in requires an add-on restart. Command keepalive remains 29000 ms.

Known live-view stalls, unexplained floodlight ON events and brightness/spotlight formatting issues remain unresolved. This is an experimental fork.

Runtime and corresponding source: https://github.com/genomez/ha-eufy-sdk-addon/releases/tag/s1-runtime-0.4.1.experimental.12

Integration ZIP and checksum: https://github.com/genomez/ha-eufy-sdk/releases/tag/0.3.1-s1.experimental.12

Publication availability is pending. The accepted image is delivered without rebuilding. Earlier release records below are historical.

Modified for genomez experimental.11, 2026-10-31

Modified for genomez experimental.12, 2026-11-02

## Historical documentation before experimental.12 publication

Modified for genomez experimental.12, 2026-11-02

Current local candidate: experimental.12 (2026-11-02). Unpublished; no installation or device acceptance. Earlier release references below are historical.

# S1 experimental.12 — Change log

Home Assistant add-on containing the paired bridge and SDK runtime. Update the add-on and integration together.

Pair add-on `0.4.1-s1.experimental.12`, integration/bridge `0.3.1-s1.experimental.12` and SDK `0.2.1-s1.experimental.12`.

Use matching release versions and retain your existing configuration unless deliberately changing an option.

## Changes

- Diagnostics keep bounded failure-only command and property-write history, so failures remain visible when later commands succeed. The SDK error history is limited to 32 entries.
- Event thumbnail decoding supports the V2 encrypted-chroma variant. Alarm pushes that explicitly report an app stop are labelled stopped rather than triggered.
- Unsupported RTSP stream publish controls are hidden for cameras behind HomeBase S1. RTSP URLs and the existing recording/authentication settings retain their existing support rules.
- Streaming-quality sensors behind HomeBase S1 appear only when the camera has reported the corresponding quality parameter. The separate video-quality select is unchanged.
- After updating both components and restarting Home Assistant, 15 existing RTSP stream switches and 15 existing streaming-quality sensors on the affected installation are expected to become unavailable. Their retained entity entries can be removed in Home Assistant. Streaming-quality sensors with reported support remain available.
- Camera-health diagnostics show the last suppressed signal-strength reading, its reason and source. This diagnostic does not change the published signal strength or prove the current radio state.
- More cameras now show Online/Offline status from HomeBase S1 (T9000). Offline/recovery testing covers T8425, T8426, T8416, T8214, T8134 and T8170; T8171 has not yet been offline-tested.
- Camera status holds until the HomeBase reports a change.
- After a HomeBase reconnect, cameras show unknown until the next routine status update, about 10 minutes by default plus polling and sweep time. Failed or disabled polling or missing reports can leave status unknown longer.
- A camera marked offline never holds back light OFF commands or retries. Existing transport and safety checks still apply. Upgrade the add-on and integration together.

## Defaults and use

Defaults are unchanged. Live view is off by default; only boolean `webrtc_relay: true` enables it. Changing that option requires an add-on restart. Command keepalive remains 29000 ms. Integration `light_correction_enabled` remains off. With safety off, OFF-stuck incident reporting is inactive and its four attributes are absent. No new option or default was added. Keep battery-camera preload off.

## Known issues

- T8113-Z firmware 3.3.8 can show a picture then black.
- Some live-view sessions need another open or wait for the hub offer.
- Unexplained floodlight ON events and brightness/spotlight command formatting remain unresolved. This update does not claim to fix these issues. Passive diagnostics do not establish physical state.

## Releases, source and notices

Runtime and corresponding source: https://github.com/genomez/ha-eufy-sdk-addon/releases/tag/s1-runtime-0.4.1.experimental.11

Integration release and ZIP checksum: https://github.com/genomez/ha-eufy-sdk/releases/tag/0.3.1-s1.experimental.11

Image manifest: `sha256:28cc3774423aae12a7a328c0d39c66c317f8c5232466073c356076d1bbd50471`.

See LICENSE and source headers for applicable license and author notices. Runtime/source archives retain their original notices and corresponding-source links.

Full SDK corresponding source: https://github.com/genomez/ha-eufy-sdk-addon/releases/download/s1-runtime-0.4.1.experimental.11/eufy-sdk-0.2.1-s1.experimental.11-source.tar.gz; SHA-256 `d49311318a9522d7cdc6ebb0bddaeaa12bd7d8df383688b414ed294c2b03d465`, 1619648 bytes. The npm package is separate. In-image source records retain their historical build-time values.

## Historical experimental.9 / experimental.10 documentation

# S1 experimental.9 — Change log

Home Assistant add-on containing the paired bridge and SDK runtime. Update the add-on and integration together.

Pair add-on `0.4.1-s1.experimental.9`, integration/bridge `0.3.1-s1.experimental.9` and SDK `0.2.1-s1.experimental.9`.

Use the matching release versions and retain your existing configuration unless deliberately changing an option.

## Changes

- Failed SDK background read-through refreshes report through the existing `state_refresh` origin and retain last-known values until an update succeeds.
- Routine camera health attributes refresh less often. On one installation, 15 connectivity sensors went from about 317,000 recorder rows a day to about 1,600.
- With the existing optional floodlight safety enabled, unconfirmed OFF incidents expose `off_stuck_incident`, `off_stuck_reason`, `off_stuck_opened_at` and `off_stuck_escalate_at`.
- SDK Markdown formatting was corrected. A test-only change uses 5.0015 seconds to avoid clock rounding; production timing is unchanged.

## Defaults and use

Live view is off by default; only boolean `webrtc_relay: true` enables it. Live-view opt-in requires an add-on restart. Command keepalive remains 29000 ms. Integration `light_correction_enabled` remains off. With safety off, OFF-stuck incident reporting is inactive and its four attributes are absent. No new option or default was added. Keep battery-camera preload off.

## Known issues

T8113-Z firmware 3.3.8 can show a picture then black. Some live-view sessions need another open or wait for the hub offer. Unexplained floodlight ON events and brightness/spotlight command formatting remain unresolved. This release does not claim to fix these issues. Passive diagnostics do not establish physical state.

## Releases, source and notices

Runtime and corresponding source: https://github.com/genomez/ha-eufy-sdk-addon/releases/tag/s1-runtime-0.4.1.experimental.9

Integration release and ZIP checksum: https://github.com/genomez/ha-eufy-sdk/releases/tag/0.3.1-s1.experimental.9

Image manifest: `sha256:fe2fca682ecf41655402abc7ba2da970995eeed4a6010f51865409b60141bd0e`. The integration release archive corresponds to source commit `bf6d218faa3df8734c8bfee594ed6ae6e807e1f3`; current branch documentation can differ from that tagged archive.

See LICENSE and source headers for applicable license and author notices. Runtime/source archives retain their original notices and immutable base corresponding-source links.

## Historical experimental.8 documentation

# 0.4.1-s1.experimental.8

RTC late-viewer keyframe gating; bounded refresh backoff and recovery; isolated slow replies; camera connectivity and hub reply evidence; T8171 detection; opt-in floodlight safety with bounded confirmation and problem notices; observation-only media stall evidence.

Historical .7 changelog follows.

# 0.4.1-s1.experimental.7

- Back off RTC renewals after busy responses and preserve the cause of connection initialization failures.
- Add passive connection, watchdog and cloud-poll diagnostics.
- Pair integration 0.3.1-s1.experimental.7 for four app-aligned presets and motion-aware floodlight correction.
- Live view remains opt-in with webrtc_relay; default false and 29-second command keepalive retained.

# 0.4.1-s1.experimental.6 experimental

SDK `0.2.1-s1.experimental.6`, bridge `0.3.1-s1.experimental.6`, integration `0.3.1-s1.experimental.6`; Linux amd64. Published experimental prerelease.

- Optional native live view in Home Assistant's player: set `webrtc_relay` to true and restart the add-on. Off by default; integration selects it automatically.
- Fix battery-camera streaming; update both components and turn off Preload camera stream on battery cameras.
- Handle eligible floodlight late replies without a spurious error and reconcile state automatically.
- Add siren support on supported S1 cameras and a standard doorbell ring event; reduce live-view start overhead.
- Retain freshness guards, power classification, redaction, bounded recovery and independent 29000 ms command keepalive.
- Refresh to review.9 code and its exact experimental.4 base. Trial image evidence is separate from physical-device and stock-Core qualification.

A slow camera can fail at 15 seconds on its first live-view attempt; retry. Doorbell presses may arrive more than once. Live view takes a few seconds to release. This remains experimental.

# 0.4.1-s1.experimental.5 experimental

SDK `0.2.1-s1.experimental.5` and bridge `0.3.1-s1.experimental.5`, paired with unchanged integration `0.3.1.dev2`, for Linux amd64.

- Confirm floodlight writes, close every command channel during teardown, and back off after empty refresh replies.
- Do not report a battery charge source for known mains cameras; treat the `-100` Wi-Fi placeholder as no reading.
- Report storage collection attempts and failures; redact tokens from RTC signing refusals.
- Enable command-session keepalive at 29 seconds in the image (`BRIDGE_RTC_COMMAND_KEEPALIVE_MS=29000`). The SDK facility remains opt-in outside the image. A prior approximately 9.5-hour HomeBase S1 experiment recorded 1,138 of 1,138 echoes and zero drops; the exact .5 image passed an in-image smoke test but has not itself been run on hardware.

Built on the immutable published experimental.4 image with one new layer. Live view is not included. Runtime and sources: https://github.com/genomez/ha-eufy-sdk-addon/releases/tag/s1-runtime-0.4.1.experimental.5

# 0.4.1-s1.experimental.4 experimental

SDK `0.2.1-s1.experimental.4` and bridge `0.3.1-s1.experimental.4`, paired with integration `0.3.1.dev2`.

- Each SDK error report now carries a fixed origin label. The bridge's cached `sdkErrors` diagnostics add `lastOrigin`, per-origin counts and the last 10 errors (time, type and origin only; no error text or identifiers).
- Session renewal retries once, after a 30-second cooldown, when a verified replacement times out while the old session is briefly busy (from the unpublished experimental.3).

Runtime options and defaults are unchanged. Not yet tested on physical hardware. Runtime and sources: https://github.com/genomez/ha-eufy-sdk-addon/releases/tag/s1-runtime-0.4.1.experimental.4

# 0.4.1-s1.experimental.2 experimental

The SDK local ICE callback sends only while its signaling socket is open. The paired integration candidate adds detection-mask safety. Bridge implementation, runtime options/defaults, native/Go/OS artifacts, launcher and add-on identity remain. Exact base-plus-patch source and package bindings accompany the runtime. Supervisor installation, stock-Core media and physical-device acceptance remain separate.

# 0.4.1-s1.experimental.1 experimental

Separate S1 experimental add-on identity and prebuilt-image metadata around the retained synthetic-qualified amd64 container; [runtime archive and corresponding sources](https://github.com/genomez/ha-eufy-sdk-addon/releases/tag/s1-runtime-0.4.1.experimental.1). SDK/bridge runtime sources are unchanged from the reviewed source preview. Added migration, single integration ownership, private-data and rollback instructions. Registry digest/anonymous-pull verification is recorded separately in CANDIDATE.json. Supervisor migration, HACS replacement UI, stock-Core media, camera switching and physical-device acceptance remain unverified.

Verified runtime/source release: https://github.com/genomez/ha-eufy-sdk-addon/releases/tag/s1-runtime-0.4.1.experimental.6

Verified companion integration release: https://github.com/genomez/ha-eufy-sdk/releases/tag/0.3.1-s1.experimental.6
