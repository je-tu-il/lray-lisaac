# lray — Hyper-optimized parallel 3D Raytracer in LisaacΩ

**lray** renders a **1920×1080 Full HD** 3D scene (spheres, checkerboard ground, diffuse + specular lighting, sky gradient) across **8 active workers** using LisaacΩ's **COP (`-cop`)** actor model, `float32` arithmetic, 5-multiplication `pow32`, and AVX2 auto-vectorization.

---

## Visual Performance Comparison (1920×1080 Full HD Render + 6.2 MB Disk Write)

```text
Render Time (ms) — Lower is better
──────────────────────────────────────────────────────────────────────
lray -cop (8 workers, f32)  ██                                         56.9 ms  [36.4M pixels/sec]
lray -cop (initial f64)     ███                                        67.7 ms  [30.6M pixels/sec]
Pure Python (typical CPU)   ████████████████████████████████████  ~30,000+ ms  [~500x slower]
```

| Renderer | Resolution | Time (incl. 6.2 MB PPM write) | Throughput |
| :--- | :---: | :---: | :---: |
| **`lray -cop` (`float32` + `-ffast-math`)** | **1920×1080** | **56.9 ms** | **36.4 M pixels/s** |
| **`lray -cop` (initial `Real64`)** | 1920×1080 | 67.7 ms | 30.6 M pixels/s |

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lray\lray.li -cop -hyper_boost -cc_option "-march=native -ffast-math" -q
.\projects\lray\lray.exe
```
