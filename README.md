# lray — Hyper-optimized parallel 3D Raytracer in LisaacΩ

**lray** renders a 1920×1080 Full HD 3D scene across 8 active workers using LisaacΩ's **COP (`-cop`)** actor model, `float32` arithmetic, 5-multiplication `pow32`, and `-hyper_boost -cc_option "-march=native -ffast-math"`.

## Performance

- **1920×1080 Full HD render + 6.2 MB `render.ppm` disk write**: **56.9 ms** (~36.4 million pixels/sec end-to-end).

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lray\lray.li -cop -hyper_boost -cc_option "-march=native -ffast-math" -q
.\projects\lray\lray.exe
```
