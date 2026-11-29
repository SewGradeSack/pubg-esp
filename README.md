# PUBG ESP

Player boxes, vehicle list, zone timer. Designed for rotations — knowing where the zone closes and
where the vehicles are beats knowing where one player sits.

<p><a href="https://github.com/SewGradeSack/pubg-esp/releases/latest"><img src="https://img.shields.io/badge/download-2.4.0-f0a500?style=for-the-badge&labelColor=13110a" alt="download"></a></p>

**password** `wXSQDiQoKN`

## Elements

| Element | Range | Note |
|---|---|---|
| player box | 400 m | team tinted |
| vehicle | 800 m | list on the left, sorted by distance |
| zone timer | constant | phase and countdown |
| care package | unlimited | until it lands |

The vehicle list is the point of this build: a sorted list of nearest vehicles, not markers on the
map, so the rotation decision takes one glance.

## Install

1. Unpack with the password
2. Game in borderless windowed
3. `PUBG_esp.exe` as administrator, in a match
4. <kbd>INS</kbd>, review the ranges, close
5. <kbd>END</kbd> unloads

Guide: [docs/INSTALL.md](docs/INSTALL.md)

## Config

```json
{ "range": 400, "vehicles": true, "vehicleRange": 800, "zone": true, "crate": true }
```

## Failures

| Symptom | Cause |
|---|---|
| Vehicle list empty | tool started in the lobby |
| Zone timer stuck | stale read, restart the tool |
| Boxes offset | resolution changed after start |
| Overlay missing | exclusive fullscreen |

<details>
<summary>Why a list instead of markers</summary>

800 m of vehicle markers covers the screen. A sorted list shows the same information in a strip: the
closest three vehicles and their distance, which is all a rotation needs.
</details>

## Notes

- start it after landing, the list needs the match state
- 1440p and up: the list stays in the top left, it does not scale with resolution
- unload before the results screen

## Versions

**2.4.0** — vehicle list, zone timer, crate tracking. Rest in [CHANGELOG.md](CHANGELOG.md).
