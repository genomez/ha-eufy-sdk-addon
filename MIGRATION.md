# S1 experimental.20 — Migration and rollback

Pair add-on `0.4.1-s1.experimental.20`, integration `0.3.1-s1.experimental.20`, bridge `0.3.1-s1.experimental.20`, and SDK `0.2.1-s1.experimental.20`.

[Runtime release](https://github.com/genomez/ha-eufy-sdk-addon/releases/tag/s1-runtime-0.4.1.experimental.20) · [Integration release](https://github.com/genomez/ha-eufy-sdk/releases/tag/0.3.1-s1.experimental.20)

Back up the existing integration and add-on, including configuration. Keep one bridge using the account and stop the previous bridge before starting its replacement. Reconfigure the existing integration entry if the bridge hostname changes. Keep the previous paired versions and backups for rollback. Follow the [configuration guide](eufy_sdk_s1/DOCS.md) and [integration installation guide](https://github.com/genomez/ha-eufy-sdk/blob/0.3.1-s1.experimental.20/INSTALL.md).

## Upgrade

Update the add-on and integration together. Restart Home Assistant after the add-on is running.

On T8416 cameras paired with HomeBase S1, a Privacy switch replaces the read-only Privacy binary sensor. Update automations and dashboards that referenced `binary_sensor.<camera>_privacy` to use the new Privacy switch. Check the switch's entity ID in Home Assistant.

## Rollback to experimental.19

Set **Lens zoom** to **1x**, or to the intended level, before rolling back if you want to leave the camera at that setting. Roll back the add-on and integration together to experimental.19, then restart Home Assistant. The camera may retain the last level applied. Home Assistant lists the Lens zoom entities as no longer provided. You can remove those entries under Settings → Devices & services → Entities. The View Mode selects from experimental.19 remain available.

## Earlier releases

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

# S1 experimental.12 — Updating paired components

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

# S1 experimental.9 — Updating from experimental.8

Home Assistant add-on containing the paired bridge and SDK runtime. Update the add-on and integration together.

Pair add-on `0.4.1-s1.experimental.9`, integration/bridge `0.3.1-s1.experimental.9` and SDK `0.2.1-s1.experimental.9`.

Update both components. Existing experimental.8 option defaults are retained. Automations selecting night-vision Full Color must use Spotlights; hub reply attributes are last_hub_offline_reply and hub_offline_reply_count.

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

# Experimental.8 verified public delivery

Runtime/source release: https://github.com/genomez/ha-eufy-sdk-addon/releases/tag/s1-runtime-0.4.1.experimental.8
Integration release: https://github.com/genomez/ha-eufy-sdk/releases/tag/0.3.1-s1.experimental.8
Verified registry manifest: sha256:4289f94e617c0e60207edb8ddaa75d88cfdf777ad081e9e43feb915a4b2ef119
Paired add-on 0.4.1-s1.experimental.8, integration/bridge 0.3.1-s1.experimental.8 and SDK 0.2.1-s1.experimental.8. These bindings come from independent anonymous release, asset, workflow and registry verification. Installation, HACS and physical-device acceptance remain separate.

The official integration ZIP remains frozen at 6bb1365de39615d9e094b44b7665118451326e8d; current branch documentation may differ from the release archive. Version-specific source, image-context and archive records below remain historical. The exact prepared implementation and workflow are unchanged.

## Historical local preparation and earlier release records

# Experimental.8 local preparation

Current pairing: add-on `0.4.1-s1.experimental.8`, integration `0.3.1-s1.experimental.8`, bridge `0.3.1-s1.experimental.8`, SDK `0.2.1-s1.experimental.8`.

Current recipe: `packaging/experimental8-overlay.Dockerfile`. Source input: `b13c23cb3ecc270d07107b726264faea37d998ce`. Integration input: `9dd9c7fb035926000340d14f8134712e215fb32e`. The frozen runtime image and all runtime/source packages are unchanged by this documentation refresh. Relay remains off by default with strict boolean-true opt-in; integration floodlight safety remains off by default.

This preparation is local and unpublished. Public release URLs and registry bindings are supplied later at publication checklist step 9, only after independent anonymous verification. No current public URL is claimed here.

## Historical experimental.7 and earlier guidance

The following retained text describes .7 and earlier releases. Its pairings, recipe, source inputs, URLs and completed-publication claims are historical and do not describe this unpublished .8 preparation.

# Experimental.7 local preparation

Current pairing: add-on `0.4.1-s1.experimental.7`, integration `0.3.1-s1.experimental.7`, bridge `0.3.1-s1.experimental.7`, SDK `0.2.1-s1.experimental.7`. Runtime delivery: https://github.com/genomez/ha-eufy-sdk-addon/releases/tag/s1-runtime-0.4.1.experimental.7. Integration delivery: https://github.com/genomez/ha-eufy-sdk/releases/tag/0.3.1-s1.experimental.7. Public relay default remains false; opt into live view with `webrtc_relay: true`. Integration owns optional automatic floodlight correction. Runtime source is `6deea127459f368edb24d7d3df59dcaf60d5b508`. Current recipe is `packaging/experimental7-overlay.Dockerfile`; earlier version-specific instructions below are historical.

# Migration and rollback contract

Published experimental.6: exact image, source and release identities are bound in CANDIDATE.json. Installation and live acceptance remain separate. Do not use the procedure until exact approved artifacts and qualification are available. Integration release URL: `https://github.com/genomez/ha-eufy-sdk/releases/tag/0.3.1-s1.experimental.6`.

## Safety release pairing and legacy integration users

For add-on `0.4.1-s1.experimental.6`, use integration `0.3.1-s1.experimental.6`.
The steps below that mention Reconfigure apply only to an existing `eufy_sdk`
entry. Users coming from the legacy `eufy_security` WebSocket stack must retain
their old files and entry for recovery, disable the old entry during the trial,
and create a separate `eufy_sdk` entry. Do not redirect legacy Reconfigure to the
SDK bridge or run old and new bridges concurrently. Fresh SDK authentication may
invalidate the old session; recovery may require signing in again. Preserve a
completed downloaded HA backup and the original recovery archives before changes.
Follow the separately agreed tester instructions before starting the add-on.


This procedure applies to the exact matching experimental installer and checksum-bound runtime/source assets recorded in `CANDIDATE.json`. Use an owner-approved local bundle or a verified published release. Complete installation, Supervisor migration and physical-device acceptance remain separate owner-controlled steps; keep verified recovery copies and stop if an indispensable gate is incomplete.

## Preserve ownership and recovery

1. Privately record the existing integration entry ID, endpoint and options, installed integration version, add-on identity/image and source, and HACS repository ownership. Save a verified HA backup that includes the existing add-on's private data and integration configuration. Separately retain the old custom integration files and a recoverable copy of its exact container image; a registry-backed add-on backup may not contain that image. Keep recovery material off public GitHub.
2. Preserve the original add-on and its data until acceptance. Do not uninstall it, delete the integration entry, edit `.storage`, rename session files or overwrite the only recovery copy. Check that the backup can be located and read before cutover.
3. Only one implementation may own `custom_components/eufy_sdk`. HACS must not manage upstream and fork copies of that same domain concurrently. Changing HACS repository ownership must preserve the HA integration entry. If the HACS UI cannot do that clearly, use the verified manual integration ZIP and leave HACS reconciliation pending; do not delete/re-add the HA entry to make HACS happy.

## Cutover

1. Within the agreed maintenance window, close live views and stop recordings that may be interrupted. Disable automatic start/watchdog or other known recovery automation for the old bridge, stop it, and verify its process is stopped. Take a verified, coherent stopped-state backup of its private data. An ordinary hot backup is not a substitute for that migration snapshot. Do not start the new bridge until exclusivity is established.
2. Add `https://github.com/genomez/ha-eufy-sdk-addon#s1-experimental` through Supervisor's add-on repository controls and install **Eufy SDK S1 experimental**, version `0.4.1-s1.experimental.6`, architecture amd64. Verify the image tag/digest against `CANDIDATE.json` before starting; repository addition alone is not image verification. Keep it stopped while configuring, with watchdog and automatic updates disabled for the trial. Its private `/data` is separate. This first migration path uses fresh private account configuration and explicit user authentication; it does not bulk-copy old `/data` or create two processes sharing a session. Check the old bridge's authentication policy state first: an active hold/cooldown is a checkpoint, not permission to bypass it with a new data directory or fresh login. Fresh authentication can affect an older session, so retain a rollback reauthentication plan. Verify private directory/file ownership and restrictive permissions on Supervisor's actual data mount; image build-time permissions alone do not establish those mount permissions.
3. Replace the single integration directory with the verified integration `0.3.1-s1.experimental.6` ZIP (`https://github.com/genomez/ha-eufy-sdk/releases/tag/0.3.1-s1.experimental.6`), preserving its `eufy_sdk` domain, and restart Core to load it. Retain the old files outside the active custom-components path. Do not install the local Core overlays as part of this package. An existing locally modified Core remains modified; this procedure does not claim to normalize it.
4. Start the new add-on once. Use the hostname actually reported by Supervisor and port 3000 in the existing integration entry's **Reconfigure** flow. Complete explicit 2FA/CAPTCHA only if requested. The candidate flow must validate before updating the existing entry and must reject an endpoint already owned by another entry. If Reconfigure is unavailable, validation fails or the expected entry is missing, stop here rather than create another entry.
5. Verify the original entry ID and entity/device identities remain, and confirm the expected account's devices in the private UI. Endpoint validation does not prove account identity. If the device inventory is unexpected, stop the new bridge and investigate privately. Do not accept a different account merely because authentication succeeded.
6. Verify cached health and fresh ordinary reads. Run only the agreed controlled playback acceptance, then verify streams end. Preserve failures. Synthetic packaging tests alone do not establish stock-Core playback or S1 runtime acceptance. Enable automatic start for the new add-on only after the chosen acceptance criteria pass; leave the old one stopped.

## Rollback

1. Stop the new add-on and disable its automatic start/watchdog before touching the old one. Confirm the new process is stopped. Keep failure evidence private and bounded.
2. If the new integration is functioning, use its Reconfigure flow to return the existing entry to the recorded old endpoint after the old bridge is started. Authenticate explicitly if its saved session is no longer valid. Verify the same entry ID and the complete original title, data, unique ID and options against the private baseline; reconfiguration sets a generated title and does not preserve a custom title automatically. Follow the integration package's `INSTALL.md` rollback procedure. If any baseline field differs, use the coherent backup fallback below rather than claim exact restoration. If the complete baseline matches, restore the backed-up old integration files and restart Core if reverting that component. Never delete the entry to repair a mismatch.
3. If reconfiguration or the UI is unusable, use the verified HA backup recovery path that restores the old integration configuration, files and add-on data together. Restoring a backup may start an add-on that was running when backed up; ensure the new bridge cannot run first. Have the exact old image available instead of relying on a moving registry tag. Do not selectively hand-edit registry or session storage.
4. Confirm only the old bridge is running, its endpoint is restored, ordinary reads resume and entity IDs remain. Restore its previous automatic-start settings only after that check. Keep the new candidate stopped and retained for diagnosis; recovery is not evidence that the candidate passed.

A later private-session migration tool needs a separate compatibility and permissions check, including Eufy session, FCM identity and authentication-recovery hold state. It is not included here. Never publish or casually transplant those files, and do not assume old `persistent.json` is interchangeable with the current session format.

Current pairing: integration `0.3.1-s1.experimental.6`, ZIP SHA-256 `23d90f50a19494d411f071864dd40122bcc8ef47468d5b949e669cc1b0f99154`. Update both components. The relay defaults to false; set `webrtc_relay: true` and restart the add-on to opt in. The integration selects native live view automatically. Turn off Preload camera stream for battery cameras.

Verified runtime/source release: https://github.com/genomez/ha-eufy-sdk-addon/releases/tag/s1-runtime-0.4.1.experimental.6

Verified companion integration release: https://github.com/genomez/ha-eufy-sdk/releases/tag/0.3.1-s1.experimental.6
