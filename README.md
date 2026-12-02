# Tutorial for Audi-MIB2-MHI2-MIB3-Emulation-QEMU 
(made by me ofc, totally not with the help of ChatGPT) (shoutout to MrPreston!)
ChatGPT was strictly used to skip reading WSL documentation and search existing ways of emulating MIB (for example iscle/qemu-mhi2, which this repo is based on)

Emulation and exploration of **Audi MIB2, MHI2, and MIB3** infotainment systems. MIB2/MHI2 emulation uses QEMU with Ubuntu on WSL2, and MIB3 UI exploration uses Visual Studio Code (VS Code).

## Audi MIB2 / MHI2 / MIB3 Emulation

A project dedicated to the emulation, exploration, and development of Audi's MIB systems. The goal is to create accessible development environments for experimenting with different generations of Audi infotainment hardware and software (also because it's fun, and it looks so good when playing BeamNG.Drive or Forza Horizon :D).

This repository covers multiple MIB generations, each with its own emulation and development setup :)

### Supported Platforms

* **MIB2 / MHI2:** Based on [`mlb-evo/qemu`](https://github.com), running inside WSL2 (Windows Subsystem for Linux) with Ubuntu to emulate the native NVIDIA Tegra 3 / QNX / OpenGL ES environment.
* **MIB3:** Web-based Angular/HTML5 frontend rendered in Chromium on embedded Yocto Linux, which can be inspected locally in VS Code via `index.html`. (I'll add theMIB3 tutorial later on)
* The supported profiles are specific firmware trains, not every update for a brand:

Profile	Firmware train	MU	Controls
audi-a3	MHI2_ER_AU37x_P5089	1326	MMI rotary controller, context keys; no touchscreen
vw	MHI2_ER_VWG11_K3342	1427	Touchscreen and VW side keys/knobs
porsche	MHI2_ER_POG11_K5126	1394	Touchscreen and Porsche PCM fascia

---

## Emulating Audi MHI2 (MIB2 High) on Windows 11 via WSL2 & QEMU

A complete, step-by-step guide to running the native **Audi A3 (8V) MHI2 Harman** QNX/OpenGL ES infotainment system on a Windows 11 PC using WSL2 (Ubuntu) and [`mlb-evo/qemu`](https://github.com)—including hardware GPU acceleration (`D3D12`), watchdog fixes for low-power CPUs (e.g., Intel N200), and storage cleanup.

### Prerequisites & Hardware Notes

* **OS:** Windows 11 (with WSLg for native Linux GUI windows)
* **Storage:** ~25 GB free during build (~6–8 GB after cleanup)
* **RAM:** 8 GB+ recommended *(ram prices tho ou shii)*

---

### Step 1: Download the Exact Audi MHI2 Firmware

The `mlb-evo/qemu` builder targets the **Audi A3 (`AU37x`)** hardware profile and specifically validates firmware train **`MHI2_ER_AU37x_P5089` (`MU1326`)**.

1. Go to **[MIBVault](https://mibvault.com)** (backup archive for VAG firmware; also see **[MIB-Helper](https://mib-helper.com)** for train lookups).
2. Navigate to **`MHI2 - HARMAN`** and download:
   * **`MHI2_ER_AU37x_P5089_MU1326 (A3).7z`** (~2.2 GB)
   * *(Avoid older builds like `P4203` unless you patch the train checks, and avoid Audi TT `AU43x` firmware as it targets the Virtual Cockpit cluster layout.)*
3. Create `C:\mib2\` on Windows, move the downloaded `.7z` file there, and rename it to **`au37x.7z`**.

> [!IMPORTANT]
> Do **not** extract `au37x.7z` manually—`build_audi.py` unpacks the QNX partitions automatically.

---

### Step 2: Set Up WSL2 (Ubuntu 24.04) on Windows 11

1. Open **Windows PowerShell as Administrator** and enable WSL2:

```powershell
wsl --install -d Ubuntu-24.04
```

2. Restart your PC if prompted. If Ubuntu does not appear in the Start Menu after rebooting, open PowerShell as Admin again and run:

```powershell
wsl --install -d Ubuntu-24.04
```

3. Launch **Ubuntu 24.04** and create a UNIX username and password.

---

### Step 3: Install Build Dependencies & Clone `mlb-evo/qemu`

In your Ubuntu terminal, install all required build, graphics, audio, and archive dependencies (including `7zip` and `libslirp-dev`):

```bash
sudo apt update && sudo apt install -y build-essential git pkg-config ninja-build python3-venv \
  python3-dev libglib2.0-dev libpixman-1-dev zlib1g-dev libfdt-dev \
  libffi-dev libegl-dev libgles-dev liblzo2-dev libusb-1.0-0-dev libslirp-dev \
  libavcodec-dev libavutil-dev libswscale-dev p7zip-full 7zip zstd ffmpeg \
  sox libsox-fmt-all pipewire-bin libxcb-cursor0 libxkbcommon-x11-0 curl
```

Clone the emulator repository (see the official [Audi A3 guide](https://github.com/blob/main/tools/mhi2/AUDI_A3.md)) and set up the Python virtual environment:

```bash
mkdir -p "$HOME/mhi2-repro" && cd "$HOME/mhi2-repro"
git clone --depth 1 --branch main https://github.com.git qemu
cd qemu
python3 -m venv .venv
source .venv/bin/activate
pip install -r tools/mhi2/requirements-audi.txt
```

---

### Step 4: Download the ARM Toolchain & Bootstrap Image

1. Download the tested xPack ARM bare-metal compiler (`13.3.1-1.1`):

```bash
mkdir -p "$HOME/mhi2-repro/toolchain" && cd "$HOME/mhi2-repro/toolchain"
curl -L -O https://github.com
tar -xzf xpack-arm-none-eabi-gcc-13.3.1-1.1-linux-x64.tar.gz
export PATH="$HOME/mhi2-repro/toolchain/xpack-arm-none-eabi-gcc-13.3.1-1.1/bin:$PATH"
arm-none-eabi-gcc --version
```

2. Download the pre-built BootROM/NOR/eMMC bootstrap (`bootstrap-v1` from [`iscle/qemu-mhi2`](https://github.com)):

```bash
mkdir -p "$HOME/mhi2-repro/bootstrap" && cd "$HOME/mhi2-repro/bootstrap"
curl -L -O https://github.com
tar --zstd -xf mhi2-bootstrap-v1.tar.zst
```

---

### Step 5: Copy Firmware to Linux FS & Build the Emulator

> [!TIP]
> Copy `au37x.7z` from `/mnt/c/mib2/` into Ubuntu's native Linux filesystem first—reading large `.7z` archives directly over `/mnt/c/` can trigger `7z` `E_FAIL` errors. (It's not required but you should do this to prevent potential errors)

```bash
cp /mnt/c/mib2/au37x.7z "$HOME/mhi2-repro/au37x.7z"
cd "$HOME/mhi2-repro/qemu"
source .venv/bin/activate
export PATH="$HOME/mhi2-repro/toolchain/xpack-arm-none-eabi-gcc-13.3.1-1.1/bin:$PATH"

python tools/mhi2/build_audi.py \
  --firmware audi-a3 \
  --archive "$HOME/mhi2-repro/au37x.7z" \
  --bootstrap "$HOME/mhi2-repro/bootstrap/bootstrap-v1" \
  --output "$HOME/mhi2-repro/audi-build" \
  --jobs 4
```

---

### Step 6: Fixes for Black Screen, Watchdog Resets & Smooth Performance

#### 1. Force WSLg Hardware GPU Acceleration (`D3D12`)
By default, Mesa inside WSL2 may fall back to `llvmpipe` CPU rendering, taking >2,000 ms to compile the first Kanzi shader and tripping QNX's `MIB_DM_watchdog` timer (causing a black screen loop). Force WSL2's `D3D12` GPU driver:

```bash
GALLIUM_DRIVER=d3d12 bash "$HOME/mhi2-repro/audi-build/run.sh"
```

#### 2. Fix Watchdog Resets & Tune Speed (`-icount`)
On lower-wattage laptop CPUs (such as an Intel N200), QNX's IOC service manager watchdog (`[OOC.IOC] FATAL: Did not receive a service manager alive for 253 seconds -> request MMX reset`) can trigger before boot finishes. Scaling QEMU's virtual clock with `-icount` fixes this.

<details>
<summary><strong>Click to expand: Watchdog & Animation Speed Tuning Commands</strong></summary>

**Safe boot / slower CPUs (`shift=2`):**

```bash
cp "$HOME/mhi2-repro/qemu/tools/mhi2/debug_shell_local.py" "$HOME/mhi2-repro/qemu/tools/mhi2/debug_shell_local.py.bak"
sed -i "s/'-serial','stdio'\]/'-serial','stdio','-icount','shift=2'\]/" "$HOME/mhi2-repro/qemu/tools/mhi2/debug_shell_local.py"
```

**Faster animations (`shift=1`, once shaders are cached):**

```bash
sed -i -E "s/'shift=[0-9]+'/'shift=1'/" "$HOME/mhi2-repro/qemu/tools/mhi2/debug_shell_local.py"
```

</details>

#### 3. Eliminate Every-10-Second Micro-Stutters
`debug_shell_local.py` captures a QMP `.ppm` screenshot every 10 seconds by default. Disable that timer for smoother UI animations:

```bash
sed -i "s/nextshot=time.monotonic()+10/nextshot=time.monotonic()+999999/g" "$HOME/mhi2-repro/qemu/tools/mhi2/debug_shell_local.py"
```

#### 4. Optimize WSL2 Memory on 8 GB RAM Systems
In **Windows PowerShell**, create `%USERPROFILE%\.wslconfig` so WSL2 gets 4.5 GB RAM and all 4 CPU cores without starving Windows:

```powershell
@"
[wsl2]
memory=4500MB
processors=4
swap=2GB
guiApplications=true
"@ | Out-File -FilePath "$env:USERPROFILE\.wslconfig" -Encoding ascii
wsl --shutdown
```

#### 5. Save a Permanent `audi` Terminal Shortcut

```bash
echo "alias audi='GALLIUM_DRIVER=d3d12 bash \$HOME/mhi2-repro/audi-build/run.sh'" >> ~/.bashrc && source ~/.bashrc
```

Now you can start the emulator anytime by simply typing `audi`.

---

### Step 7: Reclaim ~15 GB of Build Space

<details>
<summary><strong>Click to expand: Cleanup Temporary Build Files</strong></summary>

Once `audi-build` is working, delete the temporary firmware archives, intermediate disk images, and toolchain tarballs:

```bash
rm -rf /mnt/c/mib2/au37x.7z \
       "$HOME/mhi2-repro/au37x.7z" \
       "$HOME/mhi2-repro/audi-build/firmware" \
       "$HOME/mhi2-repro/audi-build/media/base" \
       "$HOME/mhi2-repro/audi-build/media/main-ifs" \
       "$HOME/mhi2-repro/audi-build/media/runs" \
       "$HOME/mhi2-repro/toolchain" \
       "$HOME/mhi2-repro/bootstrap"
```

</details>

---

### Controls & What Works

| Action | Key / Input |
| :--- | :--- |
| **Rotate Rotary Knob** | `Up` / `Down` / `Left` / `Right` arrow keys (or scroll over virtual knob) |
| **Press Knob (Select)** | `Enter` (or click the virtual knob) |
| **Menu / Back** | `M` / `Esc` |
| **Red Engineering Menu** | Hold `NAV/MAP` + `RADIO` on the virtual button panel |

* **Working Features:** Full 3D Audi MMI carousel UI, Radio/Media/Navigation/Car menu layouts, boot splash animation (`splash.canim`), and Red Engineering Menu.
* **Limitations:** Vehicle telemetry sub-menus (TPMS, Oil Level, Lighting) show *"currently unavailable"* because no live CAN/MOST car gateway is attached.

* Source and licensing
The fork is based on iscle/qemu-mhi2, which is based on official QEMU github page. MHI2-specific and FPK1 changes are experimental and include AI-assisted work; they are not intended as upstream QEMU submissions. QEMU and third-party source retain their existing copyright and license notices; see COPYING and COPYING.LIB. Firmware and captured bootstrap data are separate from the emulator source; the source license does not grant rights to redistribute those assets.
