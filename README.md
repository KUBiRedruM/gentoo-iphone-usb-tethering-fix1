# Gentoo Linux: iPhone USB-C Tethering (`ipheth` + `usbmuxd`) Fix

A complete troubleshooting log of every issue encountered while setting up iPhone USB-C Personal Hotspot tethering on Gentoo Linux (`6.18.65-gentoo-dist-bin` with OpenRC), along with the exact root cause and working solution.

---

## Problems Encountered & How Each Was Fixed

### 1. Missing `usbmuxd` & `libimobiledevice` Packages
* **Symptom:** The kernel detected the iPhone (`idVendor=05ac, idProduct=12a8`) and loaded `ipheth`, but no USB Ethernet interface appeared in `ip link show`.
* **Cause:** Unlike binary distros (Arch, Parrot), Gentoo does not include `usbmuxd` or `libimobiledevice` by default, so the iPhone never switched to USB configuration 4 (tethering mode).
* **Fix:** Installed both packages (using `--getbinpkg` / `-g` to download pre-built binaries quickly):
  ```bash
  emerge -avg app-pda/usbmuxd app-pda/libimobiledevice
  ```

### 2. No OpenRC Init Script for `usbmuxd`
* **Symptom:** Running `rc-service usbmuxd start` returned `service 'usbmuxd' does not exist`.
* **Cause:** On Gentoo, `usbmuxd` is not run as a persistent OpenRC service; it is triggered on-demand by `udev` rules when an iPhone is plugged in.
* **Fix:** Reloaded `udev` rules after package installation:
  ```bash
  udevadm control --reload-rules && udevadm trigger
  ```

### 3. Missing `/var/lib/lockdown` Directory & Wrong Group Ownership
* **Symptom:** `idevicepair pair` returned `No device found`, and `usbmuxd` remained stuck in a background retry loop. Attempting `chown -R usbmux:usbmux /var/lib/lockdown` failed with `invalid group: usbmux:usbmux`.
* **Cause:** On Gentoo, the `usbmux` system user (`uid=418`) has primary group **`usb` (`gid=85`)**, not `usbmux`. Because `/var/lib/lockdown` did not exist or lacked `usbmux:usb` ownership, `usbmuxd` could not save pairing records.
* **Fix:** Verified the user's group via `id usbmux`, created `/var/lib/lockdown`, and assigned ownership to `usbmux:usb`:
  ```bash
  mkdir -p /var/lib/lockdown
  chown -R usbmux:usb /var/lib/lockdown
  chmod 755 /var/lib/lockdown
  ```

### 4. Stuck Background `usbmuxd` Process
* **Symptom:** Running `usbmuxd -f -v` exited immediately with `Another instance is already running (pid 910)`.
* **Cause:** The initial `udev`-spawned `usbmuxd` process started before `/var/lib/lockdown` existed and hung while waiting for pairing.
* **Fix:** Killed the stale `usbmuxd` process, launched `usbmuxd -f -v` to complete the initial pairing handshake (`StartSession success`), and tapped **Trust** on the unlocked iPhone.

---

## Final Working Solution (Quick Setup Guide)

If setting up iPhone USB tethering on a fresh Gentoo OpenRC system:

1. **Install `usbmuxd` and `libimobiledevice`:**
   ```bash
   emerge -avg app-pda/usbmuxd app-pda/libimobiledevice
   ```
2. **Create the lockdown pairing directory with Gentoo's `usbmux:usb` ownership:**
   ```bash
   mkdir -p /var/lib/lockdown
   chown -R usbmux:usb /var/lib/lockdown
   chmod 755 /var/lib/lockdown
   ```
3. **Reload `udev` rules:**
   ```bash
   udevadm control --reload-rules && udevadm trigger
   ```
4. **Pair the iPhone:**
   * Unlock your iPhone and enable **Settings -> Personal Hotspot -> Allow Others to Join**.
   * Plug in the USB-C cable and tap **Trust** when prompted (or run `idevicepair pair`).
5. **Enable `dhcpcd` so hotplugged USB interfaces connect automatically:**
   ```bash
   rc-update add dhcpcd default && rc-service dhcpcd start
   ```
