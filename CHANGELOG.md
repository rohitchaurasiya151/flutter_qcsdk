## 0.0.3

* Added `GlassesMediaDownloader` on iOS for reliable direct Wi-Fi media transfer with multi-file retry handling and manifest verification.
* Added media download progress, status, and completion streams across iOS and Flutter.
* Added `getDeviceMode` to query the current spectacles operating mode on iOS.
* Shared BLE peripherals and broadcast events across multiple plugin instances on iOS.
* Added iOS simulator support via conditional compilation of native SDK code and frameworks.
* Fixed Opus to PCM audio decoding on Android and BLE disconnection/RSSI handling on iOS.

## 0.0.2

* Added detailed iOS and Android platform setup instructions in README.md.

## 0.0.1

* Initial release of the Flutter QCSDK bridge.
* Supports BLE device scanning, connection management, battery status, media file synchronization, AI chat interface, and Wi-Fi OTA firmware upgrades.
