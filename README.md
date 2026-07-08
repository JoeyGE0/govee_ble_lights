# Govee BLE Lights (Community Fork)

![Home Assistant](https://img.shields.io/badge/home%20assistant-%2341BDF5.svg?style=for-the-badge&logo=home-assistant&logoColor=white)
[![hacs](https://img.shields.io/badge/HACS-Custom-blue.svg?style=for-the-badge)](https://github.com/hacs/integration)

Community-maintained fork of the abandoned [Beshelmek/govee_ble_lights](https://github.com/Beshelmek/govee_ble_lights) integration, with patches from [Laserology](https://github.com/Laserology/govee_ble_lights) and unmerged community PRs.

**See [CREDITS.md](./CREDITS.md) for full attribution.**

## Why this fork?

The original repo has not been updated since mid-2025. This fork adds:

- **H6125 / H6126** support (colour, brightness, scenes)
- **Grouped light reliability** — adapter connect lock + per-entity command lock
- **Non-blocking** model list loading
- **Simple + dynamic scenes** — H612x preset scenes use one-byte codes; animated scenes use multi-packet upload

## Tested models (this fork)

| Model | On/Off | Brightness | Colour | Scenes | Groups |
|-------|--------|------------|--------|--------|--------|
| **H6125** | ✅ | ✅ (percent) | ✅ | ✅ | ✅ |
| **H6126** | ✅ | ✅ (percent) | ✅ | ✅* | ✅ |

\*H6126 uses the H6125 scene catalogue until a device-specific JSON is captured.

Many other models from the upstream/Laserology list may still work — see `config.json`.

## Installation (HACS)

1. **HACS** → three-dot menu → **Custom repositories**
2. Add `https://github.com/JoeyGE0/govee_ble_lights` as type **Integration**
3. Install **Govee BLE Lights (Community Fork)** and restart Home Assistant

## Configuration

1. **Settings → Devices & Services → Add Integration**
2. Search **Govee BLE Lights**
3. Pick your discovered strip and select **H6125** or **H6126**

Requires Bluetooth on the HA host or a working [Bluetooth proxy](https://www.home-assistant.io/integrations/bluetooth/).

## Troubleshooting

- **Colour does nothing** — confirm you selected the correct model (H6125 vs H6126).
- **Grouped strips misbehave** — update to v0.2.0+ (connect locking). Avoid grouping more than 2–3 BLE strips on one adapter.
- **Logs** — Settings → System → Logs; filter for `govee`.

## License

MIT — see [LICENSE](./LICENSE). Original work © Beshelmek and contributors listed in [CREDITS.md](./CREDITS.md).
