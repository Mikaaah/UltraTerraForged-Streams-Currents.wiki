[← Guide home](https://github.com/Mikaaah/UltraTerraForged-Streams-Currents/wiki) · [Project](https://github.com/Mikaaah/UltraTerraForged-Streams-Currents) · [Get help](https://github.com/Mikaaah/UltraTerraForged-Streams-Currents/issues)

# Getting Started

## Requirements

### Versions and dependencies

| Component | Version |
| --- | --- |
| Minecraft | 1.21.1 |
| NeoForge | 21.1.219 or later within 21.1.x |
| Java | 21 |
| UltraTerraForged | 1.0.2+1.21.1 |
| Streams Reflowing | 2.15.2 |

Install the add-on alongside both original mods on the client and server.

## Installation

Install UltraTerraForged, Streams Reflowing and this adapter in the `mods` folder of your **client and dedicated server**. Both sides should have matching versions.

## Setup

Use an UltraTerraForged Overworld with **winding rivers or raised water enabled**. At least one is required for the native river paths used by the adapter.

Keep these settings enabled in `config/streamsreflowing.properties`:

```properties
vanillaWaterFlow=true
flowVanillaRivers=true
```

The operator command `/utfstreams status` reports whether the adapter is active. Currents become available as Streams prepares its flow grids.

## Next steps

- [Features & Behavior](https://github.com/Mikaaah/UltraTerraForged-Streams-Currents/wiki/Features-and-Behavior) — what the adapter does.
- [Configuration & Commands](https://github.com/Mikaaah/UltraTerraForged-Streams-Currents/wiki/Configuration-and-Commands) — settings and diagnostics.
- [Compatibility & Limitations](https://github.com/Mikaaah/UltraTerraForged-Streams-Currents/wiki/Compatibility-and-Limitations) — what this add-on does not fix.

[← Wiki Home](https://github.com/Mikaaah/UltraTerraForged-Streams-Currents/wiki/Home)
