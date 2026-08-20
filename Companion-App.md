# Companion App

The BlueRetro Companion is a GameCube program that talks to the adapter through
a controller port. Everything it does remapping, updating, diagnostics goes
over that port, so it works with no computer attached, no serial cable, and
even when Bluetooth on the adapter is not behaving.

## What you need

- A Laser Bear GameCube BlueRetro adapter, installed and running Laser Bear
  firmware.
- A way to run homebrew: Swiss on an SD Gecko, an SD2SP2, a MemCard PRO GC, or
  an optical drive emulator such as GC Loader or FlippyDrive. (FlippyDrive not currently supported for writing to or reading updates from)
- A GameCube controller, **or** a Bluetooth pad the adapter can already drive.
  You need something to press buttons with, and a pad with a broken mapping
  still works for this the app reads controllers directly rather than through
  their mapping.

Nothing else is required for the basics. The internet features additionally
need a Nintendo Broadband Adapter or a compatible Ethernet adapter.

## Running it

Copy `blueretro_companion.dol` onto your card and launch it from Swiss, or
rename it to your loader's autoboot name. It can live anywhere the app looks
in the root of every card it can see **and** in the folder it was launched
from.

The front screen shows two version numbers:

```
BlueRetro Companion by Laser Bear Industries
============================================

  app      v0.34
  adapter  v26.08.3_LBI
```

**`app`** is the companion program. **`adapter`** is the firmware inside the
adapter. They are separate things on separate release cycles and are not
expected to match.

If `adapter` reads `not detected`, the app could not find an adapter on any
port. It may not be running a firmware that supports the app. 

> **The adapter version is the one to check after an update.** If it did not
> change, the update did not take, whatever else the screen said. See
> [[Updating Firmware#firmware-slots]].

## The main menu

D-pad to move, **A** to select, **START** to exit back to your loader.

| Item | What it does |
| --- | --- |
| Remap a controller | Walk through every control and record what you press see [[Remapping Controllers]] |
| Apply a premade profile | Load a mapping from a text file instead of capturing it see [[Premade Profiles]] |
| Live input viewer | Watch raw controller input, and see what kind of controller the adapter thinks it is |
| Paired devices | List what the adapter has paired with, and forget individual pairings |
| Settings backup | Save the adapter's whole configuration to a card, and restore it |
| Update over the internet | One press: check, download, verify and install see [[Updating Firmware]] |
| Update from the card | Install `blueretro.bin` from a card |
| Storage | Choose which card the app writes to — see [[Storage]] |
| Tools | Debug log, firmware slots and network tools — see [[Tools and Troubleshooting]] |

## Live input viewer

Shows what the adapter is receiving, before any mapping is applied. This is the
screen to use when a controller is behaving oddly, because it shows what the
pad actually sent rather than what it was supposed to mean.

```
BlueRetro live input viewer
===========================

  port 2          buttons 0x00100000
  Xbox Wireless Controller

  LX [...............|..#.............]   38
  LY [...............|................]    0
  ...

  pressed: RB_DOWN MM
```

The second line names the controller. Where the name alone is ambiguous, the
family follows it in brackets `N64 Controller  (Switch, NSO N64)` tells you
it is an NSO pad rather than an original N64 one, and `Pro Controller
(Switch)` distinguishes it from the Wii U pad of the same name.

`unrecognised, treated as generic HID` means the adapter is receiving the pad
but does not have it in its list of known controllers. It may still work.

`not reported` means the adapter's firmware is older than this feature; the
viewer works, it just cannot name the pad.

Hold **START** to go back.

## Paired devices

Slots are handed out in order and become console ports, so a phone or a watch
that once paired with the adapter can take port one from the controller that
should have it. This screen lists what is remembered and lets you forget any of
it, individually or all at once.

Forgetting a device does not disconnect anything that is currently connected
it removes the stored pairing so it does not claim a port next time.

## Settings backup

Writes the adapter's entire configuration every mapping, every profile, every
option to `blueretro_config.bin` on your chosen card, and restores it from
the same file.

Worth doing before an update, and the fastest way to set up a second adapter
the same as the first.

A backup taken from firmware whose configuration had a different shape is
refused rather than applied, so an old backup cannot corrupt a newer adapter.
