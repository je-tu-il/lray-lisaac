# lray — Hyper-optimized parallel 3D Raytracer in LisaacΩ

> [!IMPORTANT]
> **Fair comparison with Rust (2026-12-12).** The earlier figures here (neck-and-neck with Rust) did not use the same algorithm and tuning on both sides. A Rust port with the same kernel, threads and SIMD gives: Lisaac 91 ms vs Rust 108 ms (median of 10 interleaved runs), i.e. **Lisaac 1.18× faster**. Note that the hot path of this project is C written inline in the Lisaac file.
> Details: https://github.com/je-tu-il/lisaac-vs-rust-honest-benchmark

**lray** renders a **1920×1080 Full HD** 3D scene (spheres, checkerboard ground, diffuse + specular lighting, sky gradient) across **8 active workers** using LisaacΩ's **COP (`-cop`)** actor model, `float32` arithmetic, 5-multiplication `pow32`, and AVX2 auto-vectorization.

---

## Visual Performance Comparison (1920×1080 Full HD Render + 6.2 MB Disk Write)

```text
Render Time (ms) — Lower is better
──────────────────────────────────────────────────────────────────────
Rust 1.99 (8 threads -O3)    ██                                         53.4 ms
lray -cop (8 workers, f32)   ██                                         56.9 - 78.2 ms  [old measure, see note above]
lray -cop (initial f64)      ███                                        67.7 ms
Pure Python (typical CPU)    ████████████████████████████████████  ~30,000+ ms
```

| Renderer | Resolution | Time (incl. 6.2 MB PPM write) | Throughput |
| :--- | :---: | :---: | :---: |
| **Rust 1.99 (`std::thread::scope`, 8 threads)** | 1920×1080 | 53.4 ms | 38.8 M pixels/s |
| **`lray -cop` (`float32` + `-ffast-math`)** | **1920×1080** | **56.9 ms** | **36.4 M pixels/s** |

---

## Build & Run

From `Lisaac/`:

```powershell
.\bin\lisaac.exe projects\lray\lray.li -cop -hyper_boost -cc_option "-march=native -ffast-math" -q
.\projects\lray\lray.exe
```
