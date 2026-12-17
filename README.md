# Control Room

See and use your other monitors from the screen in front of you.

Control Room is a small Windows 11 dock with a live thumbnail of every other monitor connected to
your PC. Open one full screen, click it, and work on it without getting up. It is made for screens
you can't easily see or reach: a TV on a wall, an information display, a monitor in the next room.

![A monitor open full screen on the laptop, with the dock at the bottom](docs/focus.png)

## Install

Download `control-room.exe` from the [latest release](https://github.com/HarryBMa/control-room/releases/latest)
and run it. There is nothing to install.

The exe is not signed, so Windows may warn you the first time. Choose **More info**, then
**Run anyway**. Each release is built from this source by
[GitHub Actions](.github/workflows/release.yml).

## Use

1. Click a thumbnail in the dock to open that monitor.
2. Click the picture to take control. The border turns green. Your clicks and scrolling now go to
   that monitor, and typing goes to the window you clicked.
3. Hold `Ctrl+Alt+Shift` to let go.

![Controlling a monitor: green border, and a bar that says how to let go](docs/control.png)

| To | Do this |
|---|---|
| Switch monitor | `1` to `9` |
| Turn the picture a quarter-turn | `R` |
| Close the picture | `Esc`, or right-click it |
| Move the dock | Drag its edge |
| Quit | Right-click the dock |

`1` to `9`, `R` and `Esc` work when you are not controlling a monitor.

## Good to know

- The monitors must be connected to this PC, by cable, dock or wireless display, and set to
  **Extend** in Windows. Control Room does not connect to other computers.
- The dock sits on your main display.
- Monitors rotated in Windows show upright. Use `R` for a screen that is mounted sideways but not
  rotated in Windows. The turn is forgotten when you quit.
- Programs running as administrator ignore your clicks unless Control Room also runs as
  administrator.
- Copy-protected video may show as black.
- Everything on a monitor is shown, notifications included.
- It uses no network and saves no files or settings.

## Build

```
cargo build --release
```

Settings such as the glass style and refresh rate are constants at the top of
[`src/main.rs`](src/main.rs).

## Licence

[MIT](LICENSE)
