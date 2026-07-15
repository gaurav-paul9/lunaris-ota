# Instructions

## Requirements

1. Device with OxygenOS(12R)/ColourOS(Ace3) version 16.0.5.702 or higher

2. Install the current build again using local install to ensure both slots have the same firmware

3. Unlocked Bootloader

---

# Flashing Instructions

## Clean Flash

1. Reboot to bootloader

2. Flash boot, init_boot, vendor_boot, dtbo, vbmeta and recovery images

```bash
fastboot flash boot boot.img
fastboot flash dtbo dtbo.img
fastboot flash init_boot init_boot.img
fastboot flash vbmeta vbmeta.img
fastboot flash vendor_boot vendor_boot.img
fastboot flash recovery recovery.img
```

3. Reboot to recovery

4. Format data

5. Sideload ROM zip

```bash
adb sideload /path/to/zip
```

6. If it asks for Yes/No prompt for installing additional packages, select No if you don't flash anything

7. Reboot

---

# Updating to a Newer Build (Dirty Flash)

1. Reboot to recovery

2. Sideload ROM zip

3. Reboot

---

# If Sideloading ROM Gives Error 7

1. Reboot to recovery

2. Enter fastbootd

```bash
fastboot wipe-super super_empty.img
```

3. Enter recovery

4. Format data

5. Sideload the ROM zip

6. Reboot

---

# To Pass Integrity

1. Go to Settings > Singularity > System > Spoofing

2. First Fetch Pixel Beta fingerprint (any Latest/Canary)

3. Go to Tricky store and Import valid keybox

4. In Manage Target apps select these apps:
   - Play store
   - Play services
   - Google service frameworks

   Select Auto (or select whichever works fine) for all three

5. Then clear play store data (or just force stop) then check integrity and It will be passed if your keybox is valid

---

# To Get Root Access with KSUN+SUSFS

1. Download KSUN boot.img given in the release post

2. Reboot to bootloader

3. Flash that boot img by:

```bash
fastboot flash boot boot-ksun.img
```
