# AGENTS.md

## Stack

Pebble Time 2 (`emery`) watchapp: native C UI and bitmap rendering (`src/c/`) + PebbleKitJS settings, HTTP fetch, JPEG decode, and `GColor8` quantization (`src/pkjs/`).

## Commands

```sh
npm ci
npm test              # snapshot source, auth, sequence, and release-notes tests
npm run build         # writes build/PinHole.pbw
npm run clean
npm run install:emery # emulator with --vnc
pebble install --phone <phone-ip>
npm run --silent release:notes -- <version>
```

## Conventions and pitfalls

- **Target platform.** `emery` only.
- **ES5 compatibility in vendored JPEG decoder.** `src/pkjs/vendor/` contains a `jpeg-js` derivative kept ES5-compatible for Pebble's older webpack toolchain. Keep Apache-2.0 attribution intact in `THIRD_PARTY_NOTICES.md`.
- **Sequence guards and no blank frames.** Watch requests include `RequestSeq`/`FrameSeq`; ignore stale sequence numbers and keep the previous frame displayed until a full new frame is received and copied into the runtime bitmap.
- **Auth & preview split.** Unauthenticated camera previews in the settings page use browser `<img>` loading (avoiding CORS issues). Authenticated cameras cannot attach Basic/Bearer/`X-API-Key` headers in an `<img>`, so they are validated from the watch after saving. Frigate account auth logs into `/api/login`, retains the session cookie, and retries once on HTTP 401.
- **Legacy settings migration.** Startup must keep migrating older go2rtc `{name, stream}` lists and fixed-slot camera configs to the current `CameraList` format.
- **Provider URL presets:**
  - go2rtc: `<base>/api/frame.jpeg?src=<stream>&w=200`
  - Frigate: `<base>/api/<camera>/latest.jpg?height=172`
  - UniFi: `<base>/proxy/protect/integration/v1/cameras/<id>/snapshot`

## Releases

1. Bump `version` in `package.json`, update `CHANGELOG.md`, and run `npm run clean && npm ci && npm test && npm run build`.
2. Smoke-test `build/PinHole.pbw` on device or emulator (settings save, camera list, SELECT refresh, UP/DOWN switch, previous frame stays visible during refresh).
3. Push a matching `v<version>` tag. CI runs tests, builds the PBW, and creates a GitHub Release using the matching `CHANGELOG.md` section plus generated notes.
4. To rebuild an existing tag, trigger **Actions → Release PBW → Run workflow** with that tag. Never reuse tags for new code.
