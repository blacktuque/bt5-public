# saber-tool

`saber-tool` is the bench tooling the organizers used on the badges, packaged
for players. With a debug probe on the badge you can see everything the badge
has saved and change any of it: handle, challenges, allegiance, talks, duel
record, and the badge's id, role and secret. It also flashes firmware.

Every change is signed with **your badge's own secret**, which the tool reads
off the badge. The badge accepts the result as genuine.

## Windows: the app

**`saber-tool-x86_64-windows.exe`** is the whole tool in one file, with a
window instead of a command line. There is nothing to install: put it anywhere
and double-click it. It needs Windows 10 or 11 on a 64-bit PC.

1. **Start it.** It isn't signed, so Windows may say "Windows protected your
   PC". Choose **More info**, then **Run anyway**.
2. **Follow the three steps on screen:** batteries in and switched on, plug the
   saber in, then hold **BOOTSEL** and tap **RESET**. The app notices the saber
   by itself.
3. **Set up USB access, once per computer.** Windows has no driver chosen for a
   saber in BOOTSEL mode. Press **Set up USB access** and agree when Windows
   asks: it puts Microsoft's own WinUSB driver on the saber, and downloads
   nothing. If that doesn't work, do it by hand with
   [Zadig](https://zadig.akeo.ie): pick **RP2 Boot (Interface 1)**, then
   **WinUSB**, then **Install Driver**. Don't pick Interface 0, which is the
   RPI-RP2 drive.

The **Saber** tab then shows everything the saber has saved. **Commands** has
every command below as a form. **Preview** shows what a change would do without
writing it. After a change the saber restarts, so put it back in BOOTSEL mode
for the next one.

Backups go in a `Saber backups` folder beside the app, or in your Documents if
it can't write there. Keep them private: they hold the saber's secret key.

Conference sabers have no USB port. Put one in a jig, or wire up a debug probe
(below), and plug that in instead: the app reads the saber through it by
itself, with no BOOTSEL mode. Take the saber out and the app notices within a
couple of seconds; put another in and it reads that one. Close the app before
using the probe with anything else.

The same file is also the command-line tool, for a terminal in its folder:
`.\saber-tool-x86_64-windows.exe --probe usb show`. It is a windowed program,
so the prompt comes back before the output does.

## Linux: the app

**`saber-tool-x86_64-linux.AppImage`** is the same app for a 64-bit Linux PC,
in one file with nothing to install.

1. **Download it and let it run.** In your file manager, open its
   **Properties** and turn on **Executable as Program** (the name varies), then
   double-click it. Or in a terminal:

   ```sh
   chmod +x saber-tool-x86_64-linux.AppImage
   ./saber-tool-x86_64-linux.AppImage
   ```

2. **Follow the three steps on screen** to put the saber in BOOTSEL mode, as on
   Windows.
3. **Set up USB access, once per computer.** If the app says the saber can't be
   opened yet, press **Set up USB access** and give your password. It installs
   the udev rule from [Setup](#setup) for you. If you have already done that
   step, you won't be asked.

Everything else is as on Windows, including the `Saber backups` folder beside
the app. With a command after it, the same file is the command-line tool:
`./saber-tool-x86_64-linux.AppImage --probe usb show`.

If it says it can't mount itself (FUSE is missing), add
`--appimage-extract-and-run`. On a Raspberry Pi, use the command-line
`saber-tool-aarch64-linux` below.

## macOS: the app

**`saber-tool-macos.zip`** is the same app for a Mac, Apple silicon or Intel,
with macOS 11 or newer.

1. **Download it and unzip it** (double-click), and move **Saber Tool** to
   Applications if you like.
2. **Allow it, once.** The app isn't registered with Apple, so the first time
   you open it macOS says it can't check it. Press **Done**, then go to
   **System Settings → Privacy & Security**, scroll down and press **Open
   Anyway**. On macOS 14 or older you can right-click the app and choose
   **Open** instead.
3. **Follow the three steps on screen** to put the saber in BOOTSEL mode. There
   is no driver to set up. If the Mac asks whether to allow the accessory to
   connect, allow it. A disk called RPI-RP2 appears too: ignore it, and the
   notice about not ejecting it.

Everything else is as on Windows, except that backups go in a `Saber backups`
folder in your home folder. The app is also the command-line tool:

```sh
"/Applications/Saber Tool.app/Contents/MacOS/saber-tool" --probe usb show
```

## Wiring

You need a CMSIS-DAP probe: a Raspberry Pi Debug Probe, or any RP2040 board
(a Pico or an RP2040-Zero) running Raspberry Pi's
[`debugprobe_on_pico`](https://github.com/raspberrypi/debugprobe/releases)
firmware.

| Probe (`debugprobe_on_pico`) | Badge J1 | Signal |
|---|---|---|
| GP2 | pin 1 (square pad) | SWCLK |
| GP3 | pin 2 | SWDIO |
| GND | pin 3 | GND |

If you'd rather use the test points, `TP4` is SWCLK and `TP3` is SWDIO.
**J2 is power, not SWD.** Don't wire the probe to it. Use short jumpers and
always connect ground.

### Over USB instead

A board with a USB-C port wired to the RP2040 needs no probe. The conference
badges don't have one. Put the badge in **BOOTSEL mode**: hold the BOOTSEL
button (U14) while you power it on. It shows up as `RP2 Boot` and doesn't
run its firmware. The batteries must be in, because the USB-C port doesn't
power the badge. Then pass `--probe usb` to any command (or pick it from the
list when asked). Read-only commands leave the badge in BOOTSEL mode, ready
for the next one. A command that writes reboots it into its firmware. Power-
cycle the badge to leave BOOTSEL without writing. `--speed` doesn't apply.

> **Made a backup over USB before December 23, 2026? Make a new one.** This
> tool used to be called `bt5-badge`, and that version could read a saber over
> USB as all zeros: `show` called it tampered, and `backup` saved an empty file
> without an error. **Don't restore a backup like that**: it would overwrite
> the saber's id and secret. If `show` said your saber was tampered, check it
> again with this version. Backups made with a debug probe are fine.

## Setup

For the command-line tool on Linux, run these from this directory:

```sh
# Linux, once: let your user open the probe (and a badge in BOOTSEL mode),
# then unplug and replug it
sudo cp 69-saber-tool.rules /etc/udev/rules.d/
sudo udevadm control --reload-rules && sudo udevadm trigger

chmod +x saber-tool-x86_64-linux          # saber-tool-aarch64-linux on a 64-bit Pi
./saber-tool-x86_64-linux probes          # the probe (or usb:BUS:ADDR) should show up
./saber-tool-x86_64-linux show            # everything the badge has saved
```

The Linux binaries are self-contained. They need only `libudev.so.1`, which
any systemd distro already has. The examples below write `saber-tool` for
whichever binary you're using.

**Back up first.** The identity page holds the badge's id and secret. Keep the
backup file; `restore` puts it back:

```sh
saber-tool backup                         # writes saber-tool-<id>-<time>.bin
```

## Commands

| Command | What it does |
|---|---|
| `show` | Prints everything: identity, calibration, allegiance, rank, settings, challenges (hidden ones too), droids, talks, duel record, and what a kiosk report would say. Add `--hex` or `--raw` for more detail. |
| `backup [file]` | Saves the identity and state pages to an 8 KiB file. |
| `restore <file>` | Writes a backup back to the badge. `--state-only` leaves the identity page alone. |
| `reset` | Erases the saved state, so the badge boots to **CALIBRATION REQUIRED**. |
| `handle V4DER1977` | Sets the handle: 2–11 characters, A–Z and 0–9. |
| `identity` | Shows the badge id, role and secret. |
| `identity --id 1234 --role speaker --secret random` | Sets any mix of the id (hex), the role and the secret (32 hex digits, `random`, or `dev`). Progress is kept: the state page is signed again with the new secret. A backup is saved first. |
| `identity --fleet-key fleet.key` | Derives the secret from a fleet key file (see `kiosk-key`), so a kiosk holding the same key accepts this badge's reports and an admin saber holding it can send it grants. Combine it with `--id` to choose the id the secret is derived for. |
| `role organizer` | Sets the role to `attendee`, `organizer` (shown as DEV; unhides the broadcast menu), `bouncer` or `speaker`. Same as `identity --role`. |
| `challenges` | Lists every challenge and whether it's done. |
| `challenges morse kyber` | Marks the named challenges complete. Names match loosely. |
| `challenges --all` | Completes every menu challenge, which unlocks the colour picker and ignite styles. `--every` adds the hidden ones. |
| `challenges --clear [names]` | Clears the named challenges, or all of them if none are named. |
| `allegiance -16` | Sets your lean from −16 (Empire) to +16 (Republic). The blade colour and rank follow it. |
| `talks 14 --rooms 2` | Sets the talks attended (0–512), spread over N tracks. |
| `record 17 9 --roles attendee,speaker` | Sets the duel wins, losses and roles beaten. |
| `clear-progress` | Clears challenges, droids, beacons, allegiance and talks. Calibration and settings are kept. |
| `rearm-self-test` | Makes the hardware self-test run again on the next boot. |
| `tamper` | Edits the saved state **without** signing it, the way a cheater without the secret would. The badge flags itself as tampered. `reset` clears it. |
| `flash ../saber-fw/saber-social-fw` | Flashes a firmware ELF, such as `../saber-fw/saber-fw`, `../saber-fw/saber-social-fw`, `../saber-fw/saber-admin-fw` or `../saber-fw/saber-kiosk-fw` from this repo's `saber-fw/` folder. The fleet-key, identity and state pages are never written, so progress survives. |
| `kiosk-key generate fleet.key` | Makes a new random fleet key file. No badge is needed. |
| `kiosk-key set fleet.key` | Loads a fleet key onto a kiosk or admin saber. The kiosk verifies reports with it, and the admin firmware signs its targeted commands with it. `kiosk-key show` and `kiosk-key clear` show it or remove it. |

Every command that writes accepts `--dry-run`, which shows the change without
making it. After a write, the tool resets the badge. `saber-tool <command>
--help` explains each one.

## Things to know

- `--speed` sets the SWD clock in kHz. The default, 1000, is safe on jumper
  wires. On short wiring, `--speed 20000` flashes far faster.
- With more than one probe attached, the tool asks which one to use. To skip
  the question, pass `--probe VID:PID[:SERIAL]` (or `--probe usb:BUS:ADDR`
  for a BOOTSEL badge) or set `$PROBE`.
- If it can't attach to a running badge, power-cycle the badge and try again
  within a second or two.
- If the saved state fails its signature check (it's been tampered with), the
  tool won't sign it again unless you pass `--force`, because doing so clears
  the tamper mark.
- At the con, each badge's secret was derived from its id using a key only the
  organizers held. The kiosk and admin grants relied on that pairing, but the
  badge itself never checks it. A badge with a new id or secret works as
  normal; only the con's own kiosk and grants would have rejected it.
- Badge ids run from `0000` to `7FFF`. Higher ids make other badges treat
  yours as a beacon droid, talk droid, track remote, presenter or kiosk. That
  needs `--force`.
- `identity --id 0 --secret dev` turns the badge into an unprovisioned dev
  board.
