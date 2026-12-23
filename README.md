# earn-e-p1

Async Python library for communicating with [EARN-E](https://earn-e.com) P1 energy meters via UDP.

The EARN-E P1 meter reads a smart meter's P1 port and broadcasts real-time energy data via UDP on the local network. This library listens for those broadcasts and provides parsed device data.

## Installation

```bash
pip install earn-e-p1
```

## Usage

### Persistent listener

For long-running applications (e.g., Home Assistant integrations) that need continuous updates:

```python
import asyncio
from earn_e_p1 import EarnEP1Listener, EarnEP1Device

def on_update(device: EarnEP1Device, raw: dict) -> None:
    print(f"Power: {device.data.get('power_delivered')} kW")
    print(f"Serial: {device.serial}")

async def main() -> None:
    listener = EarnEP1Listener()
    listener.register("192.168.1.100", callback=on_update)
    await listener.start()

    try:
        await asyncio.sleep(3600)  # listen for 1 hour
    finally:
        await listener.stop()

asyncio.run(main())
```

The listener supports multiple devices — call `register()` for each device IP. Packets are demultiplexed by source IP and each device maintains its own merged state.

Several callbacks can be registered for the same IP, each with its own device state. Pass the callback to `unregister()` to remove only that registration:

```python
listener.unregister("192.168.1.100", on_update)
```

Without a callback, `unregister()` removes every registration for the IP.

### Discover devices

Find EARN-E devices on the network:

```python
from earn_e_p1 import discover

devices = await discover(timeout=10)
for device in devices:
    print(f"Found {device.host} (serial: {device.serial})")
```

### Validate a specific host

Check if a specific IP is an EARN-E device:

```python
from earn_e_p1 import validate

# Waits for the ~1 min telegram, which carries the meter's equipment ID.
device = await validate("192.168.1.100")
if device:
    print(f"Confirmed: {device.serial}, meter {device.equipment_id}")
```

### Discover/validate while a listener is running

If a listener is already active, use the instance methods to avoid port conflicts.
Several calls can run at the same time. `listener.stop()` ends pending calls
right away, with the same result as a timeout:

```python
# Discover using the active socket
devices = await listener.discover(timeout=10)

# Validate using the active socket
device = await listener.validate("192.168.1.100")
```

## Data Model

The callback receives two arguments:

- `device` (`EarnEP1Device`) — accumulated device state with merged data from all packets
- `raw` (`dict`) — the raw packet as received

```python
@dataclass
class EarnEP1Device:
    host: str                          # Device IP address
    serial: str | None = None          # Dongle serial (set once from the first packet)
    equipment_id: str | None = None    # Smart meter equipment ID, hex as sent (telegram only)
    model: str | None = None           # Smart meter model
    sw_version: str | None = None      # Firmware version
    manufacturer: str | None = None    # Dongle brand, e.g. EARN-E (newer firmware)
    product: str | None = None         # Dongle product, e.g. P1Dongle (newer firmware)
    data: dict[str, Any] = field(...)  # Merged sensor data from all packets
    seen_packet_types: set[PacketType] = field(...)  # Packet types seen so far
```

The device sends two types of UDP broadcasts:

| Type | Keys | Frequency |
|------|------|-----------|
| Realtime | `serial`, `power_delivered`, `power_returned`, `voltage_l1`, `current_l1` (plus `voltage_l2/l3`, `current_l2/l3` on 3-phase meters) | ~1s |
| Full telegram | `energy_delivered_tariff1/2`, `energy_returned_tariff1/2`, `gas_delivered`, `wifiRSSI`, `serial`, `equipment_id`, `model`, `swVersion`, `manufacturer`, `product` | ~1min |

The library merges all packets into `device.data`, so it always contains the latest value for every key.

Each type always carries every key the meter supports, so a 1-phase meter never sends `voltage_l2`/`voltage_l3` and an electricity-only meter never sends `gas_delivered`. `device.data_complete` becomes `True` once a packet of every type has been seen. From then on `device.data` holds the meter's complete key set, and any key still missing is one this meter does not report.

## Development

```bash
uv sync
uv run prek install
```

The pre-commit hook runs `ruff check` and `ruff format` on every commit. Run `uv run pytest` for the tests.

## License

MIT
