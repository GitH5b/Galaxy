# Click on Frames

Click on Frames is a Geode mod for Geometry Dash focused on responsive input
and consistent gameplay simulation across display refresh rates.

## Features

- **Click on Frames:** applies keyboard and mouse button changes directly when
  the game input handler receives them.
- **High-rate physics:** optionally substeps gameplay updates at 120, 240, or
  360 Hz. Disable it to return to the game's native update behavior.
- **Crazy Mode:** optionally removes the per-frame cap on physics catch-up
  steps while retaining the selected 120-360 Hz rate. Disabled by default;
  long frame stalls can cause severe CPU spikes or freezes.
- **VSync and frame pacing:** optional VSync on Windows and macOS, plus a
  configurable frame-pacing target.
- **Intel texture optimizer:** optionally uses nearest-neighbor filtering on
  Windows Intel GPUs with OpenGL 4.3+, which may look more pixelated.
- **GPU sprite renderer prototype:** an experimental Windows-only compute
  visibility test plus a custom-shader draw path for up to 128 standalone
  standard-shader sprites per physics update. Batched and other-shader sprites
  stay on the vanilla path; this prototype is not yet a performance
  optimization.
- **Expanded Input Dev Mode:** reports frame and physics timing, enabled
  display/physics options, GPU/driver details, node and visibility counts,
  custom sprite draws, and probe timings.
- **Edge-jump grace:** optionally accepts one jump press shortly after leaving
  the ground. It is off by default and configurable from 40-120 ms.
- **Windows physics bypass:** optionally uses the actual frame delta instead
  of the game's modified delta.
- **Input Dev Mode:** displays the physics frame number, held logical button
  IDs for both players, and recent press/release events.

Timing-sensitive levels can behave differently with high-rate simulation; try
the settings that work best for your setup. The Windows-only options are
available only on Windows, and mobile display synchronization is managed by
the operating system.

Download the `.geode` file for your platform from the
[latest release](https://github.com/GitH5b/Galaxy/releases/latest).

## Builds

GitHub Actions builds Windows and Android64 `.geode` artifacts on pushes and
pull requests.
