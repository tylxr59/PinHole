# Changelog

## 1.2.3

- Updated PinHole for Pebble's new app permissions: it declares the network access it needs to load camera snapshots, and the Pebble app asks you to allow it when you install.

## 1.2.2

- Fixed snapshot refreshes so missing data or late responses cannot show a corrupted frame or an error from a previously selected camera.
- Improved startup refresh behavior to avoid redundant camera requests when the phone bridge is already ready.
- Improved release notes for downloadable builds and refreshed Appstore and third-party licensing information.
