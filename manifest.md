# Build a reliable GStreamer with NDI and DeckLink support

## Environment

| Component | Version | Source |
|-----------|---------|--------|
| OS | Ubuntu 24.04.4 LTS (Noble), x86_64, kernel 6.8.0-100 | — |
| GStreamer core | 1.24.2 | Ubuntu apt (`gstreamer1.0`) |
| gst-plugins-bad (DeckLink) | 1.24.2 | Ubuntu apt (`gstreamer1.0-plugins-bad`) |
| gst-plugin-ndi | 0.14.1-RELEASE | Ubuntu apt (built from gst-plugins-rs) |
| NDI SDK | 6.0.1 | Local: `./NDISDK/` |
| Blackmagic Desktop Video | 14.1a1 | Installed (DKMS) |
| Meson | 1.3.2 | Ubuntu apt |
| Ninja | 1.11.1 | Ubuntu apt |

---

## Decision: use system packages (no source build required)

Both critical plugins are already installed at robust, LTS-patched versions:

- `/usr/lib/x86_64-linux-gnu/gstreamer-1.0/libgstdecklink.so` — DeckLink src/sink
- `/usr/lib/x86_64-linux-gnu/gstreamer-1.0/libgstndi.so` — NDI src/sink/combiner

The NDI plugin loads `libndi.so.6` dynamically at runtime via the `NDI_RUNTIME_DIR_V6`
environment variable — no recompile needed to pick up the local NDI SDK.

**Build from source only if:** a specific bug fix or feature from a newer upstream is
needed. In that case see the "Source build" section below.

---

## Runtime configuration

### 1. Load the DeckLink kernel module

The DKMS module is built for the running kernel:

```
/lib/modules/6.8.0-100-generic/updates/dkms/blackmagic.ko.zst
```

```bash
sudo modprobe blackmagic
# Verify:
ls /dev/blackmagic*
```

To persist across reboots:

```bash
echo blackmagic | sudo tee /etc/modules-load.d/blackmagic.conf
```

### 2. Set the NDI SDK runtime path

The NDI plugin dynamically opens `libndi.so.6` from the directory in `NDI_RUNTIME_DIR_V6`:

```bash
export NDI_RUNTIME_DIR_V6=/home/youruser/claude/gst-decklink-ndi/NDISDK/lib/x86_64-linux-gnu
```

Or install system-wide so all users/services pick it up:

```bash
sudo cp NDISDK/lib/x86_64-linux-gnu/libndi.so.6* /usr/local/lib/
sudo ldconfig
```

### 3. Verify both plugins load correctly

```bash
NDI_RUNTIME_DIR_V6=/home/youruser/claude/gst-decklink-ndi/NDISDK/lib/x86_64-linux-gnu \
  gst-inspect-1.0 decklinkvideosrc

NDI_RUNTIME_DIR_V6=/home/youruser/claude/gst-decklink-ndi/NDISDK/lib/x86_64-linux-gnu \
  gst-inspect-1.0 ndisink
```

---

## Pipeline design

### Video-only (UYVY passthrough — zero transcode)

```bash
gst-launch-1.0 \
  decklinkvideosrc device-number=0 mode=1080p2997 ! \
  queue max-size-buffers=2 leaky=downstream ! \
  ndisink ndi-name="DeckLink Output"
```

### Video + audio (combined NDI stream)

```bash
gst-launch-1.0 \
  decklinkvideosrc device-number=0 mode=1080p2997 ! \
    queue max-size-buffers=2 leaky=downstream ! \
    ndisinkcombiner name=combiner ! \
    ndisink ndi-name="DeckLink Output" \
  decklinkaudiosrc device-number=0 ! \
    queue max-size-buffers=2 leaky=downstream ! \
    combiner.
```

### Format notes

- DeckLink native: UYVY, v210, ARGB, BGRA, r210
- NDI sink accepts: UYVY, I420, NV12, NV21, YV12, BGRA, BGRx, RGBA, RGBx
- **UYVY is common to both** — no `videoconvert` needed, lowest latency
- Audio: DeckLink → NDI audio path goes raw S16LE/S32LE, no transcode needed

### Common `mode` values for `decklinkvideosrc`

| mode | Format |
|------|--------|
| 2 | 1080i50 |
| 3 | 1080i5994 |
| 6 | 1080p25 |
| 8 | 1080p2997 |
| 9 | 1080p30 |
| 15 | 720p50 |
| 16 | 720p5994 |

Use `mode=0` for auto-detect.

---

## Systemd service

```ini
# /etc/systemd/system/gst-decklink-ndi.service
[Unit]
Description=GStreamer DeckLink to NDI bridge
After=network.target
Wants=network.target

[Service]
Type=simple
User=youruser
Environment=NDI_RUNTIME_DIR_V6=/home/youruser/claude/gst-decklink-ndi/NDISDK/lib/x86_64-linux-gnu
ExecStart=/usr/bin/gst-launch-1.0 -e \
  decklinkvideosrc device-number=0 mode=0 ! \
    queue max-size-buffers=2 leaky=downstream ! \
    ndisinkcombiner name=combiner ! \
    ndisink ndi-name="DeckLink Output" \
  decklinkaudiosrc device-number=0 ! \
    queue max-size-buffers=2 leaky=downstream ! \
    combiner.
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now gst-decklink-ndi
```

---

## Source build (only if system packages are insufficient)

**Build system: Meson + Ninja** (GStreamer's native toolchain)

### Rebuild DeckLink plugin only (from gst-plugins-bad)

```bash
# Pin to same version as system GStreamer to avoid ABI mismatch
GST_VERSION=1.24.2
git clone --depth=1 --branch $GST_VERSION \
  https://gitlab.freedesktop.org/gstreamer/gstreamer.git
cd gstreamer/subprojects/gst-plugins-bad

meson setup build \
  -Dplugins=decklink \
  --prefix=/usr/local \
  -Dbuildtype=release
ninja -C build
sudo ninja -C build install
```

### Rebuild NDI plugin (Rust/Cargo via gst-plugins-rs)

```bash
# Requires: cargo, rustc (stable toolchain)
NDI_VERSION=0.14.1
git clone --depth=1 --branch gst-plugin-ndi-$NDI_VERSION \
  https://gitlab.freedesktop.org/gstreamer/gst-plugins-rs.git
cd gst-plugins-rs/video/ndi

NDI_SDK_DIR=/home/youruser/claude/gst-decklink-ndi/NDISDK \
cargo build --release

# Install
cp target/release/libgstndi.so \
  /usr/local/lib/x86_64-linux-gnu/gstreamer-1.0/
```

> The NDI Rust plugin uses **dynamic loading** (not link-time), so `NDI_SDK_DIR` at
> build time only affects the header check — the actual SDK is loaded via
> `NDI_RUNTIME_DIR_V6` at runtime.

---

## Troubleshooting checklist

| Symptom | Likely cause | Fix |
|---------|-------------|-----|
| `Could not open resource` on decklink | No `/dev/blackmagic*` | `sudo modprobe blackmagic` |
| NDI plugin loads but `ndisink` not found | NDI SDK not found at runtime | Set `NDI_RUNTIME_DIR_V6` |
| `Pipeline is PREROLLING` but no NDI visible | Wrong NDI name or firewall | Check NDI network ports (5960+) |
| DeckLink shows wrong/no signal | Wrong `mode` value | Use `mode=0` for auto-detect |
| Dropped frames / high latency | `queue` overflow | Increase `max-size-buffers` or use `leaky=downstream` |
