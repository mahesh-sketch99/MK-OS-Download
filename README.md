# MK OS for the CMF Phone 2 Pro (A001)

**MK OS 1.0, public preview.** A custom Android 17 system built on [GrapheneOS](https://grapheneos.org/) and the Android Open Source Project, with a black, dark grey and red look, app isolation and Silent SOS.

**[Download MK OS 1.0 public preview](../../releases)**

> [!WARNING]
> **This is a test preview. Read this first.**
>
> - **4G calling (VoLTE) does not work in this version.** Jio works only on 4G and 5G, so **Jio calls do not work at all**. Calls on other networks work only where the phone can fall back to 2G or 3G.
> - **Do not rely on this version for emergency calls.**
> - **These exact files have never been started on a real phone.** The tests below ran on a computer version (emulator) of the same system with the same signing keys. The same system code runs on the developer's own phone, signed with other keys.
> - Installing it **erases everything** on the phone and needs an **unlocked bootloader**, which makes the phone less secure. Do not keep important or private data on it.
> - There are no automatic updates. The security patch level is 5 December 2026.
> - You install it at your own risk. Keep the original firmware ready before you start.

## Features

### Look
- Black background, dark grey panels and strong red buttons, with dark mode on by default.
- MK OS wallpaper with a red K on the home and lock screens.
- Matching one-colour app icons, a 5 x 5 home screen and an MK OS start-up animation.

### Privacy and security
- **App isolation:** apps you install cannot see each other, talk to each other directly or find out which other apps are on the phone.
- **Google Play in a sandbox (MK Sandbox):** Google Play is not included. If you install it from MK Store, it runs like a normal app, without special rights.
- **GrapheneOS protections:** hardened memory, network and sensor permissions for each app, storage scopes, contact scopes and more.
- SELinux is enforcing and your data is encrypted.
- **Duress password:** a second password that erases the phone. The page says clearly what it does.

### Silent SOS
- Set a second 4-digit PIN in **Settings > Security & privacy > Device unlock > Silent SOS**.
- If you type that PIN on the lock screen, the screen stays black and the phone sends your location by SMS to up to five contacts you chose.
- It goes on until a contact answers or you enter your real PIN.
- It needs a SIM that can send SMS. **It does not call the police or any emergency service, and it is not a replacement for them.** Test it with your own contacts first.

### Included apps
MK Store, MK OS Browser, MK Audit, Phone, Messaging, Contacts, Camera, Gallery, Calendar, Clock, Calculator, Files, PDF Viewer, Music, a screen reader, text to speech and encrypted backup.

### Other
- Both SIM slots for mobile data, and a switch that keeps mobile data on in flight mode.

## Which phone

Only the **CMF Phone 2 Pro, model A001, Indian version** (codename Galaga). It was made for the firmware **Nothing OS B4.1-260615-1653**. Another version may not start. Do not install it on any other phone.

## Install

You need a computer with Google's [platform-tools](https://developer.android.com/tools/releases/platform-tools) (adb and fastboot), a USB cable, and **the full original firmware of exactly the version your phone runs**. You need that firmware for `vbmeta.img` in step 4 and to go back later.

**1. Save your data and charge the phone** to more than 60 %. Everything on the phone will be erased.

**2. Download** `system.img`, `system_ext.img`, `product.img` and `SHA256SUMS` from the [release](../../releases) into one folder. Check the files:

```
sha256sum -c SHA256SUMS
```

On Windows, use `Get-FileHash system.img` in PowerShell for each file and compare the results with `SHA256SUMS`.

**3. Unlock the bootloader** (this erases the phone). In Nothing OS, open **About phone** and tap the build number seven times. In **Developer options**, turn on **OEM unlocking** and **USB debugging**. Then run:

```
adb reboot bootloader
fastboot flashing unlock
```

Confirm on the phone with the volume and power buttons.

**4. Turn off the start-up check** with the original `vbmeta.img` of your firmware. In the bootloader:

```
fastboot --disable-verity --disable-verification flash vbmeta vbmeta.img
```

**5. Go to the second fastboot mode (fastbootd).** On this phone the way goes through recovery:

```
fastboot reboot recovery
adb reboot fastboot
fastboot getvar is-userspace
fastboot getvar snapshot-update-status
```

The answers must be `is-userspace: yes` and `snapshot-update-status: none`. If not, stop here. On Windows the phone may need the "Android ADB Interface" driver again in every mode.

**6. Install MK OS and erase the old data:**

```
fastboot flash system system.img
fastboot flash system_ext system_ext.img
fastboot flash product product.img
fastboot -w
fastboot reboot
```

The phone shows a warning about the unlocked bootloader at every start. That is normal. The first start can take a few minutes.

**Never write anything to the `logo`, `preloader` or `lk` partitions.** A wrong file there can stop the phone from starting.

## Go back to Nothing OS

Do step 5 again, then install the original `system.img`, `system_ext.img` and `product.img` of your firmware in the same way. Run `fastboot -w`, go to the bootloader, install the original `vbmeta.img` without the two `--disable` options, and restart. Lock the bootloader again only when every part is original, or the phone may not start.

## Known limits

- No VoLTE and no Wi-Fi calling, because the phone maker's calling software may not be shared here.
- SMS may not work on Jio.
- If the screen flickers when you touch it, keep it at 90 Hz with these two commands (USB debugging must be on):

  ```
  adb shell settings put system min_refresh_rate 90.0
  adb shell settings put system peak_refresh_rate 90.0
  ```

- Some banking and payment apps refuse to run on a phone with an unlocked bootloader.
- The start-up animation still shows the K in green.
- Android's virtual machine feature does not work on this phone.
- MK Store, location, time and connection checks use servers run by the GrapheneOS project.

## Tests of this version

| Test | Result |
| --- | --- |
| Start with empty data, signed with the MK OS keys (emulator) | Passed. SELinux enforcing, no crashes |
| System test (emulator) | 106 of 106 checks passed |
| App isolation between two test apps (emulator) | Passed in both directions, for the tested paths |
| Silent SOS with a pretend SIM and three pretend contacts (emulator) | 67 of 68 checks passed in the first run. One permission check failed after the random-touch test; it passed on a fresh start, and Silent SOS restored its missing permissions by itself when it started |
| Every file compared with the version on the developer's phone | Same access rights and security labels. Content differs only in signatures and in the planned changes |
| Search for private data and phone maker files inside every app | None found |
| Signature of the three image files | Correct |
| **Start on a real phone** | **Not tested yet** |
| **Calls, SMS, camera, fingerprint and battery with these files** | **Not tested yet** |

## Credits and licences

See [CREDITS.md](CREDITS.md). MK OS is an independent project. GrapheneOS, Google, Nothing and CMF do not make, support or endorse it.
