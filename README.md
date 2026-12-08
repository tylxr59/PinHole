<p align="center">
  <img src="logo_144x144.png" alt="PinHole logo" width="96" height="96">
</p>

<h1 align="center">PinHole</h1>

<p align="center">
  Check your Frigate, UniFi Protect, go2rtc, or JPEG security cameras from a Pebble Time 2.
</p>

<p align="center">
  <a href="https://apps.repebble.com/789d24302fcd416ab4f68cf4">Pebble Appstore</a> ·
  <a href="https://github.com/tylxr59/PinHole/releases/latest">Latest release</a> ·
  <a href="LICENSE">MIT License</a>
</p>

---

PinHole is built for quick wrist checks without pulling out your phone. Flip through cameras with the hardware buttons, refresh with SELECT, and keep the previous frame on screen while the next JPEG snapshot loads. Your paired phone connects straight to your camera server with no external proxy or cloud middleman. (Still JPEG snapshots only; RTSP, MJPEG, and live video streams aren't supported.)

<p align="center">
  <img src="pebble_screenshot.png" alt="PinHole showing a camera snapshot on Pebble Time 2" width="300">
</p>

## Quick start

Requires a Pebble Time 2 (`emery`) and a JPEG snapshot endpoint reachable from your paired phone.

1. Install **PinHole** from the [Pebble Appstore](https://apps.repebble.com/789d24302fcd416ab4f68cf4) or download the `.pbw` from [Releases](https://github.com/tylxr59/PinHole/releases/latest).
2. Open PinHole settings in the Pebble phone app and pick your system:
   - **Frigate:** Use your authenticated HTTPS URL (typically port `8971` with a certificate your phone trusts) and a dedicated viewer account under **Frigate account**. On an isolated LAN, unauthenticated port `5000` also works (never expose port `5000` outside a trusted network).
   - **UniFi Protect:** Create an API key in UniFi Site Manager (**Settings → API Keys**), choose **X-API-Key**, and enter either your local console URL (`https://<console>`) or cloud connector URL (`https://api.ui.com/v1/connector/consoles/<console-id>`) plus each camera's Protect ID.
   - **go2rtc / Custom URL:** Enter your go2rtc base URL and stream alias, or paste a full HTTP(S) snapshot URL per camera.
3. Save and press **SELECT** on the watch. (Unauthenticated cameras can be previewed in settings; authenticated ones must be tested from the watch since the settings webview can't attach auth headers.)

## Controls

- **UP / DOWN:** Previous or next camera and fetch a fresh frame.
- **SELECT:** Refresh the current camera.
- **BACK:** Exit the app.

## Privacy and troubleshooting

Camera settings and credentials stay in your phone's Pebble companion local storage and are never sent to the watch or any third-party server. Self-signed HTTPS certificates must be trusted by your phone; PinHole can't bypass TLS errors.

- **Can't connect / `TIMEOUT`:** Make sure the Pebble app has **Internet** (or **Local network**) permission for PinHole, and test unauthenticated URLs directly in your phone's browser.
- **`AUTH FAILED` / `HTTP 401` / `403`:** Check your credentials, API key, or camera permissions.
- **`JPEG DECODE FAILED`:** The endpoint returned something other than a decodable JPEG (often an HTML login redirect or error page).

## License

MIT. See [LICENSE](LICENSE). The vendored JPEG decoder is derived from `jpeg-js` under Apache-2.0 (see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)).
