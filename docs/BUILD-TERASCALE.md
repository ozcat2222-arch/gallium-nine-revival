# Building Gallium Nine for TeraScale 1/2 Cards on a Modern Distro

TeraScale 1 (Radeon HD 2000/3000) and TeraScale 2 (HD 4000/5000/6000 series) use the **r600** Gallium driver in Mesa. These cards do not have usable Vulkan support, so DXVK is not an option. Gallium Nine remains one of the better ways to run D3D9 applications via Wine.

Nine was removed from Mesa in the 25.2 release (August 2025). The last series that contains it is **Mesa 25.1**.

## Recommended Approach

Build a minimal Mesa 25.1.x focused on the r600 driver + Nine state tracker, then pair it with the latest wine-nine-standalone.

### Prerequisites (Ubuntu/Debian-based modern distro example)

```bash
sudo apt update
sudo apt install -y git meson ninja-build pkg-config python3-mako python3-setuptools \
  libdrm-dev libx11-dev libxext-dev libxfixes-dev libxdamage-dev libxshmfence-dev \
  libxxf86vm-dev libxrandr-dev libxcb1-dev libxcb-dri3-dev libxcb-present-dev \
  libx11-xcb-dev libxcb-glx0-dev libxcb-xfixes0-dev libxcb-sync-dev libxcb-dri2-0-dev \
  libelf-dev llvm-dev libclang-dev zlib1g-dev flex bison libexpat1-dev \
  wayland-protocols libwayland-dev libwayland-egl-backend-dev
# For 32-bit support (strongly recommended for most D3D9 games):
sudo dpkg --add-architecture i386
sudo apt update
sudo apt install -y gcc-multilib g++-multilib libdrm-dev:i386 libx11-dev:i386 \
  # ... repeat the relevant -dev:i386 packages as needed
```

### Clone and build Mesa 25.1 with Nine + r600

```bash
git clone https://gitlab.freedesktop.org/mesa/mesa.git
cd mesa
git checkout mesa-25.1.9   # or latest 25.1.x tag

# Create a build directory
mkdir build && cd build

# Configure for r600 + softpipe + Nine (minimal for TeraScale)
meson setup .. \
  -Dprefix=/opt/mesa-nine \
  -Dgallium-drivers=r600,swrast \
  -Dgallium-nine=true \
  -Dshared-glapi=enabled \
  -Dgles2=disabled \
  -Dopengl=true \
  -Dgbm=enabled \
  -Dplatforms=x11,wayland \
  -Dvulkan-drivers= \
  -Dbuildtype=release \
  -Dllvm=enabled

ninja
ninja install
```

The key output is `d3dadapter9.so` (usually under `/opt/mesa-nine/lib/d3d/` or similar).

### wine-nine-standalone

Download the latest release from https://github.com/iXit/wine-nine-standalone/releases (v0.10 as of late 2024) or build from source.

Point it at your custom `d3dadapter9.so` via environment variable or registry:

```bash
export D3D_MODULE_PATH=/opt/mesa-nine/lib/d3d/d3dadapter9.so
wine ninewinecfg   # or wine64
```

### Notes for TeraScale

- Kernel: Use the `radeon` driver (not amdgpu). Modern kernels still support these cards via the radeon module.
- 32-bit: Most older D3D9 games are 32-bit. You will need a 32-bit build of Mesa/Nine as well.
- Testing: Start with simple titles or demos. Expect some bit-rot since Nine has not been actively maintained.
- Performance: On these old cards Nine can still be competitive with WineD3D for many titles.

## Alternative: Container / chroot

A Docker or podman container based on an older Ubuntu (e.g. 22.04 or 24.04) that still has easier multiarch packaging can simplify the 32-bit dependency problem.

## Next Steps

- Automate this with a Dockerfile or build script in this repo.
- Test matrix for specific TeraScale cards (HD 4870, HD 5770, HD 6970, etc.).
- Investigate whether any post-25.1 Gallium API changes prevent a clean port of the Nine frontend.

Contributions and test reports welcome!
