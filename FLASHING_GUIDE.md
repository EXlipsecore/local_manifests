# ⚡ Instructions — Flash ROM on Aston & AstonC

> 📦 **Note:** Firmware is included in all builds.
>
> 🧩 **GAPPS & VANILLA:** Flashing steps are the same for both. Always use the `*.img` files (or extract `img.zip`) from the same folder as your ROM ZIP. Switching between GAPPS and VANILLA requires a Clean Flash.
>
> 🔒 **Root:** All builds are unrooted by default. See **Optional Root** at the bottom if you want root.

---

## 1️⃣ Method 1 — Clean Flash (Fastboot + Sideload)

> ✅ No slot or firmware requirements. Can be flashed over any ROM.

**1.** 🔌 Reboot into bootloader mode.

**2.** 💾 Extract `img.zip` (or use the individual `.img` files) from your chosen (**GAPPS** or **VANILLA**) folder and flash the base images:

```bash
fastboot flash boot boot.img
fastboot flash dtbo dtbo.img
fastboot flash init_boot init_boot.img
fastboot flash vbmeta vbmeta.img
fastboot flash vbmeta_system vbmeta_system.img
fastboot flash vendor_boot vendor_boot.img
fastboot flash recovery recovery.img
```

**3.** ♻️ Reboot into recovery:

```bash
fastboot reboot recovery
```

**4.** 📲 Put recovery into sideload mode (**Apply update → Apply from ADB**), then sideload the ROM ZIP:

```bash
adb sideload <ROM-file>.zip
```

**5.** ❓ If recovery asks whether to install additional packages:
- Select **No** for **GAPPS** or pure **VANILLA**.
- Select **Yes** only if you need to flash an additional ZIP for **VANILLA**.

**6.** 🧹 Format data / factory reset.

**7.** 🚀 Reboot to system.

---

## 🔄 Dirty Flash (Same Variant Update)

> ⚠️ Only for **GAPPS → GAPPS** or **VANILLA → VANILLA**.
>
> 🔁 **If you use root:** Updating restores the clean unrooted `boot.img`. Re-flash `boot-ksunSUSFS.img` afterward if you want root back.

### Option A — Local Update (No PC Needed)

**1.** 📥 Download the new ROM ZIP on your phone.

**2.** ⚙️ Go to **Settings → System → System updates** → tap **⋮ (menu) → Local update** → select the ROM ZIP.

**3.** ⏳ Wait for it to finish, then tap **Reboot** *(do **not** format data)*.

### Option B — Recovery Sideload / Flash

**1.** ♻️ Reboot into recovery.

**2.** 📲 Sideload (or flash in AERA / OrangeFox) the new ROM ZIP:

```bash
adb sideload <ROM-file>.zip
```

**3.** 🚀 Reboot to system *(do **not** format data)*.

> 💡 **Facing any issues after Dirty Flash / Local Update?**
> Run **Local update** (or flash the ROM ZIP), then **reboot into recovery → Format data / factory reset** and reboot. If it still fails to boot, do a full **Clean Flash** using Method 1.

---

## 🛠️ Fix for Any Sideload Error

**1.** ♻️ Reboot into recovery.

**2.** ⚡ Enter fastbootd/fastboot from the recovery menu, or run:

```bash
# Enter fastbootd or bootloader
fastboot reboot fastboot       # fastbootd
# or
fastboot reboot bootloader     # bootloader

# Wipe super partition
fastboot wipe-super super_empty.img
```

**3.** 📲 Enter recovery from the menu, or run:

```bash
fastboot reboot recovery
```

**4.** 🧹 Format data.

**5.** 📂 Sideload the ROM ZIP:

```bash
adb sideload <ROM-file>.zip
```

**6.** 🚀 Reboot to system.

---

## 2️⃣ Method 2 — AERA Recovery

> Use OrangeFox or Method 1 instead if AERA does not boot or shows a black screen.

**1.** 🛠️ Reboot into bootloader and flash **AERA Recovery** (from the release post):

```bash
fastboot flash recovery <aera-recovery>.img
fastboot reboot recovery
```

**2.** 📂 In AERA Recovery, select the ROM ZIP, then swipe to flash it.

**3.** ♻️ After flashing completes, reboot back into recovery. AERA may not allow formatting immediately after installation.

**4.** 🧹 Format data / factory reset *(skip this step if doing a Dirty Flash)*.

> ⚠️ **Formatting may take two attempts.** If recovery restarts during formatting, wait for the menu to load, format data again, then reboot.

**5.** 🚀 Reboot to system.

---

## 3️⃣ Method 3 — OrangeFox Recovery

> Use OrangeFox only for custom ROMs. Do not flash stock firmware with this method.

**1.** 🛠️ Reboot into bootloader and flash **OrangeFox Recovery**:

```bash
fastboot flash recovery <orangefox-recovery>.img
fastboot reboot recovery
```

**2.** 📂 In OrangeFox, tap **Files**, select the ROM ZIP, then swipe to flash it.

**3.** ♻️ After flashing finishes, reboot back into recovery.

**4.** 🧹 Select **Wipe → Format Data**, type `yes`, then confirm *(skip this step if doing a Dirty Flash)*.

**5.** 🚀 Reboot to system.

---

## 4️⃣ Method 4 — Fastboot Firmware Flasher

> Use **FastbootFirmwareFlasher v2.0.0.6 or newer** to flash stock firmware or a compatible custom ROM package made specifically for Aston / AstonC. This will erase all data.

**1.** 📥 Download Fastboot Firmware Flasher and the required stock firmware or custom ROM ZIP.

**2.** 📦 Open Fastboot Firmware Flasher, unpack the ZIP, and extract `payload.bin` into image files.

**3.** 🔌 Boot the phone into bootloader mode and connect it to your PC.

**4.** 🛠️ Select the unpacked folder and start flashing.

**5.** ⏳ Wait for flashing to finish without disconnecting the phone.

**6.** 🚀 Reboot to system once done.

---

## 🔑 Optional Root (KernelSU-Next + SUSFS v2.4.0)

**1.** 🔌 Reboot into bootloader mode.

**2.** ⚡ Flash `boot-ksunSUSFS.img` from the download folder:

```bash
fastboot flash boot boot-ksunSUSFS.img
fastboot reboot
```

**3.** 🚀 Once booted, install the **KSU-Next APK** from the release post.

### 🧹 Remove Root Anytime

Reboot into bootloader mode and flash the unrooted `boot.img` (from the same ROM link / `img.zip`):

```bash
fastboot flash boot boot.img
fastboot reboot
