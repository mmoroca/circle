# Circle V3D — Vulkan 1.3 y OpenGL ES 3.1 / OpenGL Bare-Metal para Raspberry Pi 4 y 5

*(English version: [README.md](README.md))*

`addon/v3d` añade aceleración 3D completa por hardware (**Vulkan 1.3**, **OpenGL ES 3.1**, **OpenGL** y **EGL 1.5**) a aplicaciones bare-metal de [Circle](https://github.com/rsta2/circle) en **Raspberry Pi 4 / Pi 400 (BCM2711, V3D 4.2)** y **Raspberry Pi 5 (BCM2712, V3D 7.1)** — sin kernel Linux, sin servidor gráfico y sin LLVM.

En lugar de reescribir un compilador de shaders desde cero, este addon aporta un driver nativo bare-metal para la GPU V3D (`CV3DDevice`) y un puente ligero `libdrm` / syncobj / PRIME / POSIX que enlaza estáticamente **Mesa `v3dv` (Vulkan 1.3)** y **Mesa Gallium `v3d` (OpenGL ES 3.1 / OpenGL)** directamente dentro de la imagen del kernel AArch64 de Circle.

---

## Estado actual

| Objetivo / Subsistema | Estado | Notas |
|---|---|---|
| **Pi 4 / Pi 400 (V3D 4.2, AArch64)** | **Verificado en hardware real (Pi 400)** | MMU, BOs, IRQs GIC, BCL/RCL, mipmaps TFU, 0 fallos MMU |
| **Pi 5 (V3D 7.1, AArch64)** | **Compilado sin avisos (0 warnings)** | Soporte completo de registros/paquetes V3D 7.1; pendiente prueba en placa Pi 5 |
| **Vulkan 1.3 (`v3dv` + Circle WSI)** | **Verificado en Pi 400** | Cargador estático de 215 funciones, `VK_KHR_swapchain` zero-copy doble buffer |
| **OpenGL ES 3.1 / OpenGL (`v3d` + Circle EGL 1.5)** | **Verificado en Pi 400** | Compilación en placa GLSL ES 3.00 → NIR → VIR → QPU (~47 ms), scanout zero-copy, mipmaps TFU por hardware |
| **HUD de rendimiento (`CV3DPerfHud`)** | **Verificado en Pi 400** | FPS, mínimo, CPU/GPU ms, ARM/V3D MHz, °C SoC, RAM, fallos MMU y gráfica de 64 frames |
| **Benchmark portable de 5 escenas (`bench/`)** | **Verificado en Pi 400 (Bare-Metal y Linux)** | Mismo `bench_core.cpp` compilado para Circle y Linux (DRM/GBM y X11) |

---

## Arquitectura

```
+-------------------------------------------------------------------+
|  Aplicación (<vulkan/vulkan.h> o <EGL/egl.h> + <GLES3/gl3.h>)     |
+-----------------------------+-------------------------------------+
|  addon/v3d/vulkan/          |  addon/v3d/gl/                      |
|  Cargador Vulkan 1.3        |  EGL 1.5 Circle + puente Gallium    |
|  y swapchain WSI zero-copy  |  (v3d_egl_circle, v3d_gl_mesa_glue) |
+-----------------------------+-------------------------------------+
|  Mesa 27 estático (sin LLVM) — compilado con scripts/build-mesa.sh|
|  libvulkan_broadcom.a (v3dv) | libmesa_v3d_gl.a (Gallium v3d+GLSL)|
+-------------------------------------------------------------------+
|  addon/v3d/drm_shim/ + addon/v3d/mesa/  (libv3d_mesa_bridge.a)    |
|  drmIoctl, drmSyncobj (binario+timeline), PRIME FD, POSIX/TLS shim|
+-------------------------------------------------------------------+
|  addon/v3d/  (libv3d.a) — Driver nativo bare-metal V3D            |
|  CV3DDevice: MMU V3D 4.2/7.1, BOs, IRQs GIC, BCL+RCL/TFU/CSD, HUD |
+-------------------------------------------------------------------+
|  Circle (runtime bare-metal AArch64 + CBcmFrameBuffer + USB HID)  |
+-------------------------------------------------------------------+
```

### Cambio mínimo en el núcleo de Circle (`circle.ld`)

`glapi` de Mesa usa almacenamiento local de hilo ELF Variante I (`.tdata` + `.tbss`). En AArch64, `ld` exige que `.tbss` esté colocada inmediatamente a continuación de `.tdata` (antes de `.bss`). La única modificación fuera de `addon/v3d/` son 6 líneas en `circle.ld` para recolocar `.tbss`.

---

## Benchmark real en hardware: Bare-Metal vs Linux (Raspberry Pi 400)

Medido en la **misma Raspberry Pi 400** (`V3D 4.2.14.0`, `ARM 1800 MHz`, `V3D 500 MHz`) a idéntica resolución **`1920×1080@32`** (`disable_overscan=1`), **VSync OFF**, **HUD OFF**, ejecutando exactamente el mismo [bench/bench_core.cpp](bench/bench_core.cpp) (`0,5 s` de calentamiento + `5,0 s` medidos por escena):

- **Circle Bare-Metal:** OpenGL ES 3.1 Mesa `27.0.0-devel` (`5719eb72fd`), scanout lineal zero-copy en doble buffer, sincronización por frame, `0` fallos de MMU.
- **Raspberry Pi OS (Debian 13 Trixie arm64, kernel `6.18.60`):** OpenGL ES 3.1 Mesa `26.2.7`, consola directa DRM/KMS + GBM (sin compositor X11/Wayland), gobernador `performance`, triple buffer asíncrono con scanout tiled UIF.

| Escena | Circle Bare-Metal (1080p) | Linux DRM/KMS (1080p) | Comparativa |
|---|---:|---:|---|
| **S1: DrawCalls** *(256 cubos iluminados)* | `144,3 FPS` (`1%L 120,9`)<br>**`CPU 1,14 ms`** · `GPU 5,67 ms` | `179,9 FPS` (`1%L 168,9`)<br>`CPU 1,27 ms` · `GPU 4,29 ms` | **−10,2 % tiempo de CPU** en Bare-Metal; Linux lidera en FPS totales por pipelining asíncrono + UIF |
| **S2: HighPoly** *(nudo toroidal 65 536 tris)* | `69,2 FPS` (`1%L 55,0`)<br>**`CPU 0,05 ms`** · `GPU 14,28 ms` | `76,3 FPS` (`1%L 62,8`)<br>`CPU 0,09 ms` · `GPU 13,02 ms` | **−44 % tiempo de CPU** en Bare-Metal; 90,7 % de los FPS de Linux |
| **S3: Fillrate** *(8× quads alfa mip)* | `13,1 FPS` (`1%L 12,8`)<br>`CPU 0,12 ms` · `GPU 76,14 ms` | `13,6 FPS` (`1%L 13,5`)<br>`CPU 0,09 ms` · `GPU 73,56 ms` | **96,3 %** de Linux (scanout lineal frente a tiled UIF) |
| **S4: FragALU** *(FBM 3 octavas, 2 luces)* | `8,6 FPS` (`1%L 8,5`)<br>`CPU 0,14 ms` · **`GPU 115,34 ms`** | `8,7 FPS` (`1%L 8,7`)<br>`CPU 0,07 ms` · **`GPU 115,14 ms`** | **`99,8 %` idénticos** — demuestra el 100 % del rendimiento nativo de los QPU V3D |
| **S5: GameScene** *(Terreno + 36 cubos + cielo)* | `55,5 FPS` (`1%L 52,2`)<br>**`CPU 0,24 ms`** · `GPU 17,66 ms` | `57,3 FPS` (`1%L 56,5`)<br>`CPU 0,29 ms` · `GPU 17,16 ms` | **−17 % tiempo de CPU**, **96,9 %** de los FPS de Linux |
| **Puntuación compuesta** *(Media geom. FPS × 10)* | **`362,6 pts`** | **`392,1 pts`** | **92,5 %** de Linux (síncrono 2-buf lineal vs asíncrono 3-buf UIF) |
| **Temperatura del SoC** | **`28,2 – 30,1 °C`** | `34,1 – 35,1 °C` | **~5 °C más fresco** (sin procesos de fondo del SO) |
| **Arranque en frío hasta 3D** | **`< 1 s`** | `~18 s` | **~18× arranque más rápido** |

---

## Estructura de directorios

- `addon/v3d/` — Driver nativo V3D 4.2/7.1 (`v3d_device.{h,cpp}`, `v3d_regs.h`, `v3d_uapi.h`, `v3d_rcl.{h,cpp}`, `v3d_perf_hud.{h,cpp}`)
- `addon/v3d/drm_shim/` — Capa `libdrm`, `drmSyncobj`, PRIME FD, cabeceras POSIX mínimas y test unitario de host (`test_drm_shim.cpp`)
- `addon/v3d/mesa/` — Puente POSIX/TLS (`v3d_posix_shim.cpp`), plantilla Meson (`circle-aarch64.ini.in`), wrappers de compilador y parche `patches/0001-circle-baremetal-v3dv-static.patch`
- `addon/v3d/vulkan/` — Generador del cargador C estático Vulkan 1.3 (`gen_vk_loader.py`) y swapchain WSI zero-copy (`v3d_vk_wsi.cpp`)
- `addon/v3d/gl/` — EGL 1.5 bare-metal (`v3d_egl_circle.cpp`) y pegamento C11 para Gallium `v3d` (`v3d_gl_mesa_glue.c`)
- `addon/v3d/sample/` — Arranque de hardware y autotest V3D
- `addon/v3d/sample_vk/` — Triángulo rotando en Vulkan 1.3
- `addon/v3d/sample_vk3d/` — 5 cubos 3D iluminados en Vulkan 1.3 con swapchain zero-copy
- `addon/v3d/sample_gl3d/` — 5 cubos 3D iluminados en OpenGL ES 3.1 con teclado/ratón USB y HUD
- `addon/v3d/bench/` — Benchmark portable de 5 escenas OpenGL ES 3.0 (`bench_core.{h,cpp}`, `circle/`, `linux/`)
- `addon/v3d/scripts/` — `build-mesa.sh`, `make-sd-image.sh`, `update-sd.sh`

---

## Compilación desde cero

### 1. Requisitos previos y configuración de Circle (`Config.mk` + `Config2.mk`)

- Toolchain GCC bare-metal `aarch64-none-elf-` (`./configure -r 4 -p aarch64-none-elf-` para Pi 4/400 o `-r 5` para Pi 5; configura `PREFIX64`, `AARCH = 64` y `RASPPI` en `Config.mk`)
- Herramientas en host: `git`, `meson`, `ninja`, `pkg-config`, `bison`, `flex`, `python3` con `mako` y `pyyaml`
- Crea `Config2.mk` en el directorio raíz de Circle (`Rules.mk` lo incluye automáticamente, `./configure` no lo sobrescribe y está en `.gitignore`) **antes** de compilar `lib/`:

```makefile
# Ajustes persistentes de Circle para V3D + Mesa
# - KERNEL_MAX_SIZE=32 MiB: los kernels con Mesa estático superan el límite por defecto de 2 MiB
# - KERNEL_STACK_SIZE=2 MiB: necesario para el compilador de shaders NIR/VIR de Mesa
# - DEPTH=32: framebuffer HDMI nativo de 32 bits XRGB8888
# - GC_SECTIONS=1: elimina secciones de código/datos de Mesa no utilizadas
DEFINE += -DKERNEL_MAX_SIZE=0x2000000 -DKERNEL_STACK_SIZE=0x200000 -DDEPTH=32
GC_SECTIONS = 1
```

*(Si ya habías compilado `lib/` antes de crear `Config2.mk`, ejecuta `make -C lib clean` para que `startup64.S` y `memory64.cpp` se recompilen con los nuevos `KERNEL_MAX_SIZE` y `KERNEL_STACK_SIZE`.)*

### 2. Descargar, parchear y compilar Mesa estático (`v3dv` + Gallium `v3d`)

```bash
./addon/v3d/scripts/build-mesa.sh
```

Clona Mesa en el commit exacto `5719eb72fd` en `../mesa-v3d`, aplica `addon/v3d/mesa/patches/0001-circle-baremetal-v3dv-static.patch` y genera:
- `../mesa-v3d-build/src/broadcom/vulkan/libvulkan_broadcom.a` (Vulkan 1.3)
- `../mesa-v3d-gl-build/libmesa_v3d_gl.a` (OpenGL ES 3.1 / OpenGL + compilador GLSL)

*(Ejecuta `./addon/v3d/scripts/build-mesa.sh --help` para rutas personalizadas o entorno virtual `--python`.)*

### 3. Compilar librerías base de Circle y el addon V3D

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

*(Al cambiar `Config.mk` entre `RASPPI = 4` y `RASPPI = 5`, ejecuta `make -C addon/v3d/mesa clean-bridge` para recompilar los objetos compartidos de `drm_shim`.)*

### 4. Compilar demos y benchmark

```bash
# Benchmark de 5 escenas OpenGL ES 3.1 (prueba recomendada)
make -C addon/v3d/bench/circle -j"$(nproc)"

# Demo OpenGL ES 3.1 de 5 cubos iluminados
make -C addon/v3d/sample_gl3d -j"$(nproc)"

# Demo Vulkan 1.3 de 5 cubos iluminados
make -C addon/v3d/sample_vk3d -j"$(nproc)"
```

### 5. Copiar a la tarjeta SD

```bash
./addon/v3d/scripts/update-sd.sh \
  --sd /run/media/$USER/disk \
  --pi4-kernel addon/v3d/bench/circle/kernel8-rpi4.img \
  --pi5-kernel addon/v3d/bench/circle/kernel_2712.img
```

*(Consejos: añade `disable_overscan=1` en `config.txt` para salida HDMI nativa `1920×1080` sin márgenes negros. En **Raspberry Pi 5**, añade `framebuffer_depth=32` y `framebuffer_ignore_alpha=1` bajo `[pi5]` en `config.txt` para activar scanout zero-copy nativo de 32 bits; sin esas líneas el firmware de Pi 5 asigna un framebuffer RGB565 de 16 bits y `v3d_egl_circle` activa automáticamente el modo fallback de conversión a 16 bits.)*

### 6. Ejecutar el benchmark equivalente en Linux (Raspberry Pi OS)

```bash
cd addon/v3d/bench/linux
make all
echo performance | sudo tee /sys/devices/system/cpu/cpu*/cpufreq/scaling_governor
# Consola TTY (deteniendo antes el gestor de escritorio para obtener maestro DRM):
./v3d_bench_drm --vsync 0
# O dentro del escritorio X11/XWayland:
./v3d_bench_x11 --width 1920 --height 1080 --vsync 0
```

---

## Controles interactivos (`bench/circle` y `sample_gl3d`)

- **`B`**: lanza el auto-benchmark de las 5 escenas (VSync OFF, HUD OFF) y muestra la tabla de resultados en pantalla
- **`1`–`5`** / **`←`** / **`→`** / **`Tab`**: cambiar de escena 3D en tiempo real
- **`H` / `F1`**: mostrar/ocultar el HUD de rendimiento (modo pantalla completa limpio)
- **`V`**: alternar VSync (`FIFO` 60 Hz ↔ `UNCAPPED`)
- **`T`**: alternar reloj ARM (`MAX` 1800 MHz ↔ `LOW` 600 MHz)
- **`Espacio`**: pausar / reanudar la animación
- **Ratón (arrastrar botón izq. / rueda / botón der. o `R`)**: orbitar, hacer zoom y centrar cámara
- **`Ctrl+Alt+Supr`**: reinicio limpio

---

## Verificación en host y QEMU

```bash
# 1. Test unitario en host del puente DRM/syncobj/PRIME/BO-sync
g++ -std=c++17 -O2 -Wall -Wextra -Werror \
  -I addon/v3d/drm_shim -isystem addon/v3d/drm_shim/include \
  addon/v3d/drm_shim/v3d_drm_shim.cpp addon/v3d/drm_shim/test_drm_shim.cpp \
  -o /tmp/test_drm_shim && /tmp/test_drm_shim

# 2. Verificación en QEMU raspi4b de las 5 escenas GLES3 + mipmaps TFU + paquetes RCL
make -C addon/v3d/bench/circle clean-all
make -C addon/v3d/bench/circle -j"$(nproc)" EXTRA_DEFS=-DQEMU_V3D_MOCK
timeout 10 qemu-system-aarch64 -M raspi4b \
  -kernel addon/v3d/bench/circle/kernel8-rpi4.img \
  -display none -serial file:/tmp/bench_qemu.log
cat /tmp/bench_qemu.log
```

---

## Hoja de ruta futura

- Cola de envío asíncrono + triple buffer (para cerrar el ~8 % restante de pipelining frente a Linux en escenas limitadas por draw calls)
- Verificación en hardware real Raspberry Pi 5 (`BCM2712` / V3D 7.1)
- Backend opcional Vulkan 1.3 para el benchmark de 5 escenas (`bench_vk`)

---

## Licencia

GPL-3.0, en consonancia con [Circle](https://github.com/rsta2/circle) y los componentes V3D de Mesa.
