# Linux (native)

This is the native POSIX build of the toolkit and the port. It is the first
stage of Linux support and is deliberately headless by default:

- `ps3recomp` (the runtime library) builds and passes its tests with GCC and
  Clang.
- `ps3recomp_host` drives the `cellGcm` → RSX → backend bridge with no lifted
  game.
- The port's runner (`infamous-recomp/main.cpp` + `stubs.cpp` + the PPU
  scaffold) builds and boots the toolkit's synthetic smoke title end to end.
- With `PS3RECOMP_RSX_VULKAN=ON`, the opt-in Vulkan RSX backend renders the
  host harness's draw, texture, mip, render-to-texture, depth-texture and MRT
  scenes (with the guest's own shaders), and the port's smoke boot presents
  through Vulkan.

The Windows D3D12 backend is still the reference renderer. The Vulkan backend
is the Linux hardware path and is being brought up against the same host
harness; a retail game boot is the next milestone. Until it lands, the port's
Windows-only UI overlay/trainer are compiled out.

## Requirements

Debian/Ubuntu:

```sh
sudo apt install build-essential cmake ninja-build libsdl2-dev
# Clang instead of GCC:
sudo apt install clang
# Vulkan renderer (optional):
sudo apt install libvulkan-dev glslang-dev glslang-tools spirv-tools \
                 mesa-vulkan-drivers vulkan-validationlayers
```

SDL2 provides `cellPad` and `cellAudio` off Windows. No sudo is needed to build
or run.

## Build and test the toolkit

```sh
cmake -S ps3recomp -B build-runtime -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DPS3RECOMP_BUILD_TESTS=ON
cmake --build build-runtime --parallel
ctest --test-dir build-runtime --output-on-failure

./build-runtime/ps3recomp_host
./build-runtime/ps3recomp_boot_smoke build-runtime/smoke/smoke.elf
```

The last two commands should print `PASS` (the host harness checks the clear
colour and the presented pixel; the smoke title checks its 11 guest markers and
`sys_process_exit`).

## Build the Vulkan renderer

```sh
cmake -S ps3recomp -B build-vk -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DPS3RECOMP_RSX_VULKAN=ON
cmake --build build-vk --target ps3recomp_host --parallel

./build-vk/ps3recomp_host --draw
PS3RECOMP_VK_GUEST_PROGRAMS=1 ./build-vk/ps3recomp_host --tex
```

Without a GPU, Mesa's lavapipe runs the same host scenes:

```sh
VK_ICD_FILENAMES=/usr/share/vulkan/icd.d/lvp_icd.json \
PS3RECOMP_VK_GUEST_PROGRAMS=1 ./build-vk/ps3recomp_host --draw
```

With `PS3RECOMP_VK_WINDOW=1` the backend opens an SDL2 window and presents to
it; the harness otherwise renders offscreen and checks the centre pixel.
`PS3RECOMP_VK_DUMP=<path>` writes the presented frame as a binary PPM.

The port build takes the same switch:

```sh
cmake -S infamous-recomp -B build-port-vk -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DPS3RECOMP_DIR="$PWD/ps3recomp" \
  -DRECOMP_DIR="$PWD/build-vk/smoke/lift" \
  -DPS3RECOMP_RSX_VULKAN=ON \
  -DPORT_ENABLE_SPU=OFF -DPORT_BUILD_TRAINER=OFF \
  -DPORT_PPU_REGCACHE=OFF -DPORT_PGO=OFF -DPORT_CPU_AUTO=OFF
cmake --build build-port-vk --parallel
PS3RECOMP_VK_WINDOW=0 ./build-port-vk/inFamousRecomp build-vk/smoke/smoke.elf
```

The port selects Vulkan automatically when it was compiled with
`PS3RECOMP_RSX_VULKAN=ON`; the launcher can set `PS3RECOMP_VK_WINDOW=0` for a
headless run.

## Build the port against the smoke lift

The port normally builds its lifted game code from your own dump. For a
compile/link check without game data, point it at the smoke lift written by the
runtime configure:

```sh
cmake -S infamous-recomp -B build-port -G Ninja \
  -DCMAKE_BUILD_TYPE=Release \
  -DPS3RECOMP_DIR="$PWD/ps3recomp" \
  -DRECOMP_DIR="$PWD/build-runtime/smoke/lift" \
  -DPORT_ENABLE_SPU=OFF \
  -DPORT_BUILD_TRAINER=OFF \
  -DPORT_PPU_REGCACHE=OFF \
  -DPORT_PGO=OFF \
  -DPORT_CPU_AUTO=OFF
cmake --build build-port --parallel
timeout 60 ./build-port/inFamousRecomp build-runtime/smoke/smoke.elf
```

## Building the real game (current state)

The installer pipeline is cross-platform in principle (`configure_unix` /
`compile_unix` in `installer/infamous.toml`), but the Linux-native build is not
packaged yet. On Linux the supported way to produce the Windows binary today is
the Proton setup in the separate Linux fork/PR; this branch is the native
runtime work.

Once the Vulkan backend lands, the real-game build will be the same
`infamous-installer` pipeline with the Unix configure step, plus a Vulkan
runtime. The dump used for development is the European release
(`BCES00220`).

## What is different on Linux

- The Windows D3D12 renderer is replaced by the opt-in Vulkan backend. Without
  `PS3RECOMP_RSX_VULKAN=ON`, Linux still builds and runs headless through the
  null backend.
- The Win32 UI overlay (`rsx_ui_overlay.c`), the F10 trainer page and the raw
  mouse path are Windows-only. The game's own menus, the SDL2 controller and
  SDL2 audio work.
- Native save/message dialogs fall back to the non-interactive behaviour
  already used by the runtime off Windows.
- The runtime's write-watch vertex cache is inert; the D3D12 backend owns it.
- `ps3_plug_lookup` has a weak fallback so a build without the WWS plugin lift
  still links.
