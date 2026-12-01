# tests/

Run with `pytest` (Python 3.14, `pytest-homeassistant-custom-component` pinned in `requirements_dev.txt`; it pins the HA version too).

## Fixtures (`conftest.py`)
- `mock_client` patches `TrueNASClient` in both `__init__` and `config_flow` with an autospec mock fed from `fixtures/*.json`. Change behaviour per test via `mock_client.<method>.return_value` / `.side_effect`.
- `mock_config_entry` – entry with `unique_id=HOST_ID` and `ENTRY_DATA`.
- `fixtures/*.json` mirror real TrueNAS 25.04 responses; `reporting_realtime.json` is the `fields` of a `reporting.realtime` event. Keep them realistic — prefer capturing real payloads over inventing fields.

## Files
- `test_client.py` – real client against `FakeTrueNAS`, an in-process aiohttp JSON-RPC server on 127.0.0.1 (needs the `socket_enabled` fixture). Extend `FakeTrueNAS.responses` for new methods (unknown ones get JSON-RPC -32601, which is how 25.04 answers `update.status`); `core.subscribe` replies with the first frame from `events[collection]` (deny one with `denied_collections`); `junk` (frames sent before the next reply, build them with `event()`) and `raw_errors` (malformed error payloads) exercise the client's handling of bad server messages.
- `test_config_flow.py` – user/reauth/options flows; `async_setup_entry` is patched out.
- `test_init.py` – setup, entity states, dynamic pools/apps, coordinator error paths, diagnostics.

## Gotchas
- `test_client.py`'s autouse `drop_closed_ws_heartbeats` works around aiohttp 3.14.5 re-arming the heartbeat timer of a WebSocket after `close()` (harmless, but `verify_cleanup` fails on it). Drop it once aiohttp fixes that.
- Look up devices with `async_get_device_by_identifier(identifier, entry_id)`; `async_get_device` is deprecated and raises in tests.
- After `async_fire_time_changed`, use `hass.async_block_till_done(wait_background_tasks=True)` — coordinator refreshes run as background tasks (see `_tick`).
- Entity ids derive from the device name + translated entity name: host `truenas` → `sensor.truenas_cpu_usage`; child devices `truenas Pool tank` → `sensor.truenas_pool_tank_status`, `truenas Apps` → `sensor.truenas_apps_plex_state`, `truenas Data protection` → `sensor.truenas_data_protection_rsync_…`, `truenas Network` → `sensor.truenas_network_enp5s0_download`, `truenas Services` → `binary_sensor.truenas_services_smb`; the update entity is `update.truenas_update`.
