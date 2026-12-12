# Circle V3D — Bare-Metal Vulkan 1.3 & OpenGL ES 3.1 / OpenGL for Raspberry Pi 4 & 5

*(Versión en español: [README.es.md](README.es.md))*

`addon/v3d` brings full hardware-accelerated 3D graphics (**Vulkan 1.3**, **OpenGL ES 3.1**, **OpenGL**, and **EGL 1.5**) to bare-metal [Circle](https://github.com/rsta2/circle) applications on **Raspberry Pi 4 / Pi 400 (BCM2711, V3D 4.2)** and **Raspberry Pi 5 (BCM2712, V3D 7.1)** — with no Linux kernel, no display server, and no LLVM dependency.

Instead of re-implementing a custom shader compiler from scratch, this addon provides a native bare-metal V3D kernel driver (`CV3DDevice`) and a lightweight `libdrm` / syncobj / PRIME / POSIX bridge that links upstream **Mesa `v3dv` (Vulkan 1.3)** and **Mesa Gallium `v3d` (OpenGL ES 3.1 / OpenGL)** statically directly into the Circle AArch64 kernel image.

---

## Status

| Target / Subsystem | Status | Notes |
|---|---|---|
| **Pi 4 / Pi 400 (V3D 4.2, AArch64)** | **Verified on real hardware (Pi 400)** | MMU, BOs, GIC IRQs, BCL/RCL, TFU mipmaps, 0 MMU faults |
| **Pi 5 (V3D 7.1, AArch64)** | **Compile-verified (0 warnings)** | Full V3D 7.1 register/packet support; awaiting Pi 5 hardware test |
| **Vulkan 1.3 (`v3dv` + Circle WSI)** | **Verified on Pi 400** | Static 215-entrypoint loader, zero-copy double-buffered `VK_KHR_swapchain` |
| **OpenGL ES 3.1 / OpenGL (`v3d` + Circle EGL 1.5)** | **Verified on Pi 400** | On-device GLSL ES 3.00 → NIR → VIR → QPU (~47 ms), zero-copy scanout, hardware TFU mipmaps |
| **Performance Monitor HUD (`CV3DPerfHud`)** | **Verified on Pi 400** | Tear-free FPS, 1% min, CPU/GPU ms, ARM/V3D MHz, SoC °C, RAM, MMU faults, 64-frame sparkline |
| **5-Scene Portable Benchmark (`bench/`)** | **Verified on Pi 400 (Bare-Metal & Linux)** | Identical `bench_core.cpp` compiled for Circle and Linux (DRM/GBM & X11) |

---

## Architecture

```
+-------------------------------------------------------------------+
|  Application (Standard <vulkan/vulkan.h> or <EGL/egl.h>+<GLES3>)  |
+-----------------------------+-------------------------------------+
|  addon/v3d/vulkan/          |  addon/v3d/gl/                      |
|  Circle Vulkan 1.3 loader   |  Circle EGL 1.5 + Mesa Gallium glue |
|  & zero-copy WSI swapchain  |  (v3d_egl_circle, v3d_gl_mesa_glue) |
+-----------------------------+-------------------------------------+
|  Static Mesa 27 (no LLVM) — built via scripts/build-mesa.sh       |
|  libvulkan_broadcom.a (v3dv) | libmesa_v3d_gl.a (Gallium v3d+GLSL)|
+-------------------------------------------------------------------+
|  addon/v3d/drm_shim/ + addon/v3d/mesa/  (libv3d_mesa_bridge.a)    |
|  drmIoctl, drmSyncobj (binary+timeline), PRIME FD, POSIX/TLS shim |
+-------------------------------------------------------------------+
|  addon/v3d/  (libv3d.a) — Native Bare-Metal V3D Driver            |
|  CV3DDevice: V3D 4.2/7.1 MMU, BOs, GIC IRQs, BCL+RCL/TFU/CSD, HUD |
+-------------------------------------------------------------------+
|  Circle (AArch64 bare-metal runtime + CBcmFrameBuffer + USB HID)  |
+-------------------------------------------------------------------+
```

### Core Circle Change (`circle.ld`)

Mesa's `glapi` uses ELF Variant I Thread-Local Storage (`.tdata` + `.tbss`). AArch64 `ld` requires `.tbss` to be placed immediately after `.tdata` before `.bss`. The only modification outside `addon/v3d/` is a 6-line section-order fix in `circle.ld`.

---

## Real Hardware Benchmark: Bare-Metal vs Linux (Raspberry Pi 400)

Measured on the **exact same Raspberry Pi 400** (`V3D 4.2.14.0`, `ARM 1800 MHz`, `V3D 500 MHz`) at identical **`1920×1080@32`** resolution (`disable_overscan=1`), **VSync OFF**, **HUD OFF**, running the exact same [bench/bench_core.cpp](bench/bench_core.cpp) (0.5 s warmup + 5.0 s measured per scene):

- **Circle Bare-Metal:** OpenGL ES 3.1 Mesa `27.0.0-devel` (`5719eb72fd`), zero-copy linear double-buffered scanout, synchronous flush per frame, `0` MMU faults.
- **Raspberry Pi OS (Debian 13 Trixie arm64, kernel `6.18.60`):** OpenGL ES 3.1 Mesa `26.2.7`, direct DRM/KMS + GBM console (no X11/Wayland compositor), `performance` CPU governor, asynchronous 3-buffer UIF-tiled scanout.

| Scene | Circle Bare-Metal (1080p) | Linux DRM/KMS (1080p) | Comparison |
|---|---:|---:|---|
| **S1: DrawCalls** *(256 lit cubes)* | `144.3 FPS` (`1%L 120.9`)<br>**`CPU 1.14 ms`** · `GPU 5.67 ms` | `179.9 FPS` (`1%L 168.9`)<br>`CPU 1.27 ms` · `GPU 4.29 ms` | **−10.2% CPU time** in Bare-Metal; Linux async pipelining + UIF scanout leads total FPS |
| **S2: HighPoly** *(65,536-tri torus knot)* | `69.2 FPS` (`1%L 55.0`)<br>**`CPU 0.05 ms`** · `GPU 14.28 ms` | `76.3 FPS` (`1%L 62.8`)<br>`CPU 0.09 ms` · `GPU 13.02 ms` | **−44% CPU time** in Bare-Metal; 90.7% of Linux FPS |
| **S3: Fillrate** *(8× alpha mip quads)* | `13.1 FPS` (`1%L 12.8`)<br>`CPU 0.12 ms` · `GPU 76.14 ms` | `13.6 FPS` (`1%L 13.5`)<br>`CPU 0.09 ms` · `GPU 73.56 ms` | **96.3%** of Linux (linear vs UIF-tiled scanout) |
| **S4: FragALU** *(2-light 3-oct FBM)* | `8.6 FPS` (`1%L 8.5`)<br>`CPU 0.14 ms` · **`GPU 115.34 ms`** | `8.7 FPS` (`1%L 8.7`)<br>`CPU 0.07 ms` · **`GPU 115.14 ms`** | **`99.8%` identical** — proves full 100% native V3D QPU throughput |
| **S5: GameScene** *(Terrain + 36 cubes + sky)* | `55.5 FPS` (`1%L 52.2`)<br>**`CPU 0.24 ms`** · `GPU 17.66 ms` | `57.3 FPS` (`1%L 56.5`)<br>`CPU 0.29 ms` · `GPU 17.16 ms` | **−17% CPU time**, **96.9%** of Linux FPS |
| **Composite Score** *(GeomMean FPS × 10)* | **`362.6 pts`** | **`392.1 pts`** | **92.5%** of Linux (with sync 2-buf linear vs async 3-buf UIF) |
| **SoC Temperature** | **`28.2 – 30.1 °C`** | `34.1 – 35.1 °C` | **~5 °C cooler** (no OS background tasks) |
| **Cold Boot to 3D** | **`< 1 s`** | `~18 s` | **~18× faster boot** |

---

## Directory Layout

- `addon/v3d/` — Native V3D 4.2/7.1 driver (`v3d_device.{h,cpp}`, `v3d_regs.h`, `v3d_uapi.h`, `v3d_rcl.{h,cpp}`, `v3d_perf_hud.{h,cpp}`)
- `addon/v3d/drm_shim/` — Bare-metal `libdrm`, `drmSyncobj`, PRIME FD, minimal POSIX compat headers, and host unit test (`test_drm_shim.cpp`)
- `addon/v3d/mesa/` — POSIX/TLS shim (`v3d_posix_shim.cpp`), Meson cross-file template (`circle-aarch64.ini.in`), compiler wrappers, and `patches/0001-circle-baremetal-v3dv-static.patch`
- `addon/v3d/vulkan/` — Static Vulkan 1.3 C loader generator (`gen_vk_loader.py`) & zero-copy Circle WSI swapchain (`v3d_vk_wsi.cpp`)
- `addon/v3d/gl/` — Bare-metal EGL 1.5 (`v3d_egl_circle.cpp`) & Gallium `v3d` C11 glue (`v3d_gl_mesa_glue.c`)
- `addon/v3d/sample/` — Hardware bring-up & V3D self-test
- `addon/v3d/sample_vk/` — Vulkan 1.3 rotating triangle
- `addon/v3d/sample_vk3d/` — Vulkan 1.3 5× 3D lit cubes with zero-copy swapchain
- `addon/v3d/sample_gl3d/` — OpenGL ES 3.1 5× 3D lit cubes with USB keyboard/mouse & Perf HUD
- `addon/v3d/bench/` — Portable 5-scene OpenGL ES 3.0 benchmark (`bench_core.{h,cpp}`, `circle/`, `linux/`)
- `addon/v3d/scripts/` — `build-mesa.sh`, `make-sd-image.sh`, `update-sd.sh`

---

## Building from Scratch

### 1. Prerequisites & Circle Build Configuration (`Config.mk` + `Config2.mk`)

- An `aarch64-none-elf-` bare-metal GCC toolchain (`./configure -r 4 -p aarch64-none-elf-` for Pi 4/400, or `-r 5` for Pi 5; sets `PREFIX64`, `AARCH = 64`, `RASPPI` in `Config.mk`)
- Host tools: `git`, `meson`, `ninja`, `pkg-config`, `bison`, `flex`, `python3` with `mako` and `pyyaml`
- Create `Config2.mk` in the Circle root directory (automatically included by `Rules.mk`, not overwritten by `./configure`, and gitignored) **before** building `lib/`:

```makefile
# Persistent Circle build overrides for V3D + Mesa
# - KERNEL_MAX_SIZE=32 MiB: statically linked Mesa kernels exceed Circle's 2 MiB default
# - KERNEL_STACK_SIZE=2 MiB: needed by Mesa's NIR/VIR shader compiler
# - DEPTH=32: native 32-bit XRGB8888 HDMI framebuffer
# - GC_SECTIONS=1: strip unused Mesa code/data sections
DEFINE += -DKERNEL_MAX_SIZE=0x2000000 -DKERNEL_STACK_SIZE=0x200000 -DDEPTH=32
GC_SECTIONS = 1
```

*(If Circle's `lib/` was already built before creating `Config2.mk`, run `make -C lib clean` so `startup64.S` and `memory64.cpp` are rebuilt with the updated `KERNEL_MAX_SIZE` and `KERNEL_STACK_SIZE`.)*

### 2. Fetch, Patch, and Build Static Mesa (`v3dv` + Gallium `v3d`)

```bash
./addon/v3d/scripts/build-mesa.sh
```

This checks out Mesa at pinned commit `5719eb72fd` into `../mesa-v3d`, applies `addon/v3d/mesa/patches/0001-circle-baremetal-v3dv-static.patch`, and produces:
- `../mesa-v3d-build/src/broadcom/vulkan/libvulkan_broadcom.a` (Vulkan 1.3)
- `../mesa-v3d-gl-build/libmesa_v3d_gl.a` (OpenGL ES 3.1 / OpenGL + GLSL compiler)

*(Run `./addon/v3d/scripts/build-mesa.sh --help` for custom paths or `--python` virtualenv.)*

### 3. Build Circle Base Libraries & V3D Addon

```bash
make -C lib -j"$(nproc)"
make -C lib/usb -j"$(nproc)"
make -C lib/input -j"$(nproc)"
make -C lib/fs -j"$(nproc)"

make -C addon/v3d -j"$(nproc)"
make -C addon/v3d/mesa -j"$(nproc)"
make -C addon/v3d/vulkan -j"$(nproc)"
make -C addon/v3d/gl -j"$(nproc)"
```

*(When switching `Config.mk` between `RASPPI = 4` and `RASPPI = 5`, run `make -C addon/v3d/mesa clean-bridge` so the shared `drm_shim` objects are rebuilt for the target architecture.)*

### 4. Build Samples & Benchmark

```bash
# OpenGL ES 3.1 5-Scene Benchmark (recommended first test)
make -C addon/v3d/bench/circle -j"$(nproc)"

# OpenGL ES 3.1 5x Lit Cubes demo
make -C addon/v3d/sample_gl3d -j"$(nproc)"

# Vulkan 1.3 5x Lit Cubes demo
make -C addon/v3d/sample_vk3d -j"$(nproc)"
```

### 5. Deploy to SD Card

First-time bootable SD image (or initialize a mounted FAT32 SD partition):

```bash
./addon/v3d/scripts/update-sd.sh \
  --sd /run/media/$USER/disk \
  --pi4-kernel addon/v3d/bench/circle/kernel8-rpi4.img \
  --pi5-kernel addon/v3d/bench/circle/kernel_2712.img
```

*(Tips: add `disable_overscan=1` to `config.txt` for native edge-to-edge `1920×1080` HDMI output. On **Raspberry Pi 5**, add `framebuffer_depth=32` and `framebuffer_ignore_alpha=1` under `[pi5]` in `config.txt` for native 32-bit zero-copy scanout; without them Pi 5 firmware allocates a 16-bit RGB565 framebuffer and `v3d_egl_circle` automatically falls back to software RGB565 conversion.)*

### 6. Run the Companion Linux Benchmark (Raspberry Pi OS)

```bash
cd addon/v3d/bench/linux
make all
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
# Console TTY (stop desktop manager first for DRM master):
./v3d_bench_drm --vsync 0
# Or inside X11/XWayland desktop:
./v3d_bench_x11 --width 1920 --height 1080 --vsync 0
```

---

## Interactive Controls (`bench/circle` & `sample_gl3d`)

- **`B`**: Run full 5-scene auto-benchmark (VSync OFF, HUD OFF) and display on-screen Results Table
- **`1`–`5`** / **`←`** / **`→`** / **`Tab`**: Switch 3D scenes interactively
- **`H` / `F1`**: Toggle Performance Monitor HUD ON/OFF (clean full-screen mode)
- **`V`**: Toggle VSync (`FIFO` 60 Hz ↔ `UNCAPPED`)
- **`T`**: Toggle ARM clock (`MAX` 1800 MHz ↔ `LOW` 600 MHz)
- **`Space`**: Pause / resume animation
- **Mouse left-drag / wheel / right-click (or `R`)**: Orbit, zoom, and reset camera
- **`Ctrl+Alt+Del`**: Clean reboot

---

## Host & QEMU Verification

```bash
# 1. Host unit test for DRM/syncobj/PRIME/BO-sync shim
g++ -std=c++17 -O2 -Wall -Wextra -Werror \
  -I addon/v3d/drm_shim -isystem addon/v3d/drm_shim/include \
  addon/v3d/drm_shim/v3d_drm_shim.cpp addon/v3d/drm_shim/test_drm_shim.cpp \
  -o /tmp/test_drm_shim && /tmp/test_drm_shim

# 2. QEMU raspi4b verification of all 5 GLES3 scenes + TFU mipmaps + RCL packets
make -C addon/v3d/bench/circle clean-all
make -C addon/v3d/bench/circle -j"$(nproc)" EXTRA_DEFS=-DQEMU_V3D_MOCK
timeout 10 qemu-system-aarch64 -M raspi4b \
  -kernel addon/v3d/bench/circle/kernel8-rpi4.img \
  -display none -serial file:/tmp/bench_qemu.log
cat /tmp/bench_qemu.log
```

---

## Future Roadmap

- Asynchronous command submission queue + triple buffering (close the remaining ~8% pipelining gap vs Linux on CPU-heavy draw-call workloads)
- Real Raspberry Pi 5 (`BCM2712` / V3D 7.1) hardware verification
- Optional Vulkan 1.3 backend for the 5-scene benchmark (`bench_vk`)

---

## License

GPL-3.0, matching [Circle](https://github.com/rsta2/circle) and upstream Mesa Broadcom V3D components.
