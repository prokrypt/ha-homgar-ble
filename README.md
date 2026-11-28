# HomGar/RainPoint BLE Thermo-Hygrometer for Home Assistant

Local, cloud-free Home Assistant integration for the Bluetooth-only HomGar / RainPoint / BaldrTherm
**HCS701B** solar thermo-hygrometer and model 327 thermo-hygrometer (the HCS701B advertises as `HG`).

The sensor broadcasts its readings in BLE advertisements, so temperature and humidity come from passive
listening, battery status included. When the sensor's advertisement says it wants a sync (after power-on),
the integration connects for a few seconds, does the same handshake as the HomGar app and sets the sensor's
clock.
No HomGar cloud is needed, and after setup no phone app either.
(The cloud integrations can't help here anyway: readings from Bluetooth-only HomGar sensors stay on the phone.)

## Entities

| Entity | Notes |
|---|---|
| Temperature (°C) | sensor sends °F × 10; converted |
| Humidity (%) | |
| Temperature min / max | sensor's own min/max; disabled by default |
| Humidity min / max | sensor's own min/max; disabled by default |
| Battery (binary sensor) | on = low |
| Battery status | raw HomGar code (0/1 = normal, higher = low); diagnostic, disabled by default |

The firmware version shows on the device page once the sensor has synced (it's only sent during a sync).


## Requirements

- Home Assistant with the **Bluetooth** integration working, and an adapter in range of the sensor:
  a local adapter, or an [ESPHome Bluetooth proxy](https://esphome.io/components/bluetooth_proxy.html) near it.
- Syncs need a **connectable** adapter or proxy (ESPHome proxies with `active: true` are).
- The handshake identifies the sensor as device slot 1 of its HomGar home, which is right when it's the only
  HomGar Bluetooth device there. With several HomGar BLE devices in one home, please open an issue.
- **Nothing else may stay connected to the sensor.** While the phone app or a tool like nRF Connect
  holds a connection, the sensor stops advertising and Home Assistant gets no updates.

## Install

**HACS:** search HACS for **HomGar/RainPoint BLE Thermo-Hygrometer** → download → restart Home Assistant.

If it doesn't show up in the search, add it as a custom repository: HACS → ⋮ → *Custom repositories* →
add `https://github.com/prokrypt/ha-homgar-ble`, category *Integration*, then install as above.

**Manual:** copy `custom_components/homgar_ble` into your HA `config/custom_components/` and restart.

The sensor should then be discovered automatically (*Settings → Devices & services → Discovered*).
If not, add the integration by hand and choose it from the list.

## New sensors

A sensor that was never paired with the HomGar app doesn't send readings yet, only its device ID.
Setting it up offers two ways to pair it:

- **In the HomGar app (recommended).** Pair it there and install any firmware update the app offers,
  then close the app and finish the setup in Home Assistant. Firmware updates only come through the app.
- **From Home Assistant.** The integration does the app's pairing handshake and puts the sensor in a home
  of its own. The sensor then works in Home Assistant right away, but it has had no firmware update, and
  the app can only use it again after a factory reset.

## Tested with

- HCS701B (firmware 14), Home Assistant 2026.10.1, local USB adapter (BlueZ).
- Model 327 (firmware 15), reported working by a user ([#13](https://github.com/prokrypt/ha-homgar-ble/issues/13)).

Other HomGar BLE sensors that advertise the same service UUIDs (`0x01469191`/`0x01479191`, model codes 326/327) may work.
Reports for other models are welcome; include a few advertisement payloads and the values the app shows.

## Protocol

See [docs/PROTOCOL.md](docs/PROTOCOL.md) for the advertisement format and the GATT authentication,
reverse-engineered from the HomGar Android app.

## Development

The tests use [pytest-homeassistant-custom-component](https://github.com/MatthewFlamm/pytest-homeassistant-custom-component).
They cover the advert and report decoding, the model registry, the GATT sync session against a scripted
fake sensor, the config flows and entry setup. New models in `models.py` are checked automatically.

```sh
pip install -r requirements_test.txt
python script/ha_requirements.py > /tmp/ha_requirements.txt
pip install -r /tmp/ha_requirements.txt -c "$(python script/ha_requirements.py --constraints)"
pytest
```

CI runs them against the minimum Home Assistant version and the one pinned in `requirements_test.txt`.
