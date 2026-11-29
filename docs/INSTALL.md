# Install

## Need

- Windows 10 22H2 / 11 x64
- borderless windowed
- administrator rights

## Steps

1. Unpack with the README password
2. Game in borderless windowed, land in a match
3. `PUBG_esp.exe` as administrator
4. <kbd>INS</kbd>, set the ranges, close
5. <kbd>END</kbd> unloads

## Config

`config\esp.json`

```json
{ "range": 400, "vehicles": true, "vehicleRange": 800, "zone": true, "crate": true }
```

## Vehicle list

Top left, nearest three with distance. Independent of resolution, does not scale.

## Problems

- List empty: tool started in the lobby, needs a landing
- Zone timer frozen: restart the tool
- Boxes offset: resolution changed mid-session
- Overlay hidden: exclusive fullscreen
