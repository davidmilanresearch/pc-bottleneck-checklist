# PC Bottleneck Checklist

A practical, measurement-first checklist for finding what limits a PC before buying an upgrade.

## 1. Record a repeatable baseline
- Use the same game scene, settings, resolution and driver for every run.
- Record average FPS, 1% low FPS, frame time, CPU use per core, GPU use, VRAM, RAM use and temperatures.
- Repeat each test at least twice; ignore the first run while shaders compile.

## 2. Read the signals

| Signal | Likely limit | Next check |
|---|---|---|
| GPU near 95-100%, CPU cores below saturation | GPU | Lower resolution or GPU-heavy settings; FPS should rise |
| One/few CPU cores saturated, GPU use drops | CPU or game thread | Lower resolution; if FPS barely changes, CPU limit is likely |
| RAM near capacity with heavy paging | Memory capacity | Close background apps and retest; check committed memory |
| VRAM full with texture streaming stutter | VRAM | Lower texture quality only and compare frame-time spikes |
| Storage at 100% during loading/stutter | Storage | Test the same scene after assets are cached; check drive health |
| Clocks fall as temperature rises | Cooling/power | Log clock speed and temperature together over 10 minutes |

## 3. Change one variable at a time
1. Resolution scale 100% -> 70%.
2. Texture quality one step down.
3. Shadows/reflections one step down.
4. Background applications closed.
5. RAM profile (XMP/EXPO) verified in BIOS and Windows.

Keep a simple table of setting, average FPS, 1% low and worst frame time. Upgrade the part that improves the metric you care about, not the part with the highest single utilization number.

## Related tool
For a quick CPU/GPU pairing estimate to compare against your own measurements, see [PC Bottleneck Calculator](https://pcbottleneckcalc.net/). Treat any calculator result as a starting hypothesis and confirm it with the tests above.

Maintained by David Milan, tech researcher focused on PC hardware, CPU, GPU and RAM bottleneck research. Public contact: info@pcbottleneckcalc.com
