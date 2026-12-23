# Smitty's Hub (DadHub7) Wi-Fi updates

The display checks `manifest.json` on this repo over HTTPS from any Wi-Fi.
If `version` is newer than the one running, it downloads `url` and verifies `sha256`.

Manifest format: {"version":"1.0.8","url":"https://.../DadHub7-v1.0.8-app.bin","sha256":"<64 hex>"}
