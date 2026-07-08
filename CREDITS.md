# Credits

This fork builds on community work for local Govee BLE control in Home Assistant.

## Original project

- **[Beshelmek/govee_ble_lights](https://github.com/Beshelmek/govee_ble_lights)** — original *Govee BLE Light Advanced* integration (MIT)

## Forks and patches incorporated

| Contributor | Source | What we used |
|-------------|--------|--------------|
| **Laserology** | [Laserology/govee_ble_lights](https://github.com/Laserology/govee_ble_lights) | Base codebase, `H6125.json`, rewritten `govee_ble.py` |
| **algrym (A. J. Wright)** | [PR #90](https://github.com/Beshelmek/govee_ble_lights/pull/90) / [govee-ble-h617a](https://github.com/algrym/govee-ble-h617a) | BLE adapter connect lock for grouped / multi-strip control |
| **SteveTheKiller** | [PR #86](https://github.com/Beshelmek/govee_ble_lights/pull/86) | Non-blocking config model list loading |
| **ark626** | [Issue #42](https://github.com/Beshelmek/govee_ble_lights/issues/42) | H6125 colour mode `0x0d`, percent brightness, simple scene codes |
| **egold555 / BeauJBurroughs** | [Govee-Reverse-Engineering H6127](https://github.com/egold555/Govee-Reverse-Engineering/blob/master/Products/H6127.md) | H612x protocol reference |
| **gyula-s** | [PR #84](https://github.com/Beshelmek/govee_ble_lights/pull/84) | Segmented model list (upstream) |
| **ex-nerd** | [PR #74](https://github.com/Beshelmek/govee_ble_lights/pull/74) | Scene regex fix (upstream) |
| **carlocardella** | [PR #62](https://github.com/Beshelmek/govee_ble_lights/pull/62) | API effect feature check (upstream) |
| **Daniel15** | [PR #55](https://github.com/Beshelmek/govee_ble_lights/pull/55) | Installation docs pattern |
| **Jaano** | [govee_lights](https://github.com/Jaano/govee_lights) | Multi-packet scene upload |
| **Rombond / cralex96** | Community forks | H617A/C patches (via Laserology) |

## Maintained by

- **[JoeyGE0/govee_ble_lights](https://github.com/JoeyGE0/govee_ble_lights)** — H6125/H6126 support, grouped-strip reliability, community PR merge

Please support the original authors. If Beshelmek or Laserology resume maintenance, consider switching back or contributing fixes upstream.
