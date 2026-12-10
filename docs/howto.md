# How to

**Read [legal.md](legal.md) first.** You need a Galaxy Fit3 (SM-R390) on exactly `R390XXU0AZA3` (see [Check your firmware version](#check-your-firmware-version)), charged to 50 % or more; an Android phone ([On Android](#on-android)), or a PC: Linux with a Bluetooth adapter (or Windows: see [On Windows](#on-windows)), Python 3
(numpy, Pillow) and `arm-none-eabi-gcc` (the command-line route below); and **the stock package** `stock-aza3.bin` (SHA-256 `25e692badec82afe111c517c19c5dbdb1d28c8558c2b027143c43f5c8d05998a`, from your own watch if it still holds it (`f3_stock.py`, see [status.md](status.md)) or e.g. from the fit3-flasher project).
Keep a copy of it: flashing it is the way back.

## Check your firmware version

The build and the flasher work only with **exactly `R390XXU0AZA3`**. The version of a different build has other addresses, so our code would land in the wrong place; the build refuses it, and you should not try to get around that. Check before you do anything:

- **On the band:** Settings > About band > Software information. The line to look for is `R390XXU0AZA3`.
- **In the Galaxy Wearable app (phone):** Band settings > About band > Software information (the band must be connected).

If the version differs, do not flash: other versions are not supported (see [status.md](status.md)).

## On Android

`android/` is the app: Kotlin for the screens and the Bluetooth socket, and **the same Python** as the command line (`f3_link`, `f3_flash`, `f3x_install`, `f3_pull`, `build_package`, run by Chaquopy; nothing is copied, the build gathers the files from `src/`).
Gradle also compiles our loader in two forms (without the reply keyboard, and with every layout; the phone chooses the layouts by rewriting the table `KB_ORDER` in the package it builds), draws the icon and builds the example apps, with `android/tools/make_variants.py`, and puts them in the apk: about 50 kB in all. Nothing of Samsung's is in the apk.

- **Ready APK:** signed builds are attached to the [Releases](https://github.com/yksen/fit3-toolkit/releases) (SHA-256 in the notes); CI (`.github/workflows/android.yml`) also keeps a 14-day artifact for each push to master.
- **Build:** JDK 21, the Android SDK (platform 35), a Python 3.8-3.13 on the PATH (`python3.12`, or `-PbuildPython=/path/to/python`), and for the loaders `arm-none-eabi-gcc`, numpy, Pillow and a Roboto TTF (`-PskipVariants` leaves them out: then the app can only upload a ready package in Debug).
  `cd android && ./gradlew assembleDebug`; the apk (about 45 MB, mostly the Python runtime for two CPU types) is not committed.
- **The wizard (Setup tab):**
  1. *Prepare:* check the watch's version (above), charge it; choose your copy of `stock-aza3.bin` (or *Download*, from a third party's repository, after a warning). The app shows its size, its SHA-256 and whether the structure, every checksum and the version are right.
  2. *Factory reset* the watch ([section 5](#5-the-very-first-flash-expect-a-factory-reset)): everything on it is erased.
  3. *Connect:* pair the watch in Android's Bluetooth settings (not in Galaxy Wearable), pick it in the list, *Test the connection* (reads only). The address stays on the phone.
  4. *Options:* the reply keyboard and any set of its languages (the first one picked is the fallback), the Bluetooth patches (on by default: without them nothing can be installed from a phone or PC).
  5. *Build:* the phone patches your stock package with our loader (a few seconds) and validates the result in process.
  6. *Install:* uploads, optionally reads everything back and compares it (a switch, on by default), then starts the update. It asks twice (the second time you type `FLASH`) and runs in a foreground service. Do not touch the watch for several minutes.
  7. *Done:* the hub is in the app list; the *Apps* tab installs apps. You can build the package again without the Bluetooth patches ([section 4](#4-the-bluetooth-patches-and-closing-the-door-when-you-are-done)).
- **Updates:** the Debug tab can look at the newest [release](https://github.com/yksen/fit3-toolkit/releases), download its APK, check it against the SHA-256 of the release and hand it to Android's installer (Android accepts it only if it is signed with the same key as the installed app). Nothing is contacted until you press *Check for updates*; a switch there makes the app check at start-up, and it is off by default.
- **A byte-level detail:** the package built on the phone is identical to the PC's except in the four English language files, whose zlib streams differ (the phone's zlib compresses differently); their content is identical and the result passes `validate_fwd`. The watch accepted such a package (status.md).

## The command-line route

The rest of this page is the same procedure from a PC (the app runs this same Python), for advanced users and for development: build a package, flash it, install apps, and what can go wrong on the way.

## 1. Build a package

```
python3 -I src/build_firmware.py stock-aza3.bin out.bin                                    # the default: Application Hub, no apps built in (install every app later as .f3x)
python3 -I src/build_firmware.py stock-aza3.bin out.bin --hub tennis,counter,dice,mars      # optional: the hub with these demo apps built in (order = list order)
python3 -I src/build_firmware.py stock-aza3.bin out.bin --app tennis                        # optional: one app owns the entry, no hub
```

Options: `--label "..."` (the name in the app list; more than 11 characters wraps onto two lines), `--slot` (see below), `--languages all` (rename the entry in every language file; untested outside English),
`--no-icon`, `--no-install` (a hub without the loader of `.f3x` apps), `--no-native-transitions` (apps open inside the hub's window, without the slide: the fallback), `--no-bluetooth-patches` (see section 4).
The build compiles the watch code, draws the icons, patches your stock package, repairs every checksum, runs `validate_fwd.py` on the result and prints how much of the free flash it used. It refuses a stock
package that is not exactly R390XXU0AZA3. To see what changed: `python3 -I src/firmware/fwx.py list out.bin`.

**Which entry is replaced:** World Clock unless you pass `--slot`. `--list-slots` shows the choices (Health, Media Controller, Find My Phone, Weather, Calendar, Timer, Alarm, Stopwatch, World Clock, Camera Remote,
Calculator; Settings is refused because it would lock you out of the watch's settings), e.g. `--slot Calculator` or `--slot 0x8c`. Only World Clock was tried on a real watch; the others are built and tested in
the emulator. The entry you replace is gone (Alarm, Timer and Stopwatch may keep timers running; Weather, Media Controller and Health get data from the phone), and it must be visible in the app list (World Clock
and Camera Remote are shown only when enabled in the phone app).

### The reply keyboard (optional)

```
python3 -I src/build_firmware.py stock-aza3.bin out.bin --reply-keyboard --kb-lang pl,en
```

`--reply-keyboard` adds a *Write reply* row to the page of quick replies of a notification (the page the reply icon opens); it opens a QWERTY or T9 keyboard and sends the text to the phone as the reply.
`--kb-lang` lists the layouts to build in (`en` is the default; `pl pt es fr de it nl cs sk hu hr sl ro sv nb is tr lt lv et ca ga sq`, or `all`). With more than one, the watch's system language
chooses (the first of the list is the fallback), and the language button in the keyboard's header switches it. It needs a Roboto TTF for the font: found with `fc-match`, or pass `--kb-font file.ttf`.
It costs 10 to 25 kB of the free flash depending on the languages, and works with `--app` and `--hub`. To remove it, build and flash again without the option. Details, limits and what was tried on a
watch: [replies.md](replies.md).

## 2. Flash it from the PC: `src/device/f3_flash.py`

No phone app needed. The protocol is in [protocol.md](protocol.md); each stage is a separate command:

```
export F3_ADDR=AA:BB:CC:DD:EE:FF                                              # your watch's Bluetooth address (its name is "Galaxy Fit3 (xxxx)"); where to find it: see below
python3 -I src/device/f3_flash.py out.bin                                     # plan: checks the package on the PC, touches nothing
python3 -I src/device/f3_flash.py out.bin --upload --verify                   # copies it to the watch, checks the size, reads it all back; installs nothing
python3 -I src/device/f3_flash.py out.bin --upload --verify --start-update    # also starts the installation (you type FLASH); it cannot be cancelled
```

- The package must pass `validate_fwd.py` or nothing is sent. Without `--start-update` nothing is installed, so an interrupted upload is harmless: run it again.
- `--verify` reads the whole file back and compares it: the only check that the *content* arrived intact (without it only the length is checked). It takes about 17 minutes against 2 for the upload.
- The watch must be in range and connectable (with our patches it is always connectable but **not visible in scans, so you must give its address**; see "Your watch's Bluetooth address" below), Samsung's Galaxy Wearable app closed on the phone (one client at a time), and it must already carry our Bluetooth patches (any package built here has them by default). Do not touch the
  watch during the installation.
- A time-stamped log of the protocol events (never the package's bytes) goes to `local/logs/f3_flash-<time>.log`; `--log PATH` and `--no-log` change that.

## 3. Install apps without flashing (the hub)

Open the hub once after flashing (it creates `/user/hub`), then:

```
python3 -I src/f3x/build_f3x.py src/watch/apps/dice.c dice.f3x --icon-kind dice      # build an app as a file (or your own .c file)
python3 -I src/device/f3x_install.py list                                            # the sixteen slots, read only
python3 -I src/device/f3x_install.py install dice.f3x                                # first free slot; the same name updates in place
python3 -I src/device/f3x_install.py remove --slot 3                                 # or: long press the app's row in the hub (there you can also move it in the list)
```

The format, how to write an app and the limits: [f3x.md](f3x.md).

### Your watch's Bluetooth address

With our patches the watch does not show up in a scan, so look the address up once. The watch is visible on the setup screen after a factory reset: run `bluetoothctl scan on` and note the address of "Galaxy Fit3 (xxxx)" (`bluetoothctl devices`). Once the watch has been paired with the PC, `bluetoothctl devices Paired` lists it. On the phone, the paired-devices list in Android's Bluetooth settings (the gear next to the watch) may show the address too; we have not checked what each version of Android shows.

## 4. The Bluetooth patches, and closing the door when you are done

Every package built here carries two one-instruction **Bluetooth patches** ([firmware.md](firmware.md)). They let this PC flash the watch, and they have a price: the watch is **always
connectable (not visible in scans), and its file service accepts a connection without pairing from anyone in range**. It can read files and write `/user` files and a firmware package, and we saw no signature check on the firmware
(only CRCs). Treat a watch with these patches as open to anyone near it.

When you are finished, build the **final package without them** and flash it last: `python3 -I src/build_firmware.py stock-aza3.bin final.bin --no-bluetooth-patches`. The watch then behaves as from the
factory. The price: **to flash it again you need the serial service, which stock firmware offers only on the setup screen after a factory reset**, and nothing more can be installed from the PC. Apps already
installed keep working. Flashing the genuine `stock-aza3.bin` also removes the patches (and our code). A package without the patches was built and validated but **has not been flashed**.

**A middle way, tried on a second watch** (2026-11-22, [issue #3](https://github.com/yksen/fit3-toolkit/issues/3)): a package with only the second-client patch (`0x2c227f7a`), without `0x2c233820`. There is no option for it: it was built with a local change
to `build_package.py`. A PC that was not paired could no longer connect (`WinError 10060`, with the phone off and on), while the phone that runs Galaxy Wearable could still install `.f3x` apps once it asked
the watch to open the file service ([protocol.md](protocol.md#opening-the-service-on-request)). The PC can then no longer flash or install: a later flash needs a factory reset and the setup screen. Tried with one
unknown device only; spoofing the phone's Bluetooth address was not considered.

**Do not "Remove" the watch in Galaxy Wearable:** pairing it again needs a factory reset, which keeps the modified firmware but erases the installed `.f3x` apps. To fix a link, turn the phone's Bluetooth off
and on, or use "Disconnect".

## 5. The very first flash: expect a factory reset

On a watch that has only ever run Samsung's firmware, the serial service every tool here talks to is reachable only on the **setup screen shown after a factory reset**. So the first package must be flashed from
there (everything on the watch is erased; pair it with the phone again afterwards). Later flashes need no reset as long as the package carries the Bluetooth patches. This comes from the notes of the author of
the first patches (Musicalista). Our own watch was patched before this project began; **a second watch confirmed it** from Windows (2026-11-22, [issue #3](https://github.com/yksen/fit3-toolkit/issues/3)):
on the setup screen, reads worked without pairing but the upload needed the watch paired with the PC ([On Windows](#on-windows)); the package installed and the watch came back to the setup screen.

## 6. Going back, and what can go wrong

Flash `stock-aza3.bin` the same way. A watch that does not boot cannot be flashed over Bluetooth, so never flash a package that did not pass `validate_fwd.py` (the build runs it) and never touch code that runs
at boot: nothing of ours does. A mistake in our code shows only when the entry is opened; the watch still boots and can be flashed again.

## On Windows

Seen on a second watch (2026-11-22, Windows 11 Home, Intel Wireless Bluetooth, [issue #3](https://github.com/yksen/fit3-toolkit/issues/3)); the rest of this page was written for Linux.

- **Python:** the native Windows Python (3.11 there) has `socket.AF_BLUETOOTH` and `BTPROTO_RFCOMM`, so every tool runs without WSL. `arm-none-eabi-gcc` 14.2.1 built the apps (with `-Werror`).
  Set the address with `$env:F3_ADDR = "AA:BB:CC:DD:EE:FF"` in PowerShell, or `set F3_ADDR=AA:BB:CC:DD:EE:FF` in cmd.
- **Pair the watch with Windows before an upload** (Settings > Bluetooth & devices > Add device; on the setup screen the watch shows up as "Galaxy Fit3 (xxxx)"). Without pairing, reads and small
  commands work, but an upload stops at the first block: `300`, then `330` for the `33bin,...` command, then no `310` for the first 39,604-byte block (30 s timeout); sending the block in smaller pieces
  did not help. Once paired, the same `f3_flash.py` ran unchanged (58 to 70 kB/s). Whether Linux needs the pairing on the setup screen is not known.
- **Restart the watch before a flash, and after any interrupted session.** After a session that died during an upload, the next writes time out after `330` until the watch is restarted; reads keep
  working. Seen three times: two `--start-update` runs that stopped at 76 % and 66 % (the blocks getting slower), and later an `f3x_install.py` install.
- **Turn the phone's Bluetooth off** (or at least Galaxy Wearable) while the PC talks to a patched watch: otherwise the connection fails with `WinError 10060`.
- **Pair the PC again after setting the watch up with the phone:** the watch forgets the PC then, and `f3x_install.py` needs the pairing again.
- **Git Bash** rewrites arguments that look like paths: `/nand/...` becomes `C:/Program Files/Git/nand/...`, which `f3_pull.py` refuses. Prefix the command with `MSYS_NO_PATHCONV=1`, or use PowerShell.

## Pull fonts and images from your watch (read-only, optional)

For the emulator screenshots (`src/emu/screenshot.py` needs the Roboto fonts) and for studying the resources:
`python3 -I src/device/f3_pull.py local/assets/fonts /nand/system/font/FONT_ROBOTO_22_GBK_en.bin`. Only files under `/nand/system/font/` and `/nand/system/image/` are accepted, nothing is written to the watch,
and the files are Samsung's: keep them in `local/` and do not redistribute them.

## Tests

No watch needed. `src/firmware/test_build_package.py`, `src/device/test_f3_flash.py`, `src/device/test_f3x_install.py`, `src/device/test_f3_lib.py`, `src/f3x/test_f3x_format.py` and the emulator tests of [src/emu](../src/emu/README.md)
(they need `local/firmware/stock-aza3.bin`; the emulator needs its venv).
