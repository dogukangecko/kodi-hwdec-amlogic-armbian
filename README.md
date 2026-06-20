# Kodi hardware video decode on Amlogic S905X / Armbian — mainline kernel, meson-vdec, DRM PRIME

Getting **real V4L2 hardware video decode** working in stock **Kodi 19.4 (Matrix)** on a
mainline-kernel **Amlogic** box running **Armbian (Ubuntu 22.04 / jammy)**, without switching
to CoreELEC/LibreELEC and without compiling on the box itself.

**Result:** H.264 decode moves from software (`CDVDVideoCodecFFmpeg`, ~137% CPU, stutter on HD)
to hardware (`V4L2 mem2mem H.264 decoder wrapper` via `meson-vdec`, **~6% CPU**, smooth).

---

## Test device

| | |
|---|---|
| SoC | Amlogic **S905X / G12A** (Skyworth E900V22C, 2 GB RAM) |
| OS | Armbian (ophub), **Ubuntu 22.04 jammy** base, `aarch64` |
| Kernel | `6.12.59-ophub` (mainline-ish; `meson-vdec` staging V4L2 driver) |
| GPU | **Mali-G31 / Panfrost**, Mesa 23.2.1 |
| Decoder | `/dev/video0` = `meson-vdec`, **V4L2 stateful m2m**, decodes **H.264 + VP9** |
| Kodi | `2:19.4+dfsg1-2` from Ubuntu `universe` |
| FFmpeg | `7:4.4.2-0ubuntu0.22.04.1` from Ubuntu |

> This should apply to any mainline-Amlogic Armbian/Ubuntu box where `v4l2-ctl -d /dev/video0 -D`
> shows `meson-vdec`.

---

## Why it doesn't work out of the box (the diagnosis)

Three independent blockers, all of which must be fixed:

1. **Stock Ubuntu Kodi is built with desktop GL, not GLES.**
   Kodi's zero-copy `DRMPRIME` renderer (`CRendererDRMPRIMEGLES`) only exists in a **GLES**
   build. Ubuntu builds `kodi-bin` with `-DAPP_RENDER_SYSTEM=gl` → `libGL`, so the hardware
   render path is never compiled in. (Check: `readelf -d kodi.bin | grep NEEDED` shows
   `libGL.so.1` instead of `libGLESv2.so.2`.)

2. **Stock FFmpeg's `h264_v4l2m2m` outputs NV12, not DRM_PRIME.**
   Kodi's `CDVDVideoCodecDRMPRIME` only *selects* a decoder that advertises
   `AV_PIX_FMT_DRM_PRIME`. `meson-vdec` is a V4L2 **stateful m2m** decoder (not the stateless
   "request" API), exposed by FFmpeg as `h264_v4l2m2m`, which by default outputs `nv12`.
   So Kodi silently falls back to the **software** h264 decoder.

3. **The DMA-heap / udmabuf devices are root-only**, so even when the decoder runs it can't
   allocate the buffers it needs (`Permission denied` on `/dev/dma_heap/*`).

There are also two runtime gotchas that produce a **black screen** / **no audio** even after the
above are fixed — see steps 4–6.

---

## The fix

You need to rebuild **two** packages with one-line/one-patch changes, in an **Ubuntu 22.04 arm64
container** (an Apple-Silicon Mac with Docker builds these natively), then copy the resulting
`.deb`s to the box. Nothing is compiled on the 2 GB box itself.

> **Build host RAM matters.** Kodi is the heavy build. At `parallel=12` give Docker Desktop
> **≥16 GB RAM** (Settings → Resources) — on the ~8 GB default the Kodi compile OOM-kills around
> 80% with `ResourceExhausted: cannot allocate memory`. If you can't raise it, use `parallel=4`
> instead (slower, lower peak memory). With 16–20 GB + `parallel=12` (and LTO dropped, below)
> Kodi builds in ~15 min and FFmpeg in ~10 min.

### 1. Rebuild Kodi with the GLES render system

`Dockerfile.kodi-gles`:

```dockerfile
FROM ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive DEB_BUILD_OPTIONS="nocheck parallel=12"
RUN grep -h '^deb ' /etc/apt/sources.list | sed 's/^deb /deb-src /' \
      > /etc/apt/sources.list.d/deb-src.list && apt-get update
RUN apt-get install -y --no-install-recommends \
        build-essential devscripts dpkg-dev fakeroot ca-certificates && \
    apt-get build-dep -y kodi
# REQUIRED: the GLES build pulls in EGL/eglextchromium.h and the type
# PFNEGLGETSYNCVALUESCHROMIUMPROC, which Ubuntu does not ship. Without this stub
# the compile dies in xbmc/windowing/X11/GLContextEGL.* . Harmless on the binary.
RUN mkdir -p /usr/include/EGL && cat > /usr/include/EGL/eglextchromium.h << 'EOF'
#ifndef EGL_EXT_CHROMIUM_H_
#define EGL_EXT_CHROMIUM_H_
#include <EGL/egl.h>
#include <EGL/eglext.h>
typedef khronos_uint64_t EGLuint64CHROMIUM;
typedef EGLBoolean (EGLAPIENTRYP PFNEGLGETSYNCVALUESCHROMIUMPROC)(
    EGLDisplay dpy, EGLSurface surface,
    EGLuint64CHROMIUM *ust, EGLuint64CHROMIUM *msc, EGLuint64CHROMIUM *sbc);
#endif
EOF
WORKDIR /src
RUN set -eux; apt-get source kodi; cd kodi-*; \
    sed -i -E 's/APP_RENDER_SYSTEM=gl\b/APP_RENDER_SYSTEM=gles/g' debian/rules; \
    sed -i 's/-flto=auto -ffat-lto-objects//g' debian/rules; \
    grep -q 'APP_RENDER_SYSTEM=gles' debian/rules || { echo "PATCH FAILED"; \
        grep -n 'RENDER_SYSTEM\|CORE_PLATFORM_NAME' debian/rules; exit 1; }; \
    dpkg-buildpackage -b -uc -us; \
    mkdir -p /out && cp /src/kodi-bin_*_arm64.deb /out/ && ls -la /out
```

```bash
docker build --platform linux/arm64 -t kodi-gles -f Dockerfile.kodi-gles .
docker create --name kx kodi-gles && docker cp kx:/out ./out-kodi && docker rm kx
# -> out-kodi/kodi-bin_19.4+dfsg1-2_arm64.deb   (verify: links libGLESv2, not libGL)
```

### 2. Rebuild FFmpeg with LibreELEC's `v4l2-drmprime` patch

This single patch makes `h264_v4l2m2m` (and hevc/etc.) **output `AV_PIX_FMT_DRM_PRIME`**, which
is exactly what Kodi's DRMPRIME decoder looks for. Use the **`libreelec-11.0`** branch — it targets
**FFmpeg 4.4.1**, which applies cleanly to Ubuntu jammy's **FFmpeg 4.4.2**. (Don't use the older
`libreelec-10.0` branch as earlier guides suggest: it targets FFmpeg 4.3.2 and one hunk is
**rejected** against 4.4.2 — `Patch ... does not apply`.)

`Dockerfile.ffmpeg-v4l2`:

```dockerfile
FROM ubuntu:22.04
ENV DEBIAN_FRONTEND=noninteractive DEB_BUILD_OPTIONS="nocheck parallel=12"
RUN grep -h '^deb ' /etc/apt/sources.list | sed 's/^deb /deb-src /' \
      > /etc/apt/sources.list.d/deb-src.list && apt-get update
RUN apt-get install -y --no-install-recommends \
        build-essential devscripts dpkg-dev fakeroot ca-certificates curl quilt && \
    apt-get build-dep -y ffmpeg
WORKDIR /src
RUN apt-get source ffmpeg
RUN set -eux; cd ffmpeg-*; export QUILT_PATCHES=debian/patches; \
    curl -fsSL -o debian/patches/v4l2-drmprime.patch \
      https://raw.githubusercontent.com/LibreELEC/LibreELEC.tv/libreelec-11.0/packages/multimedia/ffmpeg/patches/v4l2-drmprime/ffmpeg-001-v4l2-drmprime.patch; \
    echo "v4l2-drmprime.patch" >> debian/patches/series; \
    if ! quilt push -a; then \
        echo ">>> patch did not apply — rejects below:"; \
        quilt push -af >/dev/null 2>&1 || true; \
        find . -name '*.rej' -exec sh -c 'echo "--- {} ---"; cat {}' \; ; exit 1; \
    fi; \
    quilt pop -a
RUN cd ffmpeg-* && dpkg-buildpackage -b -uc -us
RUN mkdir -p /out && cp /src/libav*_*.deb /src/libsw*_*.deb /out/ && ls -la /out
```

```bash
docker build --platform linux/arm64 -t ffmpeg-v4l2 -f Dockerfile.ffmpeg-v4l2 .
docker create --name fx ffmpeg-v4l2 && docker cp fx:/out ./out-ffmpeg && docker rm fx
```

### 3. Install on the box

```bash
# Kodi (GLES). Back up the GL one first so you can revert instantly.
sudo systemctl stop kodi
sudo cp -a /usr/lib/aarch64-linux-gnu/kodi/kodi.bin /usr/lib/aarch64-linux-gnu/kodi/kodi.bin.gl-backup
sudo dpkg -i kodi-bin_19.4+dfsg1-2_arm64.deb
sudo apt-mark hold kodi-bin          # stop the repo GL build overwriting it

# Patched FFmpeg runtime libs (only the ones actually installed).
sudo mkdir -p /root/ffmpeg-stock-backup
sudo cp -a /usr/lib/aarch64-linux-gnu/libav*.so.* /usr/lib/aarch64-linux-gnu/libsw*.so.* /root/ffmpeg-stock-backup/
sudo dpkg -i libavutil56_*.deb libswresample3_*.deb libswscale5_*.deb \
             libavcodec58_*.deb libavformat58_*.deb libavfilter7_*.deb libavdevice58_*.deb
sudo apt-mark hold libavcodec58 libavformat58 libavutil56 libavfilter7 libavdevice58 libswscale5 libswresample3

# Verify the patch took at the ffmpeg level (should list drm_prime):
ffmpeg -hide_banner -h decoder=h264_v4l2m2m | grep 'pixel formats'
#   Supported pixel formats: drm_prime nv12
```

### 4. Grant access to the DMA-heap / udmabuf devices

`/etc/udev/rules.d/99-dma-heap.rules`:

```
SUBSYSTEM=="dma_heap", GROUP="video", MODE="0660"
KERNEL=="udmabuf",     GROUP="video", MODE="0660"
```

```bash
sudo udevadm control --reload-rules
sudo udevadm trigger --subsystem-match=dma_heap
sudo udevadm trigger /dev/udmabuf
# make sure your kodi user is in the 'video' (and 'render') groups: id <user>
```

### 5. Kodi settings (Settings → Player → Videos)

- **Allow using DRM PRIME decoder** → ON  (`videoplayer.useprimedecoder=true`)
- **PRIME render method** → **EGL images**  (`videoplayer.useprimerenderer=0`)
  — "DRM planes" gave a **black screen** here; EGL images works.

> Edit `guisettings.xml` only while Kodi is stopped, and **delete the `default="true"`
> attribute** on a line when you change it by hand, or Kodi reverts your value on next write.

### 6. Two runtime gotchas (or you get black screen / no sound)

- **Black screen with audio + `ActiveAE - large audio sync error`:** caused by a huge cache
  buffer. If you have a big `<cache>` in `advancedsettings.xml` (e.g. `memorysize` 200 MB,
  `readfactor` 20 — common anti-buffering tweak), **lower it**. 50 MB / `readfactor` 4 fixed it:
  ```xml
  <advancedsettings>
    <cache><buffermode>1</buffermode><memorysize>52428800</memorysize><readfactor>4.0</readfactor></cache>
  </advancedsettings>
  ```
- **No audio:** check the PulseAudio HDMI **sink** volume (not just Kodi's). Ours was stuck at 12%:
  ```bash
  pactl set-sink-volume alsa_output.platform-sound.hdmi-stereo 100%
  pactl set-sink-mute   alsa_output.platform-sound.hdmi-stereo 0
  ```

---

## Verify hardware decode is actually active

Play an H.264 channel/file, then check `~/.kodi/temp/kodi.log`:

```
CDVDVideoCodecDRMPRIME::Open - using decoder V4L2 mem2mem H.264 decoder wrapper
```

and CPU:

```bash
top -bn1 | grep kodi.bin        # ~6% instead of ~137%
fuser /dev/video0               # kodi.bin holds the decoder
```

If you instead see `CDVDVideoCodecFFmpeg` → it's still software (one of steps 1–4 is missing).

---

## Notes & limits

- `meson-vdec` here decodes **H.264 and VP9** in hardware; **HEVC/H.265** falls back to software.
- Everything is pinned with `apt-mark hold` so an `apt upgrade` can't pull the stock GL Kodi /
  unpatched FFmpeg back in.
- Revert anytime: restore `kodi.bin.gl-backup`, reinstall stock libav* (`apt-get install
  --reinstall --allow-downgrades libavcodec58=… …`), restart Kodi.
- The heavy lifting in the FFmpeg patch is **LibreELEC's** `v4l2-drmprime` work — full credit to
  the LibreELEC / Kodi developers (Lukas Rusak et al.). We only repackage it for stock
  Armbian/Ubuntu Kodi.

## License & source

The prebuilt `.deb`s in Releases are **rebuilds of Ubuntu's own `kodi` and `ffmpeg` packages**
(GPL-2.0 / LGPL-2.1), carrying the same upstream licenses. Corresponding source is the exact
Ubuntu source:

```bash
apt-get source kodi=2:19.4+dfsg1-2
apt-get source ffmpeg=7:4.4.2-0ubuntu0.22.04.1
```

plus the GLES one-liner and the linked LibreELEC `v4l2-drmprime` patch. The two `Dockerfile`s in
this repo fetch that exact source and reproduce the binaries — they **are** the corresponding-source
recipe. No upstream source is redistributed here.

## Credits / references

- LibreELEC `v4l2-drmprime` ffmpeg patch (libreelec-11.0 branch, FFmpeg 4.4.x):
  https://github.com/LibreELEC/LibreELEC.tv/tree/libreelec-11.0/packages/multimedia/ffmpeg/patches/v4l2-drmprime
- Kodi DRMPRIME / GLES render system
- Armbian & ophub Amlogic images
