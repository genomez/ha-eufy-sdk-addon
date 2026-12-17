# S1 experimental.21 modifications

Modified by genomez on 2026-12-17. Packages the paired SDK and bridge and exposes the renewal pause and outage retry cap options.

Changed paths since experimental.20

- `.github/workflows/publish-s1-image.yml`
- `BUILD_PROVENANCE.json`
- `DOCS.md`
- `MIGRATION.md`
- `MODIFICATIONS.md`
- `PUBLICATION.json`
- `README.md`
- `RELEASE_CHECKLIST.md`
- `RELEASE_NOTES.md`
- `SOURCE_MANIFEST.json`
- `eufy_sdk_s1/CHANGELOG.md`
- `eufy_sdk_s1/DOCS.md`
- `eufy_sdk_s1/config.yaml`
- `eufy_sdk_s1/translations/en.yaml`
- `packaging/experimental21-overlay.Dockerfile`
- `packaging/source-records/bridge/BUILD_PROVENANCE.json`
- `packaging/source-records/bridge/MODIFICATIONS.md`
- `packaging/source-records/bridge/PUBLICATION.json`
- `packaging/source-records/bridge/README.md`
- `packaging/source-records/bridge/RELEASE_NOTES.md`
- `packaging/source-records/bridge/SOURCE_MANIFEST.json`
- `packaging/source-records/bridge/package-lock.json`
- `packaging/source-records/bridge/package.json`
- `packaging/source-records/sdk/BUILD_PROVENANCE.json`
- `packaging/source-records/sdk/MODIFICATIONS.md`
- `packaging/source-records/sdk/PUBLICATION.json`
- `packaging/source-records/sdk/README.md`
- `packaging/source-records/sdk/RELEASE_NOTES.md`
- `packaging/source-records/sdk/SOURCE_MANIFEST.json`
- `packaging/source-records/sdk/package-lock.json`
- `packaging/source-records/sdk/package.json`
- `root/app/BUILD_PROVENANCE.json`
- `root/app/MODIFICATIONS.md`
- `root/app/PUBLICATION.json`
- `root/app/README.md`
- `root/app/RELEASE_NOTES.md`
- `root/app/SOURCE_MANIFEST.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/BUILD_PROVENANCE.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/MODIFICATIONS.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/PUBLICATION.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/README.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/RELEASE_NOTES.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/SOURCE_MANIFEST.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/device-registry.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/eufy-mega.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/state-refresh-diagnostics.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/types.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/command-router.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/connection-diagnostics.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/index.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/session.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/signaling-traffic.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/signaling.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/package-lock.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/package.json`
- `root/app/package-lock.json`
- `root/app/package.json`
- `root/app/src/auth.mjs`
- `root/app/src/client.mjs`
- `root/app/src/config.mjs`
- `root/app/src/device-view.mjs`
- `root/app/src/diagnostics.mjs`
- `root/app/src/rtc-connection-evidence.mjs`
- `root/app/src/service.mjs`
- `root/recipe/experimental21/Dockerfile`
- `root/recipe/experimental21/wrapper/DOCS.md`
- `root/recipe/experimental21/wrapper/eufy_sdk_s1/DOCS.md`
- `root/recipe/experimental21/wrapper/eufy_sdk_s1/config.yaml.recorded`
- `root/recipe/experimental21/wrapper/eufy_sdk_s1/translations/en.yaml`
- `root/recipe/experimental21/wrapper/run.sh`
- `root/run.sh`
- `root/usr/share/licenses/eufy/SOURCE_ACCESS.md`
- `root/usr/share/licenses/eufy/SOURCE_COMPONENTS.json`
- `root/usr/share/licenses/eufy/bridge/BUILD_PROVENANCE.json`
- `root/usr/share/licenses/eufy/bridge/MODIFICATIONS.md`
- `root/usr/share/licenses/eufy/bridge/PUBLICATION.json`
- `root/usr/share/licenses/eufy/bridge/README.md`
- `root/usr/share/licenses/eufy/bridge/RELEASE_NOTES.md`
- `root/usr/share/licenses/eufy/bridge/SOURCE_MANIFEST.json`
- `root/usr/share/licenses/eufy/bridge/package-lock.json`
- `root/usr/share/licenses/eufy/bridge/package.json`
- `root/usr/share/licenses/eufy/eufy-sdk-0.2.1-s1.experimental.21-source.tar.gz`
- `root/usr/share/licenses/eufy/ha-eufy-sdk-bridge-0.3.1-s1.experimental.21-source.tar.gz`
- `root/usr/share/licenses/eufy/sdk/BUILD_PROVENANCE.json`
- `root/usr/share/licenses/eufy/sdk/MODIFICATIONS.md`
- `root/usr/share/licenses/eufy/sdk/PUBLICATION.json`
- `root/usr/share/licenses/eufy/sdk/README.md`
- `root/usr/share/licenses/eufy/sdk/RELEASE_NOTES.md`
- `root/usr/share/licenses/eufy/sdk/SOURCE_MANIFEST.json`
- `root/usr/share/licenses/eufy/sdk/package-lock.json`
- `root/usr/share/licenses/eufy/sdk/package.json`
- `run.sh`

## Earlier modifications

# S1 experimental.20 modifications

Modified by genomez on 2026-12-11. Packages the paired SDK and bridge with corresponding source and release records.

Changed paths since experimental.19

- `.github/workflows/publish-s1-image.yml`
- `BUILD_PROVENANCE.json`
- `DOCS.md`
- `MIGRATION.md`
- `MODIFICATIONS.md`
- `PUBLICATION.json`
- `README.md`
- `RELEASE_CHECKLIST.md`
- `RELEASE_NOTES.md`
- `SOURCE_MANIFEST.json`
- `eufy_sdk_s1/CHANGELOG.md`
- `eufy_sdk_s1/DOCS.md`
- `eufy_sdk_s1/config.yaml`
- `packaging/experimental20-overlay.Dockerfile`
- `packaging/source-records/bridge/BUILD_PROVENANCE.json`
- `packaging/source-records/bridge/MODIFICATIONS.md`
- `packaging/source-records/bridge/PUBLICATION.json`
- `packaging/source-records/bridge/README.md`
- `packaging/source-records/bridge/RELEASE_NOTES.md`
- `packaging/source-records/bridge/SOURCE_MANIFEST.json`
- `packaging/source-records/bridge/package-lock.json`
- `packaging/source-records/bridge/package.json`
- `packaging/source-records/sdk/BUILD_PROVENANCE.json`
- `packaging/source-records/sdk/MODIFICATIONS.md`
- `packaging/source-records/sdk/PUBLICATION.json`
- `packaging/source-records/sdk/README.md`
- `packaging/source-records/sdk/RELEASE_NOTES.md`
- `packaging/source-records/sdk/SOURCE_MANIFEST.json`
- `packaging/source-records/sdk/package-lock.json`
- `packaging/source-records/sdk/package.json`
- `root/app/BUILD_PROVENANCE.json`
- `root/app/MODIFICATIONS.md`
- `root/app/PUBLICATION.json`
- `root/app/README.md`
- `root/app/RELEASE_NOTES.md`
- `root/app/SOURCE_MANIFEST.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/BUILD_PROVENANCE.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/MODIFICATIONS.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/PUBLICATION.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/README.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/RELEASE_NOTES.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/SOURCE_MANIFEST.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/eufy-mega.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/core/contracts.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/capabilities/index.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/capabilities/ptz.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/device-family.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/http/decodeImageV1.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/http/mega-client.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/thumbnail-diagnostics.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/package-lock.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/package.json`
- `root/app/package-lock.json`
- `root/app/package.json`
- `root/app/src/device-events.mjs`
- `root/app/src/diagnostics.mjs`
- `root/app/src/recordings-playback-models.mjs`
- `root/app/src/recordings-progressive-settings.mjs`
- `root/app/src/ws-server.mjs`
- `root/recipe/experimental20/Dockerfile`
- `root/recipe/experimental20/wrapper/eufy_sdk_s1/config.yaml.recorded`
- `root/recipe/experimental20/wrapper/run.sh`
- `root/usr/share/licenses/eufy/SOURCE_ACCESS.md`
- `root/usr/share/licenses/eufy/SOURCE_COMPONENTS.json`
- `root/usr/share/licenses/eufy/bridge/BUILD_PROVENANCE.json`
- `root/usr/share/licenses/eufy/bridge/MODIFICATIONS.md`
- `root/usr/share/licenses/eufy/bridge/PUBLICATION.json`
- `root/usr/share/licenses/eufy/bridge/README.md`
- `root/usr/share/licenses/eufy/bridge/RELEASE_NOTES.md`
- `root/usr/share/licenses/eufy/bridge/SOURCE_MANIFEST.json`
- `root/usr/share/licenses/eufy/bridge/package-lock.json`
- `root/usr/share/licenses/eufy/bridge/package.json`
- `root/usr/share/licenses/eufy/eufy-sdk-0.2.1-s1.experimental.20-source.tar.gz`
- `root/usr/share/licenses/eufy/ha-eufy-sdk-bridge-0.3.1-s1.experimental.20-source.tar.gz`
- `root/usr/share/licenses/eufy/sdk/BUILD_PROVENANCE.json`
- `root/usr/share/licenses/eufy/sdk/MODIFICATIONS.md`
- `root/usr/share/licenses/eufy/sdk/PUBLICATION.json`
- `root/usr/share/licenses/eufy/sdk/README.md`
- `root/usr/share/licenses/eufy/sdk/RELEASE_NOTES.md`
- `root/usr/share/licenses/eufy/sdk/SOURCE_MANIFEST.json`
- `root/usr/share/licenses/eufy/sdk/package-lock.json`
- `root/usr/share/licenses/eufy/sdk/package.json`

## Earlier modifications

# S1 experimental.19 modifications

Modified by genomez on 2026-12-08. Packages the paired SDK and bridge with corresponding source and release records.

Changed paths since experimental.18

- `.github/workflows/publish-s1-image.yml`
- `BUILD_PROVENANCE.json`
- `DOCS.md`
- `MIGRATION.md`
- `MODIFICATIONS.md`
- `PUBLICATION.json`
- `README.md`
- `RELEASE_CHECKLIST.md`
- `RELEASE_NOTES.md`
- `SOURCE_MANIFEST.json`
- `eufy_sdk_s1/CHANGELOG.md`
- `eufy_sdk_s1/DOCS.md`
- `eufy_sdk_s1/config.yaml`
- `packaging/experimental19-overlay.Dockerfile`
- `packaging/source-records/bridge/BUILD_PROVENANCE.json`
- `packaging/source-records/bridge/MODIFICATIONS.md`
- `packaging/source-records/bridge/PUBLICATION.json`
- `packaging/source-records/bridge/README.md`
- `packaging/source-records/bridge/RELEASE_NOTES.md`
- `packaging/source-records/bridge/SOURCE_MANIFEST.json`
- `packaging/source-records/bridge/package-lock.json`
- `packaging/source-records/bridge/package.json`
- `packaging/source-records/sdk/BUILD_PROVENANCE.json`
- `packaging/source-records/sdk/MODIFICATIONS.md`
- `packaging/source-records/sdk/PUBLICATION.json`
- `packaging/source-records/sdk/README.md`
- `packaging/source-records/sdk/RELEASE_NOTES.md`
- `packaging/source-records/sdk/SOURCE_MANIFEST.json`
- `packaging/source-records/sdk/package-lock.json`
- `packaging/source-records/sdk/package.json`
- `root/app/BUILD_PROVENANCE.json`
- `root/app/MODIFICATIONS.md`
- `root/app/PUBLICATION.json`
- `root/app/README.md`
- `root/app/RELEASE_NOTES.md`
- `root/app/SOURCE_MANIFEST.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/BUILD_PROVENANCE.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/MODIFICATIONS.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/PUBLICATION.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/README.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/RELEASE_NOTES.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/SOURCE_MANIFEST.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/device-registry.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/eufy-mega.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/index.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/rtc-state.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/view-mode.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/capabilities/camera.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/capabilities/rtsp.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/device-family.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/device.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/command-router.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/view-mode-command.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/package-lock.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/package.json`
- `root/app/package-lock.json`
- `root/app/package.json`
- `root/app/src/device-view.mjs`
- `root/app/src/http-routes.mjs`
- `root/app/src/pilot-log.mjs`
- `root/app/src/ws-server.mjs`
- `root/recipe/experimental19/Dockerfile`
- `root/recipe/experimental19/wrapper/eufy_sdk_s1/config.yaml.recorded`
- `root/recipe/experimental19/wrapper/run.sh`
- `root/usr/share/licenses/eufy/SOURCE_ACCESS.md`
- `root/usr/share/licenses/eufy/SOURCE_COMPONENTS.json`
- `root/usr/share/licenses/eufy/bridge/BUILD_PROVENANCE.json`
- `root/usr/share/licenses/eufy/bridge/MODIFICATIONS.md`
- `root/usr/share/licenses/eufy/bridge/PUBLICATION.json`
- `root/usr/share/licenses/eufy/bridge/README.md`
- `root/usr/share/licenses/eufy/bridge/RELEASE_NOTES.md`
- `root/usr/share/licenses/eufy/bridge/SOURCE_MANIFEST.json`
- `root/usr/share/licenses/eufy/bridge/package-lock.json`
- `root/usr/share/licenses/eufy/bridge/package.json`
- `root/usr/share/licenses/eufy/eufy-sdk-0.2.1-s1.experimental.19-source.tar.gz`
- `root/usr/share/licenses/eufy/ha-eufy-sdk-bridge-0.3.1-s1.experimental.19-source.tar.gz`
- `root/usr/share/licenses/eufy/sdk/BUILD_PROVENANCE.json`
- `root/usr/share/licenses/eufy/sdk/MODIFICATIONS.md`
- `root/usr/share/licenses/eufy/sdk/PUBLICATION.json`
- `root/usr/share/licenses/eufy/sdk/README.md`
- `root/usr/share/licenses/eufy/sdk/RELEASE_NOTES.md`
- `root/usr/share/licenses/eufy/sdk/SOURCE_MANIFEST.json`
- `root/usr/share/licenses/eufy/sdk/package-lock.json`
- `root/usr/share/licenses/eufy/sdk/package.json`

## Earlier modifications

# S1 experimental.18 modifications

Modified by genomez on 2026-12-04. Packages the paired SDK and bridge with corresponding source and release records.

Changed paths since experimental.17

- `BUILD_PROVENANCE.json`
- `DOCS.md`
- `MIGRATION.md`
- `MODIFICATIONS.md`
- `PUBLICATION.json`
- `README.md`
- `RELEASE_CHECKLIST.md`
- `RELEASE_NOTES.md`
- `SOURCE_MANIFEST.json`
- `eufy_sdk_s1/CHANGELOG.md`
- `eufy_sdk_s1/DOCS.md`
- `eufy_sdk_s1/config.yaml`
- `packaging/experimental18-overlay.Dockerfile`
- `packaging/source-records/bridge/BUILD_PROVENANCE.json`
- `packaging/source-records/bridge/MODIFICATIONS.md`
- `packaging/source-records/bridge/PUBLICATION.json`
- `packaging/source-records/bridge/README.md`
- `packaging/source-records/bridge/RELEASE_NOTES.md`
- `packaging/source-records/bridge/SOURCE_MANIFEST.json`
- `packaging/source-records/bridge/package-lock.json`
- `packaging/source-records/bridge/package.json`
- `packaging/source-records/sdk/BUILD_PROVENANCE.json`
- `packaging/source-records/sdk/MODIFICATIONS.md`
- `packaging/source-records/sdk/PUBLICATION.json`
- `packaging/source-records/sdk/README.md`
- `packaging/source-records/sdk/RELEASE_NOTES.md`
- `packaging/source-records/sdk/SOURCE_MANIFEST.json`
- `packaging/source-records/sdk/package-lock.json`
- `packaging/source-records/sdk/package.json`
- `root/app/BUILD_PROVENANCE.json`
- `root/app/MODIFICATIONS.md`
- `root/app/PUBLICATION.json`
- `root/app/README.md`
- `root/app/RELEASE_NOTES.md`
- `root/app/SOURCE_MANIFEST.json`
- `root/app/go2rtc-config.mjs`
- `root/app/node_modules/@mega-yfue/eufy-sdk/BUILD_PROVENANCE.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/MODIFICATIONS.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/PUBLICATION.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/README.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/RELEASE_NOTES.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/SOURCE_MANIFEST.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/eufy-mega.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/rtc-late-contrary.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/capabilities/members.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/capabilities/ptz.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/device.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/p2p/annexb.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/command-router.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/live-hevc-poc.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/live-reorder.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/live-timing.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/live.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/package-lock.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/package.json`
- `root/app/package-lock.json`
- `root/app/package.json`
- `root/app/src/device-list-evidence.mjs`
- `root/app/src/device-view.mjs`
- `root/app/src/diagnostics.mjs`
- `root/app/src/http-routes.mjs`
- `root/app/src/late-contrary-effects.mjs`
- `root/app/src/media-topology.mjs`
- `root/app/src/pilot-log.mjs`
- `root/app/src/recordings-adapter.mjs`
- `root/app/src/recordings.mjs`
- `root/app/src/rtc-connection-evidence.mjs`
- `root/app/src/storage-telemetry.mjs`
- `root/app/src/t9000-media-diagnostics.mjs`
- `root/app/src/ws-server.mjs`
- `root/recipe/experimental18/Dockerfile`
- `root/recipe/experimental18/wrapper/eufy_sdk_s1/config.yaml.recorded`
- `root/recipe/experimental18/wrapper/run.sh`
- `root/usr/share/licenses/eufy/SOURCE_ACCESS.md`
- `root/usr/share/licenses/eufy/SOURCE_COMPONENTS.json`
- `root/usr/share/licenses/eufy/bridge/BUILD_PROVENANCE.json`
- `root/usr/share/licenses/eufy/bridge/MODIFICATIONS.md`
- `root/usr/share/licenses/eufy/bridge/PUBLICATION.json`
- `root/usr/share/licenses/eufy/bridge/README.md`
- `root/usr/share/licenses/eufy/bridge/RELEASE_NOTES.md`
- `root/usr/share/licenses/eufy/bridge/SOURCE_MANIFEST.json`
- `root/usr/share/licenses/eufy/bridge/package-lock.json`
- `root/usr/share/licenses/eufy/bridge/package.json`
- `root/usr/share/licenses/eufy/eufy-sdk-0.2.1-s1.experimental.18-source.tar.gz`
- `root/usr/share/licenses/eufy/ha-eufy-sdk-bridge-0.3.1-s1.experimental.18-source.tar.gz`
- `root/usr/share/licenses/eufy/sdk/BUILD_PROVENANCE.json`
- `root/usr/share/licenses/eufy/sdk/MODIFICATIONS.md`
- `root/usr/share/licenses/eufy/sdk/PUBLICATION.json`
- `root/usr/share/licenses/eufy/sdk/README.md`
- `root/usr/share/licenses/eufy/sdk/RELEASE_NOTES.md`
- `root/usr/share/licenses/eufy/sdk/SOURCE_MANIFEST.json`
- `root/usr/share/licenses/eufy/sdk/package-lock.json`
- `root/usr/share/licenses/eufy/sdk/package.json`

## Earlier modifications

# S1 experimental.17 modifications

Modified by genomez on 2026-11-25. Packages the paired SDK and bridge with the corresponding source and retained dependency notices.

The recipe configs for experimental.13 through experimental.17 use the .recorded suffix so the add-on store discovers only the live add-on config.

Changed paths since experimental.16

- `.github/workflows/publish-s1-image.yml`
- `BUILD_PROVENANCE.json`
- `DOCS.md`
- `EXPERIMENTAL.md`
- `MIGRATION.md`
- `MODIFICATIONS.md`
- `PUBLICATION.json`
- `README.md`
- `RELEASE_CHECKLIST.md`
- `RELEASE_NOTES.md`
- `SOURCE_MANIFEST.json`
- `config.yaml.example`
- `eufy_sdk_s1/CHANGELOG.md`
- `eufy_sdk_s1/DOCS.md`
- `eufy_sdk_s1/config.yaml`
- `packaging/experimental17-overlay.Dockerfile`
- `packaging/source-records/bridge/BUILD_PROVENANCE.json`
- `packaging/source-records/bridge/EXPERIMENTAL.md`
- `packaging/source-records/bridge/MODIFICATIONS.md`
- `packaging/source-records/bridge/PUBLICATION.json`
- `packaging/source-records/bridge/README.md`
- `packaging/source-records/bridge/RELEASE_NOTES.md`
- `packaging/source-records/bridge/SOURCE_MANIFEST.json`
- `packaging/source-records/bridge/package-lock.json`
- `packaging/source-records/bridge/package.json`
- `packaging/source-records/sdk/BUILD_PROVENANCE.json`
- `packaging/source-records/sdk/EXPERIMENTAL.md`
- `packaging/source-records/sdk/MODIFICATIONS.md`
- `packaging/source-records/sdk/PUBLICATION.json`
- `packaging/source-records/sdk/RELEASE_NOTES.md`
- `packaging/source-records/sdk/SOURCE_MANIFEST.json`
- `packaging/source-records/sdk/package-lock.json`
- `packaging/source-records/sdk/package.json`
- `root/app/BUILD_PROVENANCE.json`
- `root/app/EXPERIMENTAL.md`
- `root/app/MODIFICATIONS.md`
- `root/app/PUBLICATION.json`
- `root/app/README.md`
- `root/app/RELEASE_NOTES.md`
- `root/app/REVIEW_TEST_PROVENANCE.json`
- `root/app/SOURCE_MANIFEST.json`
- `root/app/TEST_BUILD.json`
- `root/app/bin/start.sh`
- `root/app/node_modules/@mega-yfue/eufy-sdk/BUILD_PROVENANCE.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/EXPERIMENTAL.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/MODIFICATIONS.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/PUBLICATION.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/RELEASE_NOTES.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/SOURCE_MANIFEST.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/eufy-mega.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/rtc-state.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/state-evidence.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/state-refresh-diagnostics.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/types.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/core/contracts.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/capabilities/battery.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/capabilities/camera.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/capabilities/light.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/capabilities/members.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/device-family.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/p2p/codec.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/camera-info.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/command-router.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/connection-deadline.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/connection-diagnostics.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/control-command.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/framer.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/ice-diagnostics.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/index.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/peer.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/read-diagnostics.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/renewal-diagnostics.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/session.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/signaling-boundary-diagnostics.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/signaling.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/station-work-scheduler.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/package-lock.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/package.json`
- `root/app/package-lock.json`
- `root/app/package.json`
- `root/app/server.mjs`
- `root/app/src/client.mjs`
- `root/app/src/config.mjs`
- `root/app/src/diagnostics.mjs`
- `root/app/src/http-routes.mjs`
- `root/app/src/pilot-log.mjs`
- `root/app/src/recordings-store.mjs`
- `root/app/src/recordings.mjs`
- `root/app/src/rtc-connection-evidence.mjs`
- `root/app/src/state-evidence.mjs`
- `root/app/src/ws-server.mjs`
- `root/config.yaml.example`
- `root/recipe/experimental17/Dockerfile`
- `root/recipe/experimental17/wrapper/config.yaml.example`
- `root/recipe/experimental17/wrapper/eufy_sdk_s1/config.yaml.recorded`
- `root/recipe/experimental17/wrapper/run.sh`
- `root/usr/share/licenses/eufy/SOURCE_ACCESS.md`
- `root/usr/share/licenses/eufy/SOURCE_COMPONENTS.json`
- `root/usr/share/licenses/eufy/bridge/BUILD_PROVENANCE.json`
- `root/usr/share/licenses/eufy/bridge/EXPERIMENTAL.md`
- `root/usr/share/licenses/eufy/bridge/MODIFICATIONS.md`
- `root/usr/share/licenses/eufy/bridge/PUBLICATION.json`
- `root/usr/share/licenses/eufy/bridge/README.md`
- `root/usr/share/licenses/eufy/bridge/RELEASE_NOTES.md`
- `root/usr/share/licenses/eufy/bridge/SOURCE_MANIFEST.json`
- `root/usr/share/licenses/eufy/bridge/package-lock.json`
- `root/usr/share/licenses/eufy/bridge/package.json`
- `root/usr/share/licenses/eufy/eufy-sdk-0.2.1-s1.experimental.17-source.tar.gz`
- `root/usr/share/licenses/eufy/ha-eufy-sdk-bridge-0.3.1-s1.experimental.17-source.tar.gz`
- `root/usr/share/licenses/eufy/sdk/BUILD_PROVENANCE.json`
- `root/usr/share/licenses/eufy/sdk/EXPERIMENTAL.md`
- `root/usr/share/licenses/eufy/sdk/MODIFICATIONS.md`
- `root/usr/share/licenses/eufy/sdk/PUBLICATION.json`
- `root/usr/share/licenses/eufy/sdk/RELEASE_NOTES.md`
- `root/usr/share/licenses/eufy/sdk/SOURCE_MANIFEST.json`
- `root/usr/share/licenses/eufy/sdk/package-lock.json`
- `root/usr/share/licenses/eufy/sdk/package.json`

## Earlier modifications

# S1 experimental.16 local release candidate

Modified for genomez, 2026-11-15. Pair the experimental.16 SDK, bridge and integration with the preserved pinned base, wrapper and dependency licenses.

Pair SDK 0.2.1-s1.experimental.16, bridge/integration 0.3.1-s1.experimental.16 and add-on 0.4.1-s1.experimental.16.

No publication or live-device acceptance is claimed.

## Historical public documentation through experimental.15

# Experimental.15 local release candidate

Pair the updated SDK, bridge and integration with the existing pinned base, wrapper and dependency licenses.

Prepared for owner review on 2026-11-14. No live-device acceptance or publication is claimed.

Pair SDK 0.2.1-s1.experimental.15, bridge/integration 0.3.1-s1.experimental.15 and add-on 0.4.1-s1.experimental.15.

Diagnostic switches remain opt-in; no new add-on option is introduced. Playback remains silent and bounded; multi-lens playback guarantees only one view.

## Prior notices

Modified for genomez experimental.14, 2026-11-09

## .14 changes

- Fixed: S350 (T8416) cameras no longer show a spotlight switch they don't have. A push connection that silently stops delivering events is now detected and reconnected. Camera settings are no longer overwritten by older values when a startup or refresh overlaps a change. Snapshot refreshes are no longer lost when they overlap; queued refreshes stop after a sign-in failure.
- Changed: Floodlight brightness/spotlight controls that HomeBase S1 can't drive are hidden. Number settings use per-model ranges. Media → Eufy shows "Playback not yet supported for this camera", "No playable recordings yet" or "No recordings yet" instead of an empty camera folder. More playback diagnostics.
- Upgrade: Update the add-on and integration together, then restart Home Assistant after the add-on is running, so removed controls are cleaned up.
- Known limits: Playback is silent; multi-lens cameras show one view; a late update from a camera can still briefly show an old state.

## Previous notices

Modified for genomez experimental.13, 2026-11-07

Release packaging, current recordings/playback runtime and extra-model support.
Modified paths since published experimental.12:

- `BUILD_PROVENANCE.json`
- `CANDIDATE.json`
- `DOCS.md`
- `EXPERIMENTAL.md`
- `MODIFICATIONS.md`
- `PUBLICATION.json`
- `README.md`
- `SOURCE_MANIFEST.json`
- `config.yaml.example`
- `eufy_sdk_s1/CHANGELOG.md`
- `eufy_sdk_s1/DOCS.md`
- `eufy_sdk_s1/config.yaml`
- `eufy_sdk_s1/translations/en.yaml`
- `packaging/experimental13-overlay.Dockerfile`
- `packaging/source-records/bridge/BUILD_PROVENANCE.json`
- `packaging/source-records/bridge/EXPERIMENTAL.md`
- `packaging/source-records/bridge/MODIFICATIONS.md`
- `packaging/source-records/bridge/PUBLICATION.json`
- `packaging/source-records/bridge/README.md`
- `packaging/source-records/bridge/SOURCE_MANIFEST.json`
- `packaging/source-records/bridge/package-lock.json`
- `packaging/source-records/bridge/package.json`
- `packaging/source-records/sdk/BUILD_PROVENANCE.json`
- `packaging/source-records/sdk/EXPERIMENTAL.md`
- `packaging/source-records/sdk/MODIFICATIONS.md`
- `packaging/source-records/sdk/PUBLICATION.json`
- `packaging/source-records/sdk/README.md`
- `packaging/source-records/sdk/SOURCE_MANIFEST.json`
- `packaging/source-records/sdk/package-lock.json`
- `packaging/source-records/sdk/package.json`
- `root/app/BUILD_PROVENANCE.json`
- `root/app/EXPERIMENTAL.md`
- `root/app/MODIFICATIONS.md`
- `root/app/PUBLICATION.json`
- `root/app/README.md`
- `root/app/REVIEW_TEST_PROVENANCE.json`
- `root/app/SOURCE_MANIFEST.json`
- `root/app/bin/event-playback-probe-control.mjs`
- `root/app/bin/event-table-probe-control.mjs`
- `root/app/bin/event-thumb-probe-control.mjs`
- `root/app/bin/pilot-process.mjs`
- `root/app/node_modules/@mega-yfue/eufy-sdk/BUILD_PROVENANCE.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/EXPERIMENTAL.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/MODIFICATIONS.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/PUBLICATION.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/README.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/SOURCE_MANIFEST.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/device-registry.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/eufy-mega.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/index.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/state-refresh-diagnostics.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/types.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/core/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/core/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/capabilities/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/capabilities/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/http/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/http/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/http/mega-client.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/mqtt/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/mqtt/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/p2p/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/p2p/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/push/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/push/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/command-router.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/connection-diagnostics.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/event-download-experiment.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/event-playback-candidate.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/event-table-candidate.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/event-thumb-candidate.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/event-time.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/framer.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/ice-diagnostics.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/index.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/peer.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/playback-ingress.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/playback-telemetry.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/ptcs-framer.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/recordings.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/retired-information-read.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/rtc/session.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/tuya/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/tuya/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/package-lock.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/package.json`
- `root/app/package-lock.json`
- `root/app/package.json`
- `root/app/server.mjs`
- `root/app/src/bounded-state-writes.mjs`
- `root/app/src/client.mjs`
- `root/app/src/config.mjs`
- `root/app/src/device-events.mjs`
- `root/app/src/device-view.mjs`
- `root/app/src/diagnostics.mjs`
- `root/app/src/event-playback-health.mjs`
- `root/app/src/event-playback-probe-pins.mjs`
- `root/app/src/event-playback-probe.mjs`
- `root/app/src/event-table-probe-pins.mjs`
- `root/app/src/event-table-probe.mjs`
- `root/app/src/event-thumb-probe-pins.mjs`
- `root/app/src/event-thumb-probe.mjs`
- `root/app/src/http-routes.mjs`
- `root/app/src/logging-control.mjs`
- `root/app/src/pilot-log.mjs`
- `root/app/src/recordings-adapter.mjs`
- `root/app/src/recordings-background-paging.mjs`
- `root/app/src/recordings-clips.mjs`
- `root/app/src/recordings-download.mjs`
- `root/app/src/recordings-experiments.mjs`
- `root/app/src/recordings-job-evidence.mjs`
- `root/app/src/recordings-pacing.mjs`
- `root/app/src/recordings-playback-models.mjs`
- `root/app/src/recordings-playback-sessions.mjs`
- `root/app/src/recordings-policy.mjs`
- `root/app/src/recordings-progressive-settings.mjs`
- `root/app/src/recordings-progressive.mjs`
- `root/app/src/recordings-store.mjs`
- `root/app/src/recordings-timing.mjs`
- `root/app/src/recordings-wire.mjs`
- `root/app/src/recordings.mjs`
- `root/app/src/rtc-connection-evidence.mjs`
- `root/app/src/service.mjs`
- `root/app/src/storage-probe.mjs`
- `root/app/src/ws-server.mjs`
- `root/config.yaml.example`
- `root/recipe/experimental13/Dockerfile`
- `root/recipe/experimental13/SOURCE_INPUTS.json`
- `root/recipe/experimental13/wrapper/config.yaml.example`
- `root/recipe/experimental13/wrapper/eufy_sdk_s1/config.yaml.recorded`
- `root/recipe/experimental13/wrapper/run.sh`
- `root/run.sh`
- `root/usr/share/licenses/eufy/SOURCE_ACCESS.md`
- `root/usr/share/licenses/eufy/SOURCE_COMPONENTS.json`
- `root/usr/share/licenses/eufy/bridge/BUILD_PROVENANCE.json`
- `root/usr/share/licenses/eufy/bridge/EXPERIMENTAL.md`
- `root/usr/share/licenses/eufy/bridge/MODIFICATIONS.md`
- `root/usr/share/licenses/eufy/bridge/PUBLICATION.json`
- `root/usr/share/licenses/eufy/bridge/README.md`
- `root/usr/share/licenses/eufy/bridge/SOURCE_MANIFEST.json`
- `root/usr/share/licenses/eufy/bridge/package-lock.json`
- `root/usr/share/licenses/eufy/bridge/package.json`
- `root/usr/share/licenses/eufy/history/experimental12-SOURCE_ACCESS.md`
- `root/usr/share/licenses/eufy/history/experimental12-npm-INVENTORY.json`
- `root/usr/share/licenses/eufy/npm/INVENTORY.json`
- `root/usr/share/licenses/eufy/sdk/BUILD_PROVENANCE.json`
- `root/usr/share/licenses/eufy/sdk/EXPERIMENTAL.md`
- `root/usr/share/licenses/eufy/sdk/MODIFICATIONS.md`
- `root/usr/share/licenses/eufy/sdk/PUBLICATION.json`
- `root/usr/share/licenses/eufy/sdk/README.md`
- `root/usr/share/licenses/eufy/sdk/SOURCE_MANIFEST.json`
- `root/usr/share/licenses/eufy/sdk/package-lock.json`
- `root/usr/share/licenses/eufy/sdk/package.json`
- `run.sh`

## Previous notices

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

## Files modified in experimental.12

- `.github/workflows/publish-s1-image.yml`
- `CANDIDATE.json`
- `DOCS.md`
- `EXPERIMENTAL.md`
- `MIGRATION.md`
- `PUBLICATION.json`
- `README.md`
- `RELEASE_CHECKLIST.md`
- `SOURCE_MANIFEST.json`
- `eufy_sdk_s1/CHANGELOG.md`
- `eufy_sdk_s1/DOCS.md`
- `eufy_sdk_s1/config.yaml`
- `packaging/EXPERIMENTAL12_OVERLAY.json`
- `packaging/experimental12-overlay.Dockerfile`
- `root/app/BUILD_PROVENANCE.json`
- `root/app/EXPERIMENTAL.md`
- `root/app/MODIFICATIONS.md`
- `root/app/PUBLICATION.json`
- `root/app/README.md`
- `root/app/REVIEW_TEST_PROVENANCE.json`
- `root/app/SOURCE_MANIFEST.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/BUILD_PROVENANCE.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/EXPERIMENTAL.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/MODIFICATIONS.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/PUBLICATION.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/README.md`
- `root/app/node_modules/@mega-yfue/eufy-sdk/SOURCE_MANIFEST.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/camera-health.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/eufy-mega.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/client/types.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/core/store.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/index.js`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/index.js.map`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/model/device.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/push/store.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/dist/transport/stored-image-cache.d.ts`
- `root/app/node_modules/@mega-yfue/eufy-sdk/package-lock.json`
- `root/app/node_modules/@mega-yfue/eufy-sdk/package.json`
- `root/app/package-lock.json`
- `root/app/package.json`
- `root/app/src/device-events.mjs`
- `root/app/src/storage-telemetry.mjs`
- `root/recipe/experimental12/Dockerfile`
- `root/recipe/experimental12/SOURCE_INPUTS.json`
- `root/usr/share/licenses/eufy/SOURCE_ACCESS.md`
- `root/usr/share/licenses/eufy/SOURCE_COMPONENTS.json`
- `root/usr/share/licenses/eufy/bridge/BUILD_PROVENANCE.json`
- `root/usr/share/licenses/eufy/bridge/EXPERIMENTAL.md`
- `root/usr/share/licenses/eufy/bridge/MODIFICATIONS.md`
- `root/usr/share/licenses/eufy/bridge/PUBLICATION.json`
- `root/usr/share/licenses/eufy/bridge/README.md`
- `root/usr/share/licenses/eufy/bridge/SOURCE_MANIFEST.json`
- `root/usr/share/licenses/eufy/bridge/package-lock.json`
- `root/usr/share/licenses/eufy/bridge/package.json`
- `root/usr/share/licenses/eufy/sdk/BUILD_PROVENANCE.json`
- `root/usr/share/licenses/eufy/sdk/EXPERIMENTAL.md`
- `root/usr/share/licenses/eufy/sdk/MODIFICATIONS.md`
- `root/usr/share/licenses/eufy/sdk/PUBLICATION.json`
- `root/usr/share/licenses/eufy/sdk/README.md`
- `root/usr/share/licenses/eufy/sdk/SOURCE_MANIFEST.json`
- `root/usr/share/licenses/eufy/sdk/package-lock.json`
- `root/usr/share/licenses/eufy/sdk/package.json`

## Historical modification notices

Modified for genomez experimental.12, 2026-11-02

Current local candidate: experimental.12 (2026-11-02). Unpublished; no installation or device acceptance. Earlier release references below are historical.

# S1 experimental.12 — Experimental support and limitations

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

# S1 experimental.9 — Experimental support and limitations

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

# Experimental.8 verified public delivery

Runtime/source release: https://github.com/genomez/ha-eufy-sdk-addon/releases/tag/s1-runtime-0.4.1.experimental.8
Integration release: https://github.com/genomez/ha-eufy-sdk/releases/tag/0.3.1-s1.experimental.8
Verified registry manifest: sha256:4289f94e617c0e60207edb8ddaa75d88cfdf777ad081e9e43feb915a4b2ef119
Paired add-on 0.4.1-s1.experimental.8, integration/bridge 0.3.1-s1.experimental.8 and SDK 0.2.1-s1.experimental.8. These bindings come from independent anonymous release, asset, workflow and registry verification. Installation, HACS and physical-device acceptance remain separate.

The official integration ZIP remains frozen at 6bb1365de39615d9e094b44b7665118451326e8d; current branch documentation may differ from the release archive. Version-specific source, image-context and archive records below remain historical. The exact prepared implementation and workflow are unchanged.

## Historical local preparation and earlier release records

# Experimental.8 local preparation

Version `0.4.1-s1.experimental.8` is described in this historical notice. Pair add-on `0.4.1-s1.experimental.8`, integration/bridge `0.3.1-s1.experimental.8` and SDK `0.2.1-s1.experimental.8`.

RTC late-viewer keyframe gating; bounded refresh backoff and recovery; isolated slow replies; camera connectivity and hub reply evidence; T8171 detection; opt-in floodlight safety with bounded confirmation and problem notices; observation-only media stall evidence.

Live view remains off by default; only boolean `webrtc_relay: true` enables it. Command keepalive remains 29000 ms. Integration floodlight safety uses `light_correction_enabled` and remains off by default. The opt-in safety binds HA intent, uses 15-minute motion and ON waits with a 30-minute watchdog, retries OFF until camera confirmation within its limits, and reports problems with bounded phone retries. It may retry an authorized ON intent; the historical .7 OFF-only corrector description below is superseded. Passive connectivity diagnostics do not establish physical state.

Media gap evidence is observation only; no automatic stream restart is added. T8113-Z firmware 3.3.8 picture-then-black remains unresolved. A second live-view open may still be needed. Brightness/spotlight formatting and unexplained floodlight ON events remain under investigation. The refresh retry/backoff addresses the prior .7 refresh issue.

This is an offline local candidate, with no release, registry, installation, account, device, media or new soak acceptance. Update and installation instructions in the historical text apply only after a separately approved publication.

## Historical published experimental.7 documentation

# Experimental.7 local preparation

Current pairing: add-on `0.4.1-s1.experimental.7`, integration `0.3.1-s1.experimental.7`, bridge `0.3.1-s1.experimental.7`, SDK `0.2.1-s1.experimental.7`. Runtime delivery: https://github.com/genomez/ha-eufy-sdk-addon/releases/tag/s1-runtime-0.4.1.experimental.7. Integration delivery: https://github.com/genomez/ha-eufy-sdk/releases/tag/0.3.1-s1.experimental.7. Public relay default remains false; opt into live view with `webrtc_relay: true`. Integration owns optional automatic floodlight correction. Runtime source is `6deea127459f368edb24d7d3df59dcaf60d5b508`. Current recipe is `packaging/experimental7-overlay.Dockerfile`; earlier version-specific instructions below are historical.

# Experimental.6 release

Add-on `0.4.1-s1.experimental.6` pairs SDK `0.2.1-s1.experimental.6`, bridge `0.3.1-s1.experimental.6` and integration `0.3.1-s1.experimental.6` for Linux amd64. Versions and the default-off relay option are owner approved. The runtime and integration prereleases are published; see the verified links below.

The code payload is identical to review.9: 179 SDK dist files, 15 bridge source modules and server.mjs. Both installed package objects change only their version. Current source packaging commit is `c254aac11d4ad8e599cd14fa89e5e47e33264516`; integration commit is `071c55bf4a9f606eea7603ff3946a52965b2e774`. Its ZIP is 526898 bytes, SHA-256 `23d90f50a19494d411f071864dd40122bcc8ef47468d5b949e669cc1b0f99154`.

Native live view runs in Home Assistant's player when `webrtc_relay` is set to boolean `true` and the add-on is restarted; the integration selects it automatically. The option defaults to `false`; false, absent and non-boolean values override inherited relay enablement to zero. Image command-session keepalive stays 29000 ms independently. Update both the add-on and integration, and turn off Preload camera stream for battery cameras.

This refresh includes the battery-camera stream fix, floodlight late-reply handling with bounded automatic state correction, supported S1 camera sirens, standard doorbell ring events and faster live-view admission. A slow camera may fail at 15 seconds on its first live-view attempt; retry. Doorbell presses may arrive more than once, and live view takes a few seconds to release. Experimental status remains.

The overlay uses the exact immutable experimental.4 digest used by review.9, rather than the earlier candidate's experimental.5 base. The complete code overlay includes the later fixes; native, Go, OS and launcher dependencies are inherited. Configurable startup and release/source metadata intentionally differ from review.9. Full image equivalence and physical-device acceptance are not asserted.

Current source/license records replace stale inherited records in /app, its SDK package and /usr/share/licenses/eufy. Historical base recipe/source chain remains preserved; current recipe/manifest is installed separately under /recipe/experimental6. Trial image results are recorded separately. Release assets and registry image are independently verified. Installation, exact-image hardware, HA/HACS and soak acceptance remain separate. No package installation occurs in this overlay.

Verified runtime/source release: https://github.com/genomez/ha-eufy-sdk-addon/releases/tag/s1-runtime-0.4.1.experimental.6

Verified companion integration release: https://github.com/genomez/ha-eufy-sdk/releases/tag/0.3.1-s1.experimental.6
